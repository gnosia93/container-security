# EKS Hybrid Nodes 컨테이너 보안 가이드 (ISMS-P 매핑)

> 기술 구현 참고 자료입니다. 인증 기준 해석과 결함 판단은 인증기관과 심사원의 권한입니다.

---

## 1. 개요

**EKS Hybrid Nodes**는 **온프레미스·엣지의 물리 서버나 VM을 EKS 클러스터의 워커 노드로 붙이는** 기능입니다.

- **컨트롤 플레인(API 서버, etcd)은 AWS 리전에서 AWS가 운영**하고, **하이브리드 노드는 고객이 온프레미스에서 운영**합니다.
- 노드와 컨트롤 플레인은 **AWS Site-to-Site VPN, AWS Direct Connect, 또는 고객 VPN**으로 연결되며, 클러스터 생성 시 지정한 VPC·서브넷을 통해 통신합니다.
- 노드는 `nodeadm` CLI로 클러스터에 가입하며, **AWS SSM 하이브리드 활성화** 또는 **AWS IAM Roles Anywhere**가 발급하는 **임시 IAM 자격증명**으로 인증합니다.
- EKS 애드온, **EKS Pod Identity**, **Access Entries**, 클러스터 인사이트, 연장 버전 지원 등 대부분의 EKS 기능을 그대로 씁니다.
- 과금은 클러스터에 붙어 있는 하이브리드 노드의 vCPU 시간 단위입니다.

한마디로, **"데이터와 워크로드는 우리 전산실에, 쿠버네티스 관리는 AWS에"** 두는 구성입니다. 개인정보를 온프레미스에 그대로 두면서 컨트롤 플레인 운영 부담과 보안 위험을 AWS로 넘길 수 있습니다.

---

## 2. 보안 관점의 주요 특징

| 특징 | 내용 | 보안상 의미 |
| :--- | :--- | :--- |
| **데이터 위치 유지** | 워크로드와 데이터는 온프레미스 노드에서 실행 | 개인정보·금융 데이터를 기존 전산실에 둔 채 컨테이너화 가능 |
| **관리형 컨트롤 플레인** | API 서버·etcd를 AWS가 운영, 패치, 확장 | 온프레미스 쿠버네티스에서 가장 관리가 어려운 etcd·API 서버 보안 부담 제거 |
| **IAM 기반 통합 인증** | 사람은 Access Entries(IAM), 노드는 SSM 하이브리드 활성화·IAM Roles Anywhere 임시 자격증명 | 장기 자격증명·공유 kubeconfig 없이 통합 계정 관리 |
| **Pod 단위 AWS 권한** | EKS Pod Identity 지원 | 온프레미스 Pod도 최소 권한 IAM 역할로 AWS 서비스 접근 |
| **중앙 감사·관측** | 컨트롤 플레인 audit 로그, CloudTrail, CloudWatch, Amazon Managed Service for Prometheus 연동 | 온프레미스·클라우드 클러스터의 감사 기록을 한 곳에서 관리 |
| **사설 연결 지원** | Direct Connect / VPN으로 컨트롤 플레인 통신을 완전히 사설로 구성 가능 | 인터넷을 거치지 않는 관리 경로 (망분리 친화적) |
| **CNI 선택 (Cilium / Calico)** | 하이브리드 노드는 Cilium 또는 Calico 사용 (기본 오버레이) | 해당 CNI의 NetworkPolicy(및 확장 정책)로 기본 차단 구현 |
| **기존 보안 솔루션 유지** | 노드 OS를 고객이 관리 | 기존 백신, EDR, 서버접근제어, 자산관리 에이전트를 그대로 적용 가능 |
| **불변 OS 선택 가능** | VMware vSphere 환경에서는 Bottlerocket 지원 (그 외 AL2023(가상화 환경), Ubuntu, RHEL 검증) | 온프레미스에서도 불변·최소 OS로 공격 표면 축소 |

---

## 3. 아키텍처

### 3-1. 전체 구성

```mermaid
flowchart LR
    subgraph ONP["온프레미스 전산실 (고객 책임)"]
        direction TB
        subgraph HN["하이브리드 노드 (물리 서버 / VM)"]
            direction TB
            OS["노드 OS (Bottlerocket·AL2023·Ubuntu·RHEL)<br/>고객 하드닝 · 패치 · 백신/EDR"]
            AG["nodeadm · kubelet<br/>Cilium / Calico CNI"]
            P1["Pod (개인정보 처리)"]
            P2["Pod (일반 업무)"]
        end
        DB[("온프레미스 DB<br/>(개인정보)")]
        PAM["서버접근제어 · DB접근제어"]
        FW["온프레미스 방화벽 / 라우터<br/>Remote Node·Pod CIDR 라우팅"]
        P1 --> DB
        PAM -.-> HN
    end

    subgraph AWS["AWS 서울 리전 (AWS 관리 + 고객 설정)"]
        direction TB
        subgraph VPC["클러스터 VPC"]
            TGW["Transit Gateway / VGW"]
            ENI["EKS 교차 계정 ENI"]
            VPCE["VPC 엔드포인트<br/>ECR · S3 · STS · SSM"]
        end
        CP["EKS 컨트롤 플레인<br/>API 서버 · etcd (AWS 관리)<br/>Private 엔드포인트"]
        IDP["SSM 하이브리드 활성화<br/>또는 IAM Roles Anywhere"]
        LOG["CloudWatch Logs · CloudTrail<br/>audit / authenticator 로그"]
        ECR["ECR (승인 이미지)"]
    end

    FW <-->|"Direct Connect / Site-to-Site VPN<br/>(사설 연결)"| TGW
    TGW --- ENI --- CP
    TGW --- VPCE
    VPCE --- ECR
    AG -->|임시 IAM 자격증명| IDP
    CP --> LOG
```

### 3-2. 통신 방향과 방화벽 정책

```mermaid
sequenceDiagram
    participant N as 하이브리드 노드 (kubelet)
    participant P as 노드 위 Pod / 웹훅
    participant FW as 온프레미스 방화벽
    participant CP as EKS 컨트롤 플레인 (VPC ENI)

    Note over N,CP: 아웃바운드 (온프레미스 → AWS)
    N->>FW: TCP 443 (API 서버)
    FW->>CP: 사설 연결로 전달
    Note over N,CP: 인바운드 (AWS → 온프레미스)
    CP->>FW: kubelet API (TCP 10250) - logs/exec/메트릭
    FW->>N: Remote Node CIDR로 전달
    CP->>FW: 웹훅 호출 (선택, 노드에 웹훅이 있을 때)
    FW->>P: Remote Pod CIDR로 전달
```

> 컨트롤 플레인 → 노드(kubelet) 방향의 인바운드가 반드시 필요합니다. 방화벽 규칙은 **출발지를 클러스터 VPC 서브넷으로만 제한**하고, 전체 포트·프로토콜 목록은 EKS 하이브리드 노드 네트워킹 문서로 확인합니다.

---

## 4. ISMS-P 인증기준 매핑

| ISMS-P 항목 | Hybrid Nodes가 주는 이점 | 여전히 남는 고객 책임 | 심사 증적 예시 |
| :--- | :--- | :--- | :--- |
| **1.2.1 정보자산 식별** | 온프레미스·클라우드 노드를 하나의 EKS API로 조회 (자동 추출 목록 일원화) | 물리 서버·VM 자산 등록, 노드 라벨로 중요도 표시 | `kubectl get nodes` 자동 추출 목록, 기존 자산관리 시스템 등록 내역 |
| **2.4.x 물리 보안** | 데이터가 기존 통제된 전산실에 머묾 | 전산실 출입통제 등 물리 보안 전부 | 기존 물리 보안 증적 |
| **2.5.1 / 2.5.3 계정·인증** | 사람은 IAM Identity Center + Access Entries, 노드는 **임시 IAM 자격증명** → 공유 kubeconfig·장기 인증서 제거 | SSM 활성화 코드·Roles Anywhere 인증서 보관과 폐기 | Access Entry 목록, Roles Anywhere 신뢰 앵커·프로파일 설정 |
| **2.5.5 특수 계정 및 권한 관리** | 컨트롤 플레인 관리자(etcd 루트 등) 계정이 고객 측에 없음 | cluster-admin, 하이브리드 노드 IAM 역할, 노드 OS root 계정 | 하이브리드 노드 IAM 역할 정책, OS 특수계정 목록 |
| **2.6.1 네트워크 접근** | Cilium/Calico NetworkPolicy로 Pod 간 기본 차단, 기존 온프레미스 망 분리와 결합 | Remote Node/Pod CIDR 설계, 방화벽 규칙 | NetworkPolicy 목록, 방화벽 정책, 네트워크 구성도 |
| **2.6.2 정보시스템 접근** | 노드가 온프레미스에 있으므로 **기존 서버접근제어 솔루션을 노드에 그대로 적용** 가능 | `kubectl exec` 경로 통제, SSM 하이브리드 활성화 사용 시 `ssm:StartSession` 차단 | 서버접근제어 정책, exec 권한 보유자 목록 |
| **2.6.7 인터넷 접속 통제** | Private 엔드포인트 + Direct Connect/VPN으로 **인터넷 없이** 컨트롤 플레인과 통신 | 이미지·애드온 다운로드 경로를 VPC 엔드포인트나 사내 레지스트리로 한정 | 엔드포인트 설정(Private), 방화벽 아웃바운드 규칙 |
| **2.7.1 암호정책 적용** | 컨트롤 플레인 통신 TLS, Secret 봉투 암호화(KMS) | 노드 디스크 암호화, 전송 구간(VPN/MACsec) 암호화 | 디스크 암호화 설정, VPN 터널 설정 |
| **2.9.4 로그 및 접속기록 관리** | 온프레미스 클러스터의 **API 감사 로그가 AWS에 중앙 저장** (위·변조 방지 저장 구성 용이) | 노드·Pod 로그 수집, 애플리케이션 접속기록 | 컨트롤 플레인 로깅 설정, 로그 보존·Object Lock 설정 |
| **2.10.2 클라우드 보안** | 컨트롤 플레인 운영은 AWS 책임 | **노드·OS·하드웨어·네트워크는 전부 고객 책임** → 책임 경계를 명확히 문서화 | 책임 분담표 (아래 5장) |
| **2.10.8 패치관리** | 컨트롤 플레인 패치·버전 지원을 AWS가 수행 | 노드 OS 패치, `nodeadm`·kubelet 업그레이드 | OS 패치 현황, 노드 버전 목록 |
| **2.10.9 악성코드 통제** | **기존 백신·EDR을 노드에 설치 가능** (클라우드 노드보다 기존 증적 체계 유지가 쉬움) | 백신 설치·업데이트, 컨테이너 런타임 탐지 | 노드 백신 설치 현황 |
| **2.12.1 재해·재난 대비** | 같은 클러스터에 클라우드 노드를 섞어 **클라우드로 확장(burst-to-cloud)** 가능 | 온프레미스↔AWS 연결 이중화, 연결 단절 시 운영 절차 | 연결 이중화 구성도, DR 훈련 기록 |
| **3.3.4 개인정보 국외이전** | 데이터 처리는 국내 온프레미스에서 수행 | **서울 리전에 클러스터 생성**, 로그에 개인정보가 들어가지 않도록 관리 | 클러스터 리전 설정, 로그 마스킹 정책 |

---

## 5. 책임 분담

```mermaid
flowchart TB
    L1["애플리케이션 · 이미지 · 데이터"]:::cust
    L2["클러스터 설정 (RBAC, Access Entries, 로깅, NetworkPolicy)"]:::cust
    L3["CNI (Cilium / Calico) · 애드온 구성"]:::cust
    L4["노드 OS · nodeadm · kubelet · 백신/EDR"]:::cust
    L5["물리 서버 · 전산실 · 온프레미스 네트워크 · VPN/DX 단말"]:::cust
    L6["EKS 컨트롤 플레인 (API 서버, etcd, 교차 계정 ENI)"]:::aws
    L7["AWS 리전 인프라"]:::aws
    L1 --- L2 --- L3 --- L4 --- L5
    L5 -.사설 연결.- L6 --- L7

    classDef cust fill:#fde2e1,stroke:#c0392b,color:#000
    classDef aws fill:#dff3e4,stroke:#27ae60,color:#000
```

> Auto Mode·Fargate와 달리 **노드 보안 책임은 전부 고객에게 남습니다.** 이점은 "컨트롤 플레인 위험 제거 + 데이터 위치 유지 + 기존 보안 체계 재사용"에 있습니다.

---

## 6. 주의사항과 한계

1. **엔드포인트는 Public 또는 Private 중 하나로**: "Public and Private"을 선택하면 하이브리드 노드가 API 서버를 항상 공인 IP로 조회해 가입에 실패할 수 있습니다. 보안상 **Private 엔드포인트 + 사설 연결**을 권장합니다.
2. **연결 신뢰성 필수**: 안정적인 연결이 필요합니다(권장 100Mbps 이상, 왕복 지연 200ms 이하). 연결이 자주 끊기는 환경(DDIL)에는 적합하지 않으며, 이 경우 EKS Anywhere를 검토합니다.
3. **SSM 하이브리드 활성화 사용 시 노드가 SSM 관리형 인스턴스로 등록됨**: Session Manager로 노드에 접속할 수 있는 경로가 생깁니다. IAM에서 `ssm:StartSession`을 비상 계정으로 제한하고 CloudTrail로 탐지하세요([exec/debug 차단 가이드](k8s-exec-debug-complete-security-guide-v3.md) 6장 참고). 기존 PKI가 있다면 IAM Roles Anywhere가 대안입니다.
4. **VPC CNI 미사용**: Pod 보안그룹(Security Groups for Pods) 같은 VPC CNI 기능은 쓸 수 없습니다. Pod 간 통제는 Cilium/Calico 정책으로 설계합니다.
5. **CIDR 설계**: 온프레미스 노드·Pod CIDR은 RFC 1918 또는 CGNAT 대역이어야 하며, VPC CIDR·서비스 CIDR과 겹치면 안 됩니다. 클러스터당 Remote Node/Pod 네트워크 CIDR은 각각 최대 15개입니다.
6. **클라우드 위에서는 사용 불가**: AWS 리전, Local Zones, Outposts, 타 클라우드 위의 서버는 하이브리드 노드로 지원되지 않습니다.
7. **보안 서비스 지원 범위 확인**: GuardDuty Runtime Monitoring 등 AWS 보안 서비스의 하이브리드 노드 지원 여부는 서비스별 최신 문서로 확인하고, 지원되지 않으면 기존 온프레미스 탐지 체계로 보완합니다.

---

## 7. 권장 설정 예시

### ① 하이브리드 노드용 EKS 클러스터 (Private 엔드포인트 + 감사 로그)
```hcl
resource "aws_eks_cluster" "hybrid" {
  name     = var.cluster_name
  role_arn = aws_iam_role.eks_cluster_role.arn

  access_config {
    authentication_mode = "API"   # Access Entries 사용
  }

  vpc_config {
    subnet_ids              = var.private_subnet_ids
    endpoint_private_access = true
    endpoint_public_access  = false   # Public+Private 혼용 금지
  }

  remote_network_config {
    remote_node_networks {
      cidrs = ["10.80.0.0/16"]        # 온프레미스 노드 대역
    }
    remote_pod_networks {
      cidrs = ["10.90.0.0/16"]        # Cilium/Calico Pod 대역
    }
  }

  enabled_cluster_log_types = ["api", "audit", "authenticator"]
}
```

### ② nodeadm 노드 설정 (IAM Roles Anywhere 사용)
```yaml
apiVersion: node.eks.aws/v1alpha1
kind: NodeConfig
spec:
  cluster:
    name: my-hybrid-cluster
    region: ap-northeast-2
  hybrid:
    iamRolesAnywhere:
      nodeName: onprem-node-01
      trustAnchorArn: arn:aws:rolesanywhere:ap-northeast-2:<계정ID>:trust-anchor/<ID>
      profileArn: arn:aws:rolesanywhere:ap-northeast-2:<계정ID>:profile/<ID>
      roleArn: arn:aws:iam::<계정ID>:role/EKSHybridNodeRole
      certificatePath: /etc/iam/pki/server.pem
      privateKeyPath: /etc/iam/pki/server.key   # 권한 0600, root 소유로 보호
```

### ③ Cilium 기본 차단 정책 (2.6.1)
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: pii
spec:
  podSelector: {}
  policyTypes: ["Ingress", "Egress"]
```

> 기본 차단 후 DNS(kube-dns, UDP/TCP 53)와 필요한 통신만 허용하는 정책을 추가합니다. 필드와 지원 버전은 적용 전에 최신 문서로 확인하세요.

---

## 8. 이런 경우에 적합합니다

- 개인정보·금융 데이터를 **온프레미스에서 처리해야 하는** 조직 (망분리, 데이터 위치 요건)
- 온프레미스 쿠버네티스의 **컨트롤 플레인(etcd, API 서버) 보안·패치 부담**을 덜고 싶은 조직
- 기존 서버 보안 솔루션(백신, 서버접근제어, 자산관리)과 **증적 체계를 그대로 유지**하면서 컨테이너를 도입하려는 조직
- 온프레미스 용량이 부족할 때 같은 클러스터로 클라우드 노드를 늘리려는 조직

---

## 출처

- [EKS Hybrid Nodes 개요](https://docs.aws.amazon.com/eks/latest/userguide/hybrid-nodes-overview.html)
- [하이브리드 노드 사전 요구사항](https://docs.aws.amazon.com/eks/latest/userguide/hybrid-nodes-prereqs.html)
- [하이브리드 노드 네트워킹 (포트·프로토콜)](https://docs.aws.amazon.com/eks/latest/userguide/hybrid-nodes-networking.html)
- [하이브리드 노드 자격증명 준비](https://docs.aws.amazon.com/eks/latest/userguide/hybrid-nodes-creds.html)
- [하이브리드 노드 CNI 구성](https://docs.aws.amazon.com/eks/latest/userguide/hybrid-nodes-cni.html)
- [하이브리드 노드 네트워크 단절 모범 사례](https://docs.aws.amazon.com/eks/latest/best-practices/hybrid-nodes-network-disconnections.html)
