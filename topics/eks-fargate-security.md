# EKS on Fargate 컨테이너 보안 가이드 (ISMS-P 매핑)

> 기술 구현 참고 자료입니다. 인증 기준 해석과 결함 판단은 인증기관과 심사원의 권한입니다.

---

## 1. 개요

**AWS Fargate**는 노드(EC2 인스턴스)를 만들거나 관리하지 않고 **Pod 단위로 컴퓨팅을 제공하는 서버리스 컨테이너 실행 환경**입니다.

- **Fargate 프로파일**(네임스페이스 + 라벨 조건)에 맞는 Pod가 Fargate에서 실행됩니다.
- EKS 컨트롤 플레인 안에서 동작하는 Fargate 전용 스케줄러와 어드미션 컨트롤러가 Pod를 Fargate로 배치합니다.
- **Pod마다 전용 VM**에서 실행되므로 다른 Pod와 커널, CPU, 메모리, 네트워크 인터페이스(ENI)를 공유하지 않습니다.

한마디로, **"Pod 하나가 서버 하나인 EKS"**입니다. 컨테이너의 가장 큰 보안 약점인 **노드·커널 공유 문제를 구조적으로 없앱니다.**

---

## 2. 보안 관점의 주요 특징

| 특징 | 내용 | 보안상 의미 |
| :--- | :--- | :--- |
| **Pod 단위 VM 격리** | Pod마다 전용 커널·CPU·메모리·ENI | 컨테이너 탈출이 일어나도 다른 Pod의 호스트 자원에 접근 불가 |
| **노드 OS 없음 (고객 관점)** | SSH 접속할 호스트 OS가 없음, AMI·OS 패치를 고객이 하지 않음 | 노드 접속 경로와 노드 패치 책임이 사라짐 |
| **특권 기능 원천 차단** | **privileged 컨테이너, HostNetwork, HostPort, DaemonSet 미지원** | 노드 장악형 공격(특권 Pod, 호스트 네트워크)이 구조적으로 불가 |
| **IMDS 접근 불가** | Fargate Pod에서 EC2 인스턴스 메타데이터 서비스를 쓸 수 없음 | 노드 IAM 자격증명 탈취 경로 없음 (IAM 권한은 IRSA로 Pod 단위 부여) |
| **Pod별 보안그룹** | Pod마다 다른 VPC 보안그룹 지정 가능 | DB 접근을 Pod 단위로 제한 (IP가 바뀌어도 보안그룹 기준 통제) |
| **프라이빗 서브넷 전용** | 퍼블릭 서브넷 배치 불가 | 인터넷에서 Pod로 직접 들어오는 경로 없음 |
| **AWS의 주기적 패치** | AWS가 Fargate Pod 기반 환경을 주기적으로 패치 (필요 시 Pod 축출·재생성) | 실행 환경 패치 누락 방지 |
| **임시 스토리지 암호화** | Pod 임시 스토리지는 Fargate 관리 키로 기본 암호화 | 디스크 저장 데이터 보호 |
| **내장 로그 라우터** | `aws-observability` 네임스페이스의 ConfigMap으로 Fluent Bit 로그 라우팅 | 사이드카 없이 Pod 로그를 즉시 중앙 수집 |

---

## 3. 아키텍처

### 3-1. 격리 모델 비교 (EC2 노드 vs Fargate)

```mermaid
flowchart TB
    subgraph EC2["EC2 노드 (관리형 노드그룹)"]
        direction TB
        K1["공유 커널 · 노드 OS · kubelet<br/>(고객이 하드닝·패치)"]:::cust
        E1["Pod A"] --- K1
        E2["Pod B"] --- K1
        E3["Pod C"] --- K1
        IMDS1["IMDS (노드 IAM 역할)"]:::risk --- K1
    end

    subgraph FG["Fargate"]
        direction LR
        subgraph VM1["전용 VM 1"]
            F1["Pod A"] --- FK1["전용 커널"]:::aws
        end
        subgraph VM2["전용 VM 2"]
            F2["Pod B"] --- FK2["전용 커널"]:::aws
        end
        subgraph VM3["전용 VM 3"]
            F3["Pod C"] --- FK3["전용 커널"]:::aws
        end
    end

    classDef cust fill:#fde2e1,stroke:#c0392b,color:#000
    classDef aws fill:#dff3e4,stroke:#27ae60,color:#000
    classDef risk fill:#fff3cd,stroke:#e67e22,color:#000
```

> EC2 노드에서는 Pod 하나가 뚫리면 같은 노드의 Pod와 노드 IAM 역할이 위험해집니다. Fargate는 Pod마다 경계가 분리됩니다.

### 3-2. 보안 참조 아키텍처

```mermaid
flowchart LR
    OP["운영자 (망분리 단말 / VDI)"] -->|SSO + MFA| CP

    subgraph AWS["AWS 서울 리전"]
        subgraph EKS["EKS 컨트롤 플레인"]
            CP["API 서버 · Audit 로그"]
            SCH["Fargate 스케줄러<br/>+ 어드미션 컨트롤러"]
            CP --- SCH
        end

        subgraph VPC["고객 VPC"]
            subgraph PRIV["프라이빗 서브넷 (Fargate 전용)"]
                P1["Fargate Pod (pii 네임스페이스)<br/>보안그룹: sg-pii-app"]
                P2["Fargate Pod (web 네임스페이스)<br/>보안그룹: sg-web"]
            end
            RDS[("RDS<br/>sg-pii-app만 허용")]
            VPCE["VPC 엔드포인트<br/>ECR · S3 · STS · CloudWatch Logs"]
        end

        ECR["ECR (승인 이미지)"]
        CW["CloudWatch Logs<br/>(내장 Fluent Bit)"]
        IAM["IAM 역할 (IRSA)<br/>Pod 단위 최소 권한"]
    end

    SCH -->|Fargate 프로파일 매칭| PRIV
    P1 -->|3306| RDS
    P1 & P2 --> VPCE
    VPCE --> ECR
    VPCE --> CW
    P1 -.->|STS AssumeRoleWithWebIdentity| IAM
```

---

## 4. ISMS-P 인증기준 매핑

| ISMS-P 항목 | Fargate가 주는 이점 | 여전히 남는 고객 책임 | 심사 증적 예시 |
| :--- | :--- | :--- | :--- |
| **1.2.1 정보자산 식별** | 노드가 자산 목록에서 빠지고 "Fargate 프로파일 + 워크로드" 단위로 단순화 | 워크로드·이미지 자산 목록 | Fargate 프로파일 목록, 워크로드 목록 |
| **2.5.5 특수 계정 및 권한 관리** | 노드 OS 관리자 계정 자체가 없음 | cluster-admin, Pod 실행 역할(Pod execution role), IRSA 역할 관리 | IAM 역할 목록과 정책, RBAC 추출 결과 |
| **2.6.1 네트워크 접근** | Pod별 보안그룹으로 영역 분리, 퍼블릭 서브넷 배치 불가 | **NetworkPolicy 미지원** → 보안그룹 기반으로 분리 설계 | SecurityGroupPolicy, 보안그룹 규칙, 서브넷 구성도 |
| **2.6.2 정보시스템 접근 (독립 서버 요구)** | **Pod마다 전용 VM** → "주요 서비스는 독립 서버로" 요구에 가장 직접적으로 대응. 노드 SSH 경로 없음 | `kubectl exec` 권한 통제 (Fargate Pod에도 exec는 가능) | AWS 문서(전용 커널·VM 경계) 인용, exec 권한 보유자 목록 |
| **2.6.4 데이터베이스 접근** | Pod IP가 바뀌어도 **보안그룹 기준으로 DB 접근 통제** | DB 보안그룹 규칙 관리 | RDS 보안그룹 인바운드 규칙 |
| **2.6.7 인터넷 접속 통제** | 프라이빗 서브넷 전용 | NAT 경로 제거 시 VPC 엔드포인트 구성 | 라우팅 테이블, VPC 엔드포인트 목록 |
| **2.7.1 암호정책 적용** | Pod 임시 스토리지 기본 암호화 | EFS 전송·저장 암호화, Secret 관리 | EFS 암호화 설정, 시크릿 저장소 연동 |
| **2.9.4 로그 및 접속기록 관리** | 내장 Fluent Bit로 Pod가 사라져도 로그를 즉시 중앙 수집 | `aws-logging` ConfigMap 구성, 보존기간, 애플리케이션 접속기록 | ConfigMap, 로그 그룹 보존 설정 |
| **2.10.2 클라우드 보안** | 노드·OS 운영이 AWS 책임 | 책임 분담 문서화 | 책임 분담표 |
| **2.10.8 패치관리** | 실행 환경(OS, 런타임, kubelet) 패치를 AWS가 수행 | 이미지 재빌드, 패치에 따른 Pod 축출 대비(PDB) | PDB 설정, 이미지 재빌드 이력 |
| **2.10.9 악성코드 통제** | 특권·호스트 접근 불가로 노드 감염 경로 없음 | **노드 백신 설치 불가, GuardDuty Runtime Monitoring 미지원** → 이미지 스캔, 읽기 전용 파일시스템, 사이드카형 탐지 등 **대체 통제를 반드시 문서화** | 위험평가서(대체 통제 근거), 이미지 스캔 리포트 |
| **2.11.3 이상행위 분석 및 모니터링** | — | 런타임 탐지 수단 별도 확보, 감사 로그 기반 탐지 | 탐지 룰, 경보 설정 |

---

## 5. 주의사항과 한계

1. **네트워크 정책(NetworkPolicy) 미지원**: 영역 분리는 **Pod별 보안그룹**과 서브넷 분리로 설계해야 합니다.
2. **런타임 위협 탐지 공백**: GuardDuty Runtime Monitoring이 EKS on Fargate를 지원하지 않고 DaemonSet도 쓸 수 없습니다. 런타임 탐지가 필요하면 사이드카 방식 제품을 검토하고, 2.10.9·2.11.3 대체 통제를 위험평가에 적어 두세요.
3. **EKS Pod Identity 대신 IRSA**: IMDS가 없으므로 IAM 권한은 IRSA(IAM Roles for Service Accounts)로 부여합니다.
4. **`kubectl exec`는 여전히 동작**: Fargate도 Kubernetes API 경로는 열려 있습니다. [exec/debug 차단 가이드](k8s-exec-debug-complete-security-guide-v3.md)의 RBAC 정책을 적용하세요.
5. **기능 제약**: GPU, EBS 볼륨 마운트, 대체 CNI, Fargate Spot은 지원되지 않습니다. 영구 스토리지는 EFS(정적 프로비저닝)를 씁니다.
6. **패치에 따른 Pod 재생성**: AWS 패치 과정에서 축출에 실패한 Pod는 삭제될 수 있으므로 PDB와 복제본 수를 설계합니다.

---

## 6. 권장 설정 예시

### ① 개인정보 처리 네임스페이스 전용 Fargate 프로파일 (Terraform)
```hcl
resource "aws_eks_fargate_profile" "pii" {
  cluster_name           = var.cluster_name
  fargate_profile_name   = "pii-workloads"
  pod_execution_role_arn = aws_iam_role.fargate_pod_execution.arn
  subnet_ids             = var.private_subnet_ids   # 프라이빗 서브넷만 지정 가능

  selector {
    namespace = "pii"
    labels = {
      "workload-class" = "pii"
    }
  }
}
```

### ② Pod 단위 보안그룹으로 DB 접근 제한 (2.6.1 / 2.6.4)
```yaml
apiVersion: vpcresources.k8s.aws/v1beta1
kind: SecurityGroupPolicy
metadata:
  name: pii-app-sg
  namespace: pii
spec:
  podSelector:
    matchLabels:
      app: pii-processor
  securityGroups:
    groupIds:
      - sg-0123456789abcdef0   # RDS 인바운드에서 이 보안그룹만 허용
```

### ③ 내장 로그 라우터로 CloudWatch Logs 전송 (2.9.4)
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: aws-observability
  labels:
    aws-observability: enabled
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: aws-logging
  namespace: aws-observability
data:
  output.conf: |
    [OUTPUT]
        Name cloudwatch_logs
        Match *
        region ap-northeast-2
        log_group_name /eks/fargate/pii
        log_stream_prefix fargate-
        auto_create_group true
```

> Pod 실행 역할에 CloudWatch Logs 쓰기 권한이 있어야 하며, 로그 그룹에는 법정 보존기간 이상을 설정합니다.

---

## 7. 이런 경우에 적합합니다

- 심사에서 **"주요 서비스는 독립 서버로 운영"** 요구를 받는 개인정보 처리 워크로드
- 멀티테넌트 환경에서 테넌트 간 격리를 강하게 증명해야 하는 경우
- 노드 운영 인력이 없고, 워크로드가 DaemonSet·GPU·특권 기능을 필요로 하지 않는 경우

> 권장 조합: 민감 워크로드는 **Fargate**, 일반 워크로드와 DaemonSet 기반 보안 도구가 필요한 워크로드는 **Auto Mode/관리형 노드그룹**으로 나누어 배치합니다.

---

## 출처

- [EKS Fargate 개요와 고려사항](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html)
- [Fargate 프로파일](https://docs.aws.amazon.com/eks/latest/userguide/fargate-profile.html)
- [Fargate OS 패치 이벤트](https://docs.aws.amazon.com/eks/latest/userguide/fargate-pod-patching.html)
- [Fargate 로깅](https://docs.aws.amazon.com/eks/latest/userguide/fargate-logging.html)
- [Security Groups for Pods](https://docs.aws.amazon.com/eks/latest/userguide/security-groups-for-pods.html)
- [GuardDuty Runtime Monitoring](https://docs.aws.amazon.com/guardduty/latest/ug/runtime-monitoring.html)
