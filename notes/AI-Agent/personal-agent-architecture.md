# 개인 agent 서비스 아키텍처와 microVM 격리

> 작성일: 2026-12-31
> 키워드: personal agent, Muse, Instinct, Pickle, VM per user, sleep/wake, snapshot, Sentinel, credential surrogate, proactive agent, heartbeat, Firecracker, KVM, nested virtualization, E2B, Kata Containers, agent-sandbox, gVisor

## 배경

Pickle, Meta Muse, Instinct 같은 개인 agent 서비스는 사용자 대신 메일, 캘린더, 브라우저를 다룬다.

출발한 질문:
- 사용자가 생기면 무조건 VM을 하나 할당하나?
- 대부분의 시간에 놀고 있을 텐데, 유휴 자원은 어떻게 관리하나?
- 직접 만든다면 AWS, GCP, 직접 운영하는 k8s로 어떻게 구현하나?
- E2B는 뭔가? Firecracker를 안 쓰면 못 하나? gVisor는 뭔가?

공식 자료는 Muse 보안 문서가 거의 유일하다. Instinct는 한 개발자가 VM 안을 들여다본 글, Pickle은 오픈소스로 공개한 credential enclave와 보도가 근거다. 비용 계산은 sleep/wake 인프라를 파는 Maritime 대표의 글이라 이해관계가 있다.

## 내용

### 1. 결론: 논리적으로는 1인 1 VM, 물리적으로는 항상 켜져 있지 않다

- 세 서비스 모두 "사용자마다 격리된 클라우드 컴퓨터" 모델이다.
- 하지만 VM이 24시간 CPU와 RAM을 잡고 있지는 않다. 일이 있을 때만 쓴다.
- 서비스마다 다른 건 "VM이 무엇을 들고 있나"와 "오래 남는 상태가 어디 있나"다.

### 2. Meta Muse: VM이 데이터의 원본

- 사용자마다 전용 Linux VM이 있다. 이 VM이 사용자 데이터의 원본 저장소(system of record)다. 앱(iOS, Android, 웹)은 VM에 직접 붙는다. VM은 계속 백업된다.
- 사양은 2 vCPU / 7.7GB라는 외부 보도가 있다. 모델 추론은 VM 밖에서 한다.
- VM 안을 다시 둘로 나눈다. Meta 표현으로 "한 상자 안의 두 보안 영역(two isolated security domains on one box)".

```
[ 사용자 A 전용 VM ]   <- 하이퍼바이저 종류는 비공개
 ├─ runtime cell (systemd-nspawn 컨테이너)
 │    └─ 에이전트 하네스(Hatch), 작업 파일, 에이전트가 실행하는 도구들
 │
 └─ 컨테이너 바깥 (같은 VM 안)
      ├─ Sentinel     : 외부 네트워크 요청과 커넥터 동작을 허가하는 유일한 권한자
      ├─ authd        : 인증 정보 저장, 에이전트에게는 대체 토큰만 줌
      ├─ privsep      : 커넥터 로직을 좁은 권한으로 실행
      ├─ hatch-safety : 프롬프트 인젝션 분류기
      └─ postgres     : 앱 상태 저장
```

- 두 겹은 막는 대상이 다르다.
  - VM은 사용자끼리를 떼어 놓는다.
  - 컨테이너는 같은 VM 안에서 "에이전트"와 "에이전트를 감시하는 보안 서비스"를 떼어 놓는다.
- 에이전트는 메일, 웹페이지 같은 신뢰할 수 없는 데이터를 읽으니 언제든 프롬프트 인젝션으로 오염될 수 있다고 가정한다. 감시자와 같은 공간에 있으면 감시를 끄거나 토큰을 빼 갈 수 있으니 에이전트만 가둔다.
  - 컨테이너 안의 root는 바깥에서 권한 없는 사용자로 매핑된다.
  - `io_uring` 같은 시스템 콜, `CAP_NET_ADMIN`, `CAP_SYS_PTRACE` 같은 커널 권한이 막혀 있다.
  - 바깥 서비스와는 Unix 소켓으로만 통신한다.
- 대체 토큰(credential surrogation): 에이전트는 가짜 토큰만 본다. 요청이 허가되면 Sentinel이 네트워크 경계에서 진짜 토큰으로 바꿔 끼운다. 그래서 에이전트를 속여도 진짜 비밀은 나오지 않는다.
- 백엔드 비유: 같은 서버에서 앱 프로세스와 시크릿 매니저를 다른 OS 사용자로 돌리고, 둘 사이는 로컬 소켓으로만 말하게 하는 구조.
- 유휴 관리에 대한 공식 언급은 없다. CFO가 "비용은 사용자 수에 따라 늘어나고, 효율을 10배 이상 개선하는 게 목표"라고 말한 정도다.

### 3. Instinct: VM은 일회용, 상태는 밖에

공식 자료는 없고, 한 개발자가 VM 안에서 명령을 쳐 보며 분석한 글이 근거다.

- 자체 VM 인프라가 없다. E2B 샌드박스를 빌려 쓴다 (`hostname`이 `e2b.local`). Firecracker microVM, Ubuntu, 2 vCPU / 1.9GB, XFCE 데스크톱이 1.26초 만에 뜬다.
- 오래 남는 상태는 전부 VM 밖에 있다.
  - 메모리: `/memory`가 Markdown 파일로 된 git 저장소다. 에이전트가 직접 커밋하고, S3에 사용자별 git bundle로 push한다. S3 접근은 짧게 유효한 STS 자격 증명으로 한다.
  - 브라우저: 쿠키와 로그인이 담긴 프로필을 별도 클라우드 브라우저 풀에서 작업 단위로 빌려 쓴다(lease). 반납할 때 쿠키를 저장한다.
  - 하네스와 모델: VM에 없다. VM에는 명령을 받아 실행하는 작은 프로그램 두 개만 있고, 도구 호출은 GraphQL로 `api.instinct.com`에 보낸다.
- 그래서 VM은 언제 죽여도 된다. E2B는 메모리 스냅샷으로 멈췄다 다시 켜는 기능(pause/resume)도 있다.
- 메모리 갱신은 약 23시간 주기라는 분석이 있다. 배치 추론으로 비용을 아끼는 것이라는 추정이다.

### 4. Pickle: 공개된 건 인증 정보 금고뿐

- 사용자별 클라우드 환경과 브라우저가 있다는 건 사용자 후기와 보도에서 나온 이야기다. 사양은 비공개다.
- `pickle-com/credential-enclave`(Rust, Apache-2.0)를 오픈소스로 냈다.
  - 비밀번호, 카드 번호는 AWS Nitro Enclave 안에서만 풀린다.
  - 마스터 키는 사용자 아이폰에서 만들어지고, enclave에는 최대 30일만 위임한다.
  - 인증 정보를 쓰기 전에 로그부터 남긴다 (S3 Object Lock, 365일).
- 한계: 인증 정보는 보호되지만, 그 토큰으로 읽어 온 메일과 일정 같은 데이터는 회사 서버를 지난다.

### 5. 유휴 자원 관리 패턴 세 가지

1. **스냅샷 sleep/wake**
   - 일정 시간 놀면 Firecracker가 게스트 RAM, vCPU 레지스터, 장치 상태를 파일로 내리고 VM 프로세스를 종료한다.
   - 요청이 오면 파일에서 복원한다. 중간값 674ms(Maritime 측정). 열려 있던 소켓도 그대로 살아 있다.
   - 재시작(restart)이 아니라 복원(restore)이다. 인터프리터 부팅, import, 재연결을 다시 하지 않는다.
   - 잠든 동안 에이전트는 디스크 위의 파일일 뿐이라 CPU와 RAM을 쓰지 않는다.
2. **디스크만 남기고 컴퓨트 회수 후 cold boot**: Claude Code 모바일이 이 방식이다. host가 회수하면 프로세스는 죽지만, 사용자 디스크(`vda`)는 떼어 뒀다가 다음 부팅 때 다시 붙인다.
3. **VM은 상태를 들고 있지 않고, 오래 남을 상태는 외부 저장소에**: Instinct가 이 방식이다 (S3의 git bundle, 서버 쪽 브라우저 프로필).

셋 다 DB의 compute/storage 분리와 같은 발상이다. 컴퓨트는 필요할 때만 쓰고, 오래 남을 상태는 싼 스토리지에 둔다.

### 6. 진짜 비용은 "먼저 움직이는" 에이전트

- 개인 agent는 사용자가 부르지 않아도 스스로 일어나서 할 일을 찾는다(proactive). 가격 확인, 답장 확인, 아침 일정 점검 같은 일이다.
- 가장 단순한 방식은 heartbeat다 (OpenClaw 기본값). 30분마다 깨어나 "할 일 있나?"를 모델에게 묻는다. 하루 48번이다.
- 깨어 있는 시간 비율 = (작업 시간 + idle timeout) / 확인 주기. idle timeout이 15분이면 "놀 때 잔다"는 VM도 절반 넘게 깨어 있다.

| 방식 | 사용자 1명 월 비용 (Maritime 계산) |
|---|---|
| 30분 heartbeat, idle 5분, 매번 ~14k 토큰 | 머신 $19 + 토큰 $27 = $46 |
| 이벤트가 올 때만 깨움, idle 45초, 스크립트가 먼저 판단 | 머신 $1 + 토큰 $1 = $2 |

비용을 줄이는 방법:
- 타이머가 아니라 이벤트로 깨운다. 캘린더나 메일은 변경 알림을 준다.
- "가격이 내렸나?"는 추론이 아니라 비교다. 스크립트나 작은 분류기가 먼저 보고, 걸렸을 때만 모델을 부른다.
- 사람이 메시지를 보내서 깨어났으면 답장이 올 수 있으니 오래(5분) 깨어 있는다. 스스로 깨어났으면 짧게(45초) 깨어 있다가 잔다.
- 급하지 않은 일은 모아서 배치로 처리한다.

### 7. 직접 만든다면: Firecracker는 KVM이 있어야 돈다

- Firecracker는 리눅스 KVM(`/dev/kvm`)을 쓴다.
- 그래서 플랫폼 선택은 결국 두 가지 질문이다.
  - 어디서 KVM을 쓸 수 있나?
  - 잠든 VM을 깨우는 로직(sleep/wake)을 누가 짜나?

어디서 하든 필요한 구성요소:

| 구성요소 | 하는 일 |
|---|---|
| 제어 서버(control plane) | 사용자와 VM 매핑, VM 상태(running/sleeping), 스냅샷 위치를 DB에 저장 |
| 라우터/게이트웨이 | 메시지가 오면 그 사용자의 VM을 깨운 뒤 요청을 전달 |
| 노드 에이전트 | 각 호스트에서 Firecracker 프로세스를 생성, 정지, 스냅샷, 복원 |
| 스토리지 | 공용 읽기 전용 기본 이미지 + 사용자별 쓰기 가능한 디스크(CoW). 스냅샷은 S3/GCS로 내려 다른 노드에서도 복원 |
| 네트워크 | VM마다 가상 네트워크 장치(tap) 하나. 외부로 나가는 트래픽은 프록시를 거침 (Muse의 Sentinel 자리) |
| 게스트 에이전트 | VM 안에서 vsock으로 host의 명령을 받는 데몬 (E2B의 `envd`, Claude Code의 `process_api`) |

가장 손이 많이 가는 곳은 노드 에이전트의 스냅샷과 복원이다. 놀고 있는 VM 판별과, 깨울 때 어느 노드에 다시 올릴지 정하는 일까지 포함된다.

### 8. 플랫폼별로 보면

**AWS**
- 2026년 2월부터 일반(비 bare-metal) EC2에서도 중첩 가상화(nested virtualization)가 된다. 8세대 Intel 인스턴스(c8i, m8i, r8i)에서 KVM을 켜고 Firecracker를 돌린 후기도 있다.
- 예전처럼 `.metal` 인스턴스를 써도 된다. 성능은 가장 좋지만 비싸다.
- "Nitro Sandboxes with Firecracker"라는 기능도 문서에 있다. 세부 내용은 아직 안 봤다.
- Lambda도 내부는 Firecracker지만 스냅샷 제어도 디스크 유지도 안 돼서 1인 1 VM 용도로는 맞지 않는다.

**GCP**
- Intel 계열 VM에서 중첩 가상화를 켤 수 있는 걸로 알고 있다 (이번에 따로 확인하지 않음).
- 오픈소스 E2B 인프라가 원래 GCP와 Nomad 기준으로 설계됐다. 그래서 E2B를 직접 띄워 구조를 뜯어보기에는 GCP가 가장 매끄럽다.

**직접 운영하는 k8s**
- Kubernetes SIG의 `agent-sandbox` 프로젝트가 있다. Kata Containers에 Firecracker VMM을 붙여(RuntimeClass `kata-fc`) Pod 하나를 microVM 하나로 띄운다. 부팅은 약 125ms다.
- 노드가 KVM을 써야 하므로 bare-metal 노드나 중첩 가상화가 되는 노드가 필요하다.
- 한계(내 생각): k8s의 Pod 모델은 "메모리 스냅샷을 떠서 재우고 그대로 복원"하는 흐름과 잘 안 맞는다.
  - k8s에서 자연스러운 건 Pod를 지우고 PVC(디스크)만 남겼다가 다시 부팅하는 것이다 (5절의 패턴 2, Claude Code 방식).
  - 소켓까지 살아 있는 sleep/wake를 원하면 Kata 아래에서 직접 구현해야 한다.
  - E2B가 k8s 대신 Nomad와 자체 오케스트레이터를 쓴 것도 이 때문으로 보인다.
- 그래서 k8s는 microVM 계층보다 제어 서버와 게이트웨이를 올리는 데 더 잘 맞는다.

### 9. E2B

- AI 에이전트용 샌드박스를 API로 빌려주는 서비스다.
- SDK로 `Sandbox.create()`를 부르면 격리된 Linux 컴퓨터가 1초 안팎으로 뜬다. 에이전트는 그 안에서 코드 실행, 파일 쓰기, 브라우저와 데스크톱 사용을 한다.
- 샌드박스 하나 = Firecracker microVM 하나. 메모리 스냅샷으로 pause/resume을 지원한다.
- 클라우드 서비스로 팔고, 런타임 코드는 Apache-2.0 오픈소스라 직접 띄울 수도 있다(self-host).
- Instinct가 자체 VM 인프라 없이 E2B를 빌려 쓴다. DB로 치면 PostgreSQL을 직접 운영하지 않고 RDS를 쓰는 것과 같다.

### 10. Firecracker가 아니어도 된다

필요한 건 세 가지다: 사용자끼리의 강한 격리, 빠른 기동, 재우고 깨우기(스냅샷). Firecracker는 이걸 가장 가볍게 해 주는 도구일 뿐이다.

| 방식 | KVM 필요 | 격리 강도 | 기동 속도 | 재우기/깨우기 | 비고 |
|---|---|---|---|---|---|
| Firecracker | 필요 | 강함 (VM) | 약 125ms | 메모리 스냅샷 | 장치가 최소라 공격 면이 작음. GPU 못 붙임 |
| Cloud Hypervisor | 필요 | 강함 (VM) | 빠름 | 스냅샷 지원 | Firecracker와 같은 계열(rust-vmm). 장치 지원이 더 넓음 |
| QEMU (microvm 모드) | 필요 | 강함 (VM) | 조금 느림 | 지원 | 무겁지만 기능이 가장 많음 |
| Kata Containers | 필요 | 강함 (VM) | 빠름 | 제한적 | 위 VMM들을 감싸서 k8s Pod처럼 쓰게 해 줌 |
| gVisor | 불필요 | 중간~강함 | 매우 빠름 | checkpoint/restore | 일반 클라우드 VM에서 바로 돎. GKE Sandbox |
| 일반 컨테이너 + CRIU | 불필요 | 약함 (커널 공유) | 매우 빠름 | CRIU로 프로세스 체크포인트 | 남의 코드나 프롬프트 인젝션을 막기에는 위험 |
| 사용자마다 진짜 VM (EC2 등) | 불필요 | 매우 강함 | 수십 초~분 | stop/start, hibernate | 가장 단순. 사용자가 적을 때만 현실적 |

고르는 기준:
- KVM이 없는 환경이면 gVisor가 가장 현실적이다.
- KVM이 되면 Firecracker나 Cloud Hypervisor. GPU가 필요하면 Cloud Hypervisor나 QEMU.
- 사용자가 수십 명 이하인 프로토타입이면 사용자마다 진짜 VM을 주고 stop/start만 해도 된다.

### 11. gVisor

Google이 만든 오픈소스로, "사용자 공간에서 도는 가짜 리눅스 커널"이다. Go로 작성됐고 `runsc`라는 컨테이너 런타임으로 쓴다.

```
일반 컨테이너        gVisor                  VM (Firecracker 등)
-----------          ------                  -------------------
 앱                   앱                      앱
  | syscall            | syscall               | syscall
  v                    v                       v
 호스트 커널         Sentry (가짜 커널,       게스트 커널 (진짜 리눅스)
                      Go, 사용자 공간)          | 가상 하드웨어
                       | 제한된 syscall만       v
                       v                      하이퍼바이저 (KVM)
                     호스트 커널                 |
                                               v
                                             호스트 커널
```

- 일반 컨테이너: 앱이 호스트 커널을 직접 호출한다. 커널 버그 하나면 탈출할 수 있다.
- gVisor: 앱의 시스템 콜을 Sentry가 가로채서 직접 구현한 리눅스 동작으로 처리한다. 호스트 커널에는 Sentry가 필요한 작은 시스템 콜 집합만 닿는다.
- VM: 아예 다른 커널을 가상 하드웨어 위에 올린다.
- 비유: 일반 컨테이너는 클라이언트가 DB에 직접 붙는 것이다. gVisor는 그 사이에 DB 프로토콜을 다시 구현한 프록시를 둬서 허용된 쿼리만 DB에 보내는 것이다.

장점:
- KVM이 필요 없다. 기본 가로채기 방식(systrap)은 seccomp 기반이다. 일반 클라우드 VM이나 일반 k8s 노드에서 돈다.
- 기존 컨테이너 이미지를 그대로 쓰고 런타임만 `runc`에서 `runsc`로 바꾸면 된다.
- checkpoint/restore로 재우고 깨우기를 흉내 낼 수 있다.

단점:
- 시스템 콜마다 한 단계를 더 거쳐서 I/O가 많은 작업은 느리다.
- 리눅스를 재구현한 것이라 100% 호환되지 않는다.
- 격리 강도는 보통 "컨테이너보다 훨씬 강하고 VM보다 약간 약하다"고 평가된다.

Muse식 이중 구조를 흉내 낸다면 바깥은 VM, 안쪽 에이전트 칸은 gVisor로 두는 조합도 가능하다.

## 정리

- "1인 1 VM"은 격리 단위로는 업계 표준처럼 굳어졌다. 하지만 VM을 계속 켜 두지는 않는다.
- 서비스마다 오래 남는 상태를 두는 위치가 다르다. Muse는 VM 자체(계속 백업), Instinct는 VM 밖(S3, 서버 쪽 브라우저 풀)이다.
- 보안 설계는 "에이전트가 오염될 수 있다"를 전제로 한다. 그래서 에이전트를 가두고, 비밀은 에이전트가 볼 수 없는 곳에 둔다 (Muse의 대체 토큰, Pickle의 enclave).
- 유휴 비용은 스냅샷 sleep/wake로 거의 없앨 수 있다. 남는 큰 비용은 proactive 에이전트가 "할 일 있나?"를 확인하는 비용이다. VM 시간보다 깨어나는 횟수와 토큰이 더 문제다.
- 직접 만들 때 플랫폼 선택은 "KVM을 어디서 쓸 수 있나"와 "sleep/wake를 누가 짜나"로 정리된다. AWS는 2026년부터 c8i 같은 일반 인스턴스에서도 Firecracker가 돈다. k8s는 microVM Pod를 띄울 수 있지만 스냅샷 sleep/wake와는 잘 안 맞는다.
- Firecracker는 필수가 아니다. 핵심은 격리, 빠른 기동, 스냅샷이고, KVM이 없으면 gVisor가 대안이다.
- 공부용 순서로 생각한 것:
  1. KVM이 되는 Linux 머신 하나에서 Firecracker를 띄우고 스냅샷과 복원을 해 본다.
  2. "메시지가 오면 깨우고, N초 놀면 스냅샷 뜨고 종료"하는 작은 제어 서버를 짠다. 이게 서비스의 핵심 루프다.
  3. 여러 노드로 늘리거나, E2B를 직접 띄워(self-host) 비교한다. k8s는 제어 서버와 게이트웨이를 올리는 데 쓴다.
- 격리 기술만 갈아 끼울 수 있게 설계하면, gVisor로 시작해서 나중에 Firecracker로 바꿀 수도 있다.

## 참고

서비스 아키텍처와 유휴 관리
- Muse 보안 아키텍처 (Meta): https://muse.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse
- Muse 출시 소개: https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/
- Instinct, Claude Code VM 내부 분석: https://rohanadwankar.github.io/posts/platforms.html
- Pickle 5계층 아키텍처 분석: https://agmazon.com/blog/articles/technology/202611/pickle-ai-agent-architecture-cloudflare-en.html
- Instinct 개요와 보안 사고: https://www.vellum.ai/blog/official-instinct-breakdown
- Open Instinct (1인 1 microVM, 900초 idle 후 스냅샷): https://maritime.sh/blog/open-instinct-personal-agent-on-maritime
- sleep/wake 아키텍처: https://maritime.sh/blog/why-ai-agents-need-sleep-wake-architecture
- proactive 에이전트 비용 계산: https://maritime.sh/blog/i-priced-instincts-proactive-agents
- Muse 컴퓨트 비용 보도: https://cryptobriefing.com/meta-muse-compute-costs-susan-li/

구현과 격리 기술
- AWS 중첩 가상화 문서: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/amazon-ec2-nested-virtualization.html
- AWS 중첩 가상화 출시 공지 (2026-02): https://aws.amazon.com/about-aws/whats-new/2026/02/amazon-ec2-nested-virtualization-on-virtual/
- c8i에서 Firecracker 실행 후기: https://dev.classmethod.jp/en/articles/ec2-nested-virtualization-support-non-bare-metal/
- AWS Nitro Sandboxes: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/amazon-ec2-nitro-sandboxes.html
- E2B 런타임: https://github.com/e2b-dev/runtime
- E2B self-host 가이드: https://deepwiki.com/e2b-dev/infra/9-self-hosting-guide
- Kubernetes agent-sandbox 소개: https://kubernetes.io/blog/2026/03/20/running-agents-on-kubernetes-with-agent-sandbox/
- agent-sandbox Firecracker 예제: https://github.com/kubernetes-sigs/agent-sandbox/blob/main/examples/firecracker-sandbox/README.md
