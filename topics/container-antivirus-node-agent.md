# 컨테이너 환경의 백신(악성코드 통제): 노드 에이전트는 어떻게 컨테이너를 보는가

> 기술 구현 참고 자료입니다. 인증 기준 해석과 결함 판단은 인증기관과 심사원의 권한입니다.
> 관련 ISMS-P 항목: **2.10.9 악성코드 통제**, 2.11.3 이상행위 분석 및 모니터링, 2.10.8 패치관리

---

## 1. 결론부터

- 컨테이너마다 백신을 넣지 않습니다. **노드(호스트)에 백신/EDR을 한 번 설치**하면 그 위의 컨테이너까지 커버됩니다.
- 이것이 가능한 이유는 **컨테이너가 VM이 아니라, 노드 커널 위에서 도는 일반 프로세스에 "가림막"을 친 것**이기 때문입니다.
- 다만 노드 백신만으로는 부족하므로 **노드 백신/EDR + 이미지 스캔 + 런타임 행위 탐지** 조합을 2.10.9의 대체 통제로 문서화합니다.

---

## 2. 컨테이너의 정체: 가림막을 친 프로세스

리눅스 커널의 두 가지 기능으로 컨테이너가 만들어집니다.

| 기능 | 역할 | 비유 |
| :--- | :--- | :--- |
| **네임스페이스(namespace)** | 프로세스가 **볼 수 있는 범위**를 제한 (프로세스 목록, 파일시스템, 네트워크, 호스트명) | 가림막 |
| **cgroup** | 프로세스가 **쓸 수 있는 자원**(CPU, 메모리)을 제한 | 사용량 한도 |

**커널은 노드에 하나뿐**이고, 모든 컨테이너가 그 커널을 같이 씁니다. 가림막은 컨테이너 **안에서 밖을** 못 보게 할 뿐이고, **노드(커널) 쪽에서는 전부 보입니다.** 취조실의 매직미러와 같습니다.

### 아키텍처: 같은 커널, 다른 시야

```mermaid
flowchart TB
    subgraph NODE["워커 노드 (EC2)"]
        direction TB
        subgraph USER["사용자 공간"]
            direction LR
            subgraph CA["컨테이너 A (네임스페이스 A)"]
                A1["nginx<br/>컨테이너 안: PID 1<br/>노드에서: PID 4123"]
            end
            subgraph CB["컨테이너 B (네임스페이스 B)"]
                B1["java<br/>컨테이너 안: PID 1<br/>노드에서: PID 5871"]
            end
            subgraph AV["백신/EDR 에이전트 (가림막 없음)"]
                V1["hostPID · hostPath /<br/>→ 모든 프로세스·파일이 보임"]
            end
        end
        subgraph KERNEL["리눅스 커널 (노드에 1개, 모두가 공유)"]
            direction LR
            K1["프로세스 테이블<br/>(4123, 5871, ...)"]
            K2["파일시스템<br/>overlayfs 레이어"]
            K3["eBPF 센서<br/>시스템 콜 감시"]
        end
        DISK[("노드 디스크<br/>/var/lib/containerd/...")]
    end

    A1 -->|시스템 콜| KERNEL
    B1 -->|시스템 콜| KERNEL
    V1 -->|"① 프로세스 감시"| K1
    V1 -->|"② 파일 검사"| K2
    V1 -->|"③ 행위 탐지"| K3
    K2 --- DISK

    classDef see fill:#dff3e4,stroke:#27ae60,color:#000
    class AV see
```

---

## 3. 노드에서 실제로 보이는 것

AL2023 노드에서 확인하는 예입니다.

```bash
# 1) 컨테이너 안에서는 PID 1번 nginx만 보임
kubectl exec web -- ps aux
#   PID 1  nginx: master process

# 2) 노드에서는 같은 nginx가 일반 프로세스로 보임 (PID 번호만 다름)
ps aux | grep nginx
#   root  4123  nginx: master process

# 3) 컨테이너의 파일시스템도 노드의 디렉터리일 뿐
ls /proc/4123/root/      # 그 컨테이너가 보는 / 를 노드에서 그대로 열람
ls /run/containerd/io.containerd.runtime.v2.task/k8s.io/<컨테이너ID>/rootfs/
```

노드 에이전트가 컨테이너를 보는 세 가지 경로는 다음과 같습니다.

| 경로 | 무엇을 보나 | 대표 도구 |
| :--- | :--- | :--- |
| **① 프로세스** | 노드의 프로세스 목록에 모든 컨테이너 프로세스가 나옴 → 실행·행위 감시 | EDR |
| **② 파일** | 컨테이너 파일은 노드 디스크의 overlayfs 레이어 → 경로 검사 | 백신 (시그니처 검사) |
| **③ 시스템 콜** | 공유 커널에 eBPF 센서 하나로 모든 컨테이너의 파일 열기, 프로세스 실행, 네트워크 연결 탐지 | GuardDuty Runtime Monitoring, Falco, Tetragon |

---

## 4. DaemonSet 백신은 그 자체도 컨테이너인데?

그래서 **가림막을 일부러 걷어낸 컨테이너**로 띄웁니다. DaemonSet이라 노드마다 하나씩 실행되어 모든 노드를 덮습니다.

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: av-agent
  namespace: security          # 보안 에이전트 전용 네임스페이스
spec:
  selector:
    matchLabels: { app: av-agent }
  template:
    metadata:
      labels: { app: av-agent }
    spec:
      hostPID: true            # 노드의 프로세스 목록 전체를 봄 (PID 가림막 해제)
      containers:
        - name: av-agent
          image: <벤더 이미지>
          securityContext:
            privileged: true   # 또는 eBPF에 필요한 권한(CAP_BPF, CAP_SYS_ADMIN 등)만 부여
          volumeMounts:
            - name: host-root
              mountPath: /host # 노드 파일시스템 전체를 마운트
              readOnly: true
      volumes:
        - name: host-root
          hostPath:
            path: /
```

### 보안 정책과의 충돌과 운영 방법

`hostPID`, `hostPath`, `privileged`는 **Pod Security `restricted`가 막는 바로 그 설정**입니다. 공격자가 노드를 장악할 때 쓰는 수단과 보안 에이전트가 노드를 감시할 때 쓰는 수단이 같습니다.

```mermaid
flowchart LR
    subgraph CLUSTER["클러스터"]
        subgraph SEC["security 네임스페이스<br/>PSA: privileged (예외)"]
            AG["백신/EDR DaemonSet<br/>hostPID · hostPath · privileged"]
        end
        subgraph APP["업무 네임스페이스<br/>PSA: restricted"]
            P1["업무 Pod"]
        end
    end
    ADM["보안팀만 배포 권한 (RBAC)"] --> SEC
    ATK["privileged Pod 생성 시도<br/>(공격자 · 실수)"] -.->|"PSA restricted가 거부"| APP
```

- 보안 에이전트는 **전용 네임스페이스**에만 두고, 그 네임스페이스만 PSA `privileged`로 예외 처리합니다.
  ```bash
  kubectl label ns security pod-security.kubernetes.io/enforce=privileged
  ```
- 그 네임스페이스에 배포할 권한은 **보안팀만** 갖습니다.
- 이 예외를 **지침과 위험평가에 적어 둡니다.** 심사에서 "privileged Pod가 왜 있느냐"는 질문이 나오면 이것이 답입니다.

---

## 5. 노드 백신만으로 부족한 부분

| 한계 | 보완 수단 |
| :--- | :--- |
| 컨테이너가 금방 사라져 정기 검사로는 놓침 | 런타임 행위 탐지 (eBPF 기반: GuardDuty Runtime Monitoring, Falco, Tetragon) |
| 악성코드가 처음부터 이미지에 들어 있는 경우 | 배포 전 이미지 스캔 (Inspector, Trivy)과 서명 검증 |
| 시그니처 기반으로는 셸 실행, 채굴 같은 행위를 잡기 어려움 | 행위 기반 탐지 규칙 |
| 실행 중 파일 변조 | `readOnlyRootFilesystem: true` |

### 다층 악성코드 통제 아키텍처

```mermaid
flowchart LR
    DEV["개발자 / CI"] -->|빌드| SCAN["① 이미지 스캔<br/>Inspector · Trivy<br/>Critical 배포 차단"]
    SCAN -->|서명| ECR["ECR<br/>승인 이미지"]
    ECR -->|"② 서명 검증<br/>(Admission)"| NODE

    subgraph NODE["워커 노드"]
        direction TB
        POD["업무 Pod<br/>③ 읽기 전용 루트 FS"]
        AGT["④ 노드 백신/EDR<br/>⑤ eBPF 런타임 탐지"]
        AGT -.감시.-> POD
    end

    NODE -->|탐지 이벤트| GD["GuardDuty / SIEM"]
    GD -->|"의심 활동 시"| MP["⑥ GuardDuty Malware Protection<br/>EBS 스냅샷 에이전트리스 검사"]
    GD --> IR["대응: Pod 격리 · 노드 cordon<br/>· 증거 보존"]
```

| 단계 | 시점 | 막는 위협 |
| :--- | :--- | :--- |
| ① 이미지 스캔 | 빌드·푸시 | 알려진 취약점, 이미지에 포함된 악성코드 |
| ② 서명 검증 | 배포 | 승인되지 않은 이미지 |
| ③ 읽기 전용 FS | 실행 | 실행 중 파일 변조, 악성코드 설치 |
| ④ 노드 백신/EDR | 실행 | 노드·컨테이너 파일의 알려진 악성코드 |
| ⑤ 런타임 탐지 | 실행 | 셸 실행, 채굴, 민감 파일 접근 등 이상 행위 |
| ⑥ 에이전트리스 검사 | 탐지 후 | 의심 노드 디스크(컨테이너 레이어 포함) 정밀 검사 |

> GuardDuty Malware Protection for EC2는 노드에 에이전트를 깔지 않고, 의심 활동이 탐지되면 EBS 볼륨 스냅샷을 떠서 검사합니다. 상시 실시간 검사가 아니므로 런타임 탐지와 함께 씁니다.

---

## 6. 컴퓨팅 옵션별 백신 적용 방법

| 환경 | 노드에 직접 설치 | 방법 |
| :--- | :---: | :--- |
| **관리형 노드그룹 (AL2023)** | 가능 | 기존 서버처럼 에이전트 설치 (User Data 또는 시작 템플릿 AMI) |
| **Bottlerocket** | 불가 (읽기 전용 OS) | 제품이 지원하는 DaemonSet이나 bootstrap 컨테이너로 배포 |
| **EKS Auto Mode** | 불가 (SSH/SSM, 커스텀 AMI 불가) | DaemonSet으로만 배포. 백신/EDR 제품의 DaemonSet 지원 여부 먼저 확인 |
| **Fargate** | 불가 (노드도, DaemonSet도 없음) | 이미지 스캔, 사이드카형 탐지, 읽기 전용 FS로 대체. **대체 통제 문서화가 가장 중요** |
| **Hybrid Nodes** | 가능 | 기존 온프레미스 서버와 동일하게 설치 |

### 왜 Fargate에서는 안 되는가

```mermaid
flowchart TB
    subgraph EC2["EC2 노드: 커널 1개를 공유"]
        direction LR
        E1["Pod A"] --> EK["공유 커널"]
        E2["Pod B"] --> EK
        EA["백신 DaemonSet"] --> EK
        EA -.->|모두 보임| E1 & E2
    end

    subgraph FG["Fargate: Pod마다 전용 VM·커널"]
        direction LR
        subgraph V1["VM 1"]
            F1["Pod A"] --> FK1["커널 1"]
        end
        subgraph V2["VM 2"]
            F2["Pod B"] --> FK2["커널 2"]
        end
    end
```

Fargate는 Pod마다 커널이 따로 있어 **"모두가 같이 쓰는 커널"이 없습니다.** 노드 하나에서 여러 컨테이너를 들여다보는 구조 자체가 성립하지 않으므로 DaemonSet, 노드 백신, GuardDuty 런타임 모니터링을 쓸 수 없습니다. 같은 이유로 **컨테이너가 탈출해도 다른 Pod를 볼 수 없다**는 보안 장점이 생깁니다. ([Fargate 가이드](eks-fargate-security.md) 참고)

---

## 7. ISMS-P 2.10.9 심사 대응

**설명 논리**
> "백신은 없어지는 게 아니라 노드로 내려갑니다. 컨테이너 쪽은 배포 전 이미지 스캔과 실행 중 행위 탐지로 바뀝니다."

**증적**

| 증적 | 확인 방법 |
| :--- | :--- |
| 노드별 백신/EDR 설치 현황 | DaemonSet이면 `kubectl get ds -n security`에서 DESIRED = READY (모든 노드에 실행 중) |
| 이미지 스캔 리포트와 배포 차단 기록 | Inspector / CI 파이프라인 결과 |
| 런타임 탐지 설정과 탐지·대응 기록 | GuardDuty 또는 Falco 규칙, 경보 이력 |
| 보안 에이전트 PSA 예외 승인 기록 | `security` 네임스페이스 라벨, 승인 문서 |
| 대체 통제를 적은 지침과 위험평가서 | 컨테이너는 개별 백신 대신 위 조합으로 통제한다는 근거 |

> Auto Mode나 Fargate처럼 노드에 직접 설치할 수 없는 환경에서는 이 논리를 **심사 전에 심사원과 미리 협의**해 두는 것이 좋습니다.

---

## 한 줄 요약

컨테이너는 **노드 커널 위의 프로세스에 가림막을 친 것**이라, 가림막 밖의 노드 데몬은 모든 컨테이너의 프로세스, 파일, 시스템 콜을 볼 수 있습니다. 백신 DaemonSet은 `hostPID`와 `hostPath`로 **그 가림막을 일부러 걷어낸 컨테이너**입니다.

---

## 출처

- [Kubernetes Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [Kubernetes DaemonSet](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/)
- [GuardDuty Runtime Monitoring](https://docs.aws.amazon.com/guardduty/latest/ug/runtime-monitoring.html)
- [GuardDuty Malware Protection for EC2](https://docs.aws.amazon.com/guardduty/latest/ug/malware-protection.html)
- [EKS Fargate 고려사항](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html)
- [EKS Auto Mode](https://docs.aws.amazon.com/eks/latest/userguide/automode.html)
