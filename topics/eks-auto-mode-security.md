# EKS Auto Mode 컨테이너 보안 가이드 (ISMS-P 매핑)

> 기술 구현 참고 자료입니다. 인증 기준 해석과 결함 판단은 인증기관과 심사원의 권한입니다.

---

## 1. 개요

**EKS Auto Mode**는 AWS가 EKS 컨트롤 플레인뿐 아니라 **워커 노드와 핵심 클러스터 기능(데이터 플레인)까지 운영하는** EKS 운영 모드입니다.

- 노드는 **EC2 관리형 인스턴스(EC2 managed instance)**로 실행되며, 인스턴스와 게스트 OS의 구성·패치·모니터링을 AWS가 맡습니다.
- 노드 OS는 컨테이너 전용으로 최적화된 **Bottlerocket 변형 AMI**입니다.
- 오토스케일링(Karpenter 기반), Pod 네트워킹과 네트워크 정책, 로드밸런서 연동, 블록 스토리지(EBS CSI), 클러스터 DNS, Pod Identity Agent가 애드온이 아니라 **기본 구성요소**로 제공됩니다.

한마디로, **"노드라는 서버를 고객이 관리하지 않는 EKS"**입니다. 서버 보안 통제(OS 하드닝, 패치, 접근제어)의 상당 부분이 AWS 책임으로 넘어갑니다.

---

## 2. 보안 관점의 주요 특징

| 특징 | 내용 | 보안상 의미 |
| :--- | :--- | :--- |
| **불변(Immutable) AMI** | 잠긴(locked-down) 소프트웨어 구성, **읽기 전용 루트 파일시스템** | 노드에 악성코드 설치·설정 변조가 어려움 |
| **SELinux Enforcing** | SELinux 강제 접근통제가 기본 적용 | 컨테이너 탈출 시 호스트 피해 범위를 커널 수준에서 제한 |
| **노드 직접 접속 차단** | **SSH와 SSM Session Manager 접속 불가**, 관리 작업은 EKS API·Kubernetes API로만 수행 | 서버접근제어를 우회하는 노드 접속 경로 자체가 없음 |
| **노드 최대 수명 21일** | 21일이 지나면 자동 교체 (NodePool에서 더 짧게 설정 가능) | 구성 드리프트 방지, 공격자의 장기 잠복 차단, 패치가 강제로 반영됨 |
| **자동 패치** | OS 업데이트, 보안 패치, Auto Mode 구성요소를 AWS가 적용 (PDB 준수) | 노드 패치 누락 결함을 원천적으로 줄임 |
| **스토리지 암호화** | 인스턴스 스토리지 암호화, 노드 생성 시 루트·데이터 볼륨 암호화 정책을 Auto Mode가 구성 | 노드 디스크 저장 데이터 보호 |
| **네트워크 정책 기본 지원** | Kubernetes NetworkPolicy를 기본 구성요소로 지원 | 별도 CNI 설치 없이 기본 차단(Default Deny) 구현 |
| **Pod Identity 기본 제공** | EKS Pod Identity Agent를 따로 설치할 필요 없음 | 노드 IAM 역할 대신 Pod 단위 최소 권한 적용이 쉬움 |
| **Nitro Sandbox (격리 파드)** | `runtimeClassName: isolated-sandbox` 또는 `confidential-sandbox` 지정 시 Nitro Enclaves 기반 샌드박스에서 Pod 실행 (Kubernetes 1.36 이상) | 민감 워크로드를 노드 커널과 분리해 실행 |

---

## 3. 아키텍처

### 3-1. 책임 분담 비교 (표준 EKS vs Auto Mode)

```mermaid
flowchart TB
    subgraph STD["표준 EKS (관리형 노드그룹)"]
        direction TB
        S1["애플리케이션 · 이미지 · 데이터"]:::cust
        S2["클러스터 설정 (RBAC, 엔드포인트, 로깅)"]:::cust
        S3["애드온 (VPC CNI, CoreDNS, EBS CSI, LB Controller)"]:::cust
        S4["노드 OS 하드닝 · 패치 · 접속통제"]:::cust
        S5["컨트롤 플레인 (API 서버, etcd)"]:::aws
        S6["인프라 (리전, AZ, 하드웨어)"]:::aws
        S1 --- S2 --- S3 --- S4 --- S5 --- S6
    end

    subgraph AUTO["EKS Auto Mode"]
        direction TB
        A1["애플리케이션 · 이미지 · 데이터"]:::cust
        A2["클러스터 설정 (RBAC, 엔드포인트, 로깅) · VPC"]:::cust
        A3["핵심 기능 (네트워킹·네트워크 정책, DNS, EBS CSI, LB, 오토스케일링)"]:::aws
        A4["노드 OS 하드닝 · 패치 · 접속통제 · 교체"]:::aws
        A5["컨트롤 플레인 (API 서버, etcd)"]:::aws
        A6["인프라 (리전, AZ, 하드웨어)"]:::aws
        A1 --- A2 --- A3 --- A4 --- A5 --- A6
    end

    classDef cust fill:#fde2e1,stroke:#c0392b,color:#000
    classDef aws fill:#dff3e4,stroke:#27ae60,color:#000
```

> 빨강: 고객 책임 / 초록: AWS 책임. ISMS-P **2.10.2 클라우드 보안**의 책임 분담 문서에 그대로 활용할 수 있습니다.

### 3-2. 보안 참조 아키텍처

```mermaid
flowchart LR
    OP["운영자 (망분리 단말 / VDI)"] -->|SSO + MFA| AC["K8s 지원 접근제어<br/>(세션 기록)"]
    AC -->|Private 엔드포인트| CP

    subgraph AWS["AWS 서울 리전"]
        subgraph EKS["EKS 컨트롤 플레인 (AWS 관리)"]
            CP["API 서버<br/>Access Entries · Audit 로그"]
        end

        subgraph VPC["고객 VPC (프라이빗 서브넷, NAT 없음)"]
            subgraph NODE["Auto Mode 노드 (EC2 관리형 인스턴스)"]
                direction TB
                N1["Bottlerocket 변형 AMI<br/>읽기 전용 루트 FS · SELinux Enforcing"]
                N2["SSH ✕ / SSM ✕<br/>최대 수명 21일 자동 교체"]
                P1["Pod A<br/>(Pod Identity)"]
                P2["Pod B<br/>(Nitro Sandbox)"]
            end
            VPCE["VPC 엔드포인트<br/>ECR · S3 · STS · CloudWatch Logs"]
        end

        ECR["ECR (승인 이미지, 서명 검증)"]
        LOG["CloudWatch Logs / CloudTrail<br/>S3 Object Lock"]
        GD["GuardDuty / Security Hub"]
    end

    CP -->|스케줄링 · 노드 관리| NODE
    NODE --> VPCE --> ECR
    CP -->|audit · authenticator 로그| LOG
    LOG --> GD
```

---

## 4. ISMS-P 인증기준 매핑

| ISMS-P 항목 | Auto Mode가 주는 이점 | 여전히 남는 고객 책임 | 심사 증적 예시 |
| :--- | :--- | :--- | :--- |
| **1.2.1 정보자산 식별** | 노드가 NodePool 단위로 자동 생성·교체되므로 자산 단위를 "NodePool/NodeClass"로 정의하기 쉬움 | 워크로드·이미지·네임스페이스 자산 목록 관리 | NodePool/NodeClass 매니페스트, 자동 추출 자산 목록 |
| **2.5.1 / 2.5.5 계정·특수권한** | 노드 OS 계정이 사실상 없음 (SSH/SSM 불가) → 서버 OS 특수계정 관리 대상 축소 | cluster-admin, Access Entries, 서비스어카운트 권한 관리 | Access Entry 목록, RBAC 추출 결과 |
| **2.6.1 네트워크 접근** | NetworkPolicy가 기본 구성요소 → 기본 차단 정책 적용이 쉬움 | 네임스페이스별 정책 작성·적용 | NetworkPolicy 목록, 정책 이벤트 로그 |
| **2.6.2 정보시스템 접근** | **노드에 대한 SSH/SSM 접속 경로 자체가 없음** → "접근제어 우회 경로" 중 노드 경로 제거 | `kubectl exec`/`debug` 경로 통제 (RBAC, PSA), API 엔드포인트 비공개 | AWS 문서(SSH/SSM 차단) 인용, exec 권한 보유자 목록 |
| **2.6.7 인터넷 접속 통제** | 프라이빗 서브넷 + VPC 엔드포인트 구성과 호환 | 노드 서브넷 라우팅, 이미지 반입 절차 | 라우팅 테이블, VPC 엔드포인트 목록 |
| **2.7.1 암호정책 적용** | 노드 루트·데이터 볼륨과 인스턴스 스토리지 암호화를 Auto Mode가 구성 | PV(EBS) 암호화 StorageClass 설정, Secret 봉투 암호화 키 관리 | StorageClass `encrypted: "true"`, EBS 기본 암호화 설정 |
| **2.9.4 로그 및 접속기록 관리** | — (컨트롤 플레인 로그는 표준 EKS와 동일하게 고객이 활성화) | audit/authenticator 로그 활성화, 애플리케이션 접속기록 | 로깅 설정 화면, 보존기간 설정 |
| **2.10.8 패치관리** | **OS·보안 패치 자동 적용, 최대 21일마다 노드 교체** → 노드 패치 누락 결함 감소 | 컨테이너 이미지 재빌드·재배포, 쿠버네티스 버전 업그레이드 계획 | 노드 교체 이력(노드 생성 시각), NodePool `expireAfter` 설정 |
| **2.10.2 클라우드 보안** | 노드 OS 운영까지 AWS 책임으로 이동 (책임 분담 명확화) | 책임 분담 문서화, 클러스터 설정 관리 | 3-1 책임 분담표, AWS 공식 문서 |
| **2.10.9 악성코드 통제** | 읽기 전용 루트 FS + 불변 AMI로 노드 악성코드 상주 가능성 감소 | 노드에 기존 백신 에이전트 설치 불가 → DaemonSet 기반 런타임 탐지, 이미지 스캔으로 **대체 통제 문서화** | 위험평가서(대체 통제), 런타임 탐지 설정, 이미지 스캔 리포트 |
| **2.11.3 이상행위 분석 및 모니터링** | 불변 노드이므로 "노드 변경 = 이상 신호"로 판단하기 쉬움 | GuardDuty 등 위협 탐지 활성화·대응 | GuardDuty 탐지 설정, 대응 기록 |
| **2.12.1 재해·재난 대비** | 장애 노드 자동 교체, ARC Zonal Shift 연동 | Multi-AZ 배포, PDB, 백업 | NodePool AZ 설정, PDB 목록 |

---

## 5. 주의사항과 한계

1. **Kubernetes API 경로는 여전히 열려 있음**: SSH/SSM은 막혀도 `kubectl exec`, `kubectl debug`(임시 컨테이너, 노드 디버그 파드)는 RBAC가 허용하면 동작합니다. [exec/debug 차단 가이드](k8s-exec-debug-complete-security-guide-v3.md)의 RBAC·PSA 정책을 함께 적용하세요.
2. **호스트 설치형 보안 에이전트 불가**: 노드에 직접 소프트웨어를 설치할 수 없습니다. 모니터링·보안 도구는 **DaemonSet**으로 배포해야 하므로, 사용 중인 백신/EDR 제품이 DaemonSet 방식을 지원하는지 확인하세요.
3. **커스텀 AMI 불가**: 기관 표준 하드닝 이미지(CIS 하드닝 AMI 등)를 쓸 수 없습니다. 대신 AWS가 관리하는 Bottlerocket 변형 AMI의 보안 특성을 지침과 위험평가에 근거로 적습니다.
4. **NodeClass 태그 선택자 주의**: 서브넷·보안그룹을 태그로 선택하면 **나중에 같은 태그가 붙은 리소스도 자동으로 사용**됩니다. 엄격한 통제가 필요하면 Auto Mode 클러스터 IAM 역할의 `ec2:CreateNetworkInterface` 권한을 특정 서브넷·보안그룹으로 제한하세요.
5. **노드 21일 교체에 따른 PDB 설계**: 노드 교체를 막는 PDB가 있으면 자동 업데이트가 지연되거나 수동 조치가 필요할 수 있습니다.
6. **PV(EBS)는 완전 관리 대상이 아님**: Kubernetes로 만든 영구 볼륨은 StorageClass에서 암호화를 직접 켜야 합니다.

---

## 6. 권장 설정 예시

### ① 암호화된 StorageClass (2.7.1)
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: auto-ebs-encrypted
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: ebs.csi.eks.amazonaws.com   # Auto Mode 내장 EBS CSI
volumeBindingMode: WaitForFirstConsumer
parameters:
  type: gp3
  encrypted: "true"
  # kmsKeyId: arn:aws:kms:ap-northeast-2:<계정ID>:key/<키ID>   # 고객 관리 키 사용 시
```

### ② 민감 워크로드 격리용 NodePool (노드 수명 단축 + 전용 노드)
```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: pii-workloads
spec:
  template:
    metadata:
      labels:
        workload-class: pii
    spec:
      nodeClassRef:
        group: eks.amazonaws.com
        kind: NodeClass
        name: default
      expireAfter: 168h            # 7일마다 노드 교체 (최대 21일)
      taints:
        - key: workload-class
          value: pii
          effect: NoSchedule       # 개인정보 처리 워크로드만 배치
      requirements:
        - key: eks.amazonaws.com/instance-category
          operator: In
          values: ["m", "c", "r"]
```

### ③ Nitro Sandbox로 민감 Pod 격리 실행
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pii-processor
spec:
  runtimeClassName: isolated-sandbox   # 또는 confidential-sandbox
  containers:
    - name: app
      image: <계정ID>.dkr.ecr.ap-northeast-2.amazonaws.com/approved/pii-processor@sha256:<digest>
```

> 필드와 지원 버전은 Auto Mode 업데이트에 따라 바뀔 수 있으므로 적용 전에 최신 EKS 문서로 확인하세요.

---

## 7. 이런 경우에 적합합니다

- 노드 OS 패치·하드닝·접속통제 결함을 반복해서 지적받는 조직
- 운영 인력이 적어 노드 관리 부담을 줄이고 싶은 조직
- 서버접근제어 솔루션을 노드까지 확장하기 어려운 조직 (노드 접속 경로 자체가 없음)

---

## 출처

- [EKS Auto Mode 개요](https://docs.aws.amazon.com/eks/latest/userguide/automode.html)
- [EKS Auto Mode 보안 고려사항](https://docs.aws.amazon.com/eks/latest/userguide/auto-security.html)
- [EKS Auto Mode 노드 업그레이드와 최대 수명](https://docs.aws.amazon.com/eks/latest/userguide/auto-upgrade.html)
- [EKS 샌드박싱 (isolated / confidential pods)](https://docs.aws.amazon.com/eks/latest/userguide/sandboxing.html)
- [EKS 네트워크 정책](https://docs.aws.amazon.com/eks/latest/userguide/cni-network-policy.html)
