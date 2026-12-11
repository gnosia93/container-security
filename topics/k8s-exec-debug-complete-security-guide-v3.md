# Kubernetes 컨테이너 및 노드 내부 접근(`exec`, `debug`) 완벽 차단 통합 보안 가이드

쿠버네티스(Kubernetes) 환경에서 보안을 강화하기 위해 `kubectl exec` 및 `kubectl debug`를 통한 컨테이너/노드 내부 진입 경로를 다계층(Defense-in-Depth)으로 차단하는 전략과, 워커 노드 OS(AWS Bottlerocket vs Amazon Linux 2023)별 보안 조치, 실전 적용 코드(YAML, TOML, Terraform, Karpenter), 그리고 감사 로그 탐지 체계까지 모두 정리한 최종 통합 문서입니다.

---

## 1. 핵심 개념: `kubectl exec`와 `kubectl debug` 차단 원리

* **`kubectl exec`:** 실행 중인 파드(Pod)의 컨테이너 내부로 직접 들어가 명령어나 셸(`/bin/sh`, `/bin/bash`)을 실행하는 명령어입니다. 쿠버네티스 API의 `pods/exec` 서브 리소스를 사용합니다.
* **`kubectl debug`:** 셸이 없는 컨테이너 옆에 디버깅용 임시 컨테이너(Ephemeral Container)를 붙이거나(`pods/ephemeralcontainers`), 워커 노드 자체에 특권 파드를 띄워(`kubectl debug node/...`) 내부를 들여다보는 기능입니다.
* **핵심 원칙:** 호스트 OS에 셸이 없더라도 쿠버네티스 API 권한과 컨테이너 이미지가 열려 있으면 파드 내부 진입이 가능하므로, **API 권한(RBAC) → 클러스터 정책(PSA/Kyverno/OPA) → 컨테이너 이미지 → 워커 노드 OS(Terraform/Karpenter) → 감사 로그 탐지**의 5계층으로 방어막을 구축해야 합니다.

---

## 2. 계층별(Layer) 심층 방어 전략 (예방 4계층 + 탐지는 6장)

### ① 쿠버네티스 API 권한(RBAC) 차단 (필수)
* 일반 개발자 및 서비스 계정의 Role/ClusterRole에서 **`pods/exec`**와 **`pods/ephemeralcontainers`** 권한을 완전히 제외하고, 조회(`get`, `list`, `watch`) 및 로그(`pods/log`) 권한만 부여합니다.
* 같은 효과를 내는 우회 권한도 함께 제외합니다.
  * `pods/attach`, `pods/portforward`: 실행 중인 컨테이너 프로세스에 붙거나 내부 포트로 직접 접근합니다.
  * `nodes/proxy`: kubelet API를 통해 API 서버의 `pods/exec` 권한 검사 없이 컨테이너에서 명령을 실행할 수 있습니다.
  * `pods` `create` 및 워크로드(Deployment 등) 생성·수정 권한: 셸이 있는 새 파드를 만들거나 `kubectl debug --copy-to`로 파드 복제본을 띄워 진입할 수 있으므로, 운영 환경에서는 CI/CD·GitOps 주체에게만 부여합니다.
* RBAC는 허용 규칙의 합집합이므로, 다른 Role/ClusterRoleBinding이 권한을 주고 있지 않은지 `kubectl auth can-i create pods/exec --as=<사용자> -n <네임스페이스>`로 확인합니다.
* `cluster-admin` 권한 사용을 최소화하고 비상용(Break-glass) 계정으로만 분리 운영합니다.

### ② 클러스터 보안 정책 엔진(PSA / Kyverno / OPA Gatekeeper) 적용
* **Pod Security Admission (PSA):** 네임스페이스에 `restricted` 레벨을 적용하여, `kubectl debug node/...` 등을 통해 호스트 경로(`hostPath`)나 호스트 프로세스(`hostPID`)에 접근하는 특권 디버깅 파드 생성을 차단합니다. 노드 디버깅 파드는 kubectl 현재 컨텍스트의 네임스페이스(기본값 `default`)에 생성되므로, 운영 네임스페이스뿐 아니라 `default`를 포함한 모든 네임스페이스에 적용해야 합니다.
* **Kyverno / OPA Gatekeeper:** `ephemeralContainers` 필드가 포함된 파드 업데이트 요청을 클러스터 입구(Admission)에서 전면 거부하여, 관리자 권한을 가진 사용자의 실수나 우회 접근까지 차단합니다.

### ③ 최소 권한 컨테이너 이미지 사용 (Distroless)
* 애플리케이션 빌드 시 **Distroless**, **Scratch**, **Chainguard** 등 셸(`/bin/sh`, `/bin/bash`)과 패키지 매니저(`apt`, `apk`, `curl` 등)가 제거된 이미지를 사용합니다.
* 권한이 우회되더라도 컨테이너 내부에 실행할 바이너리 자체가 존재하지 않아 명령 실행이 불가능합니다.

### ④ 워커 노드 OS별 우회 접근 차단 (Bottlerocket vs Amazon Linux 2023)

| 구분 | AWS Bottlerocket | Amazon Linux 2023 (AL2023) |
| :--- | :--- | :--- |
| **호스트 셸 (`sh`/`bash`)** | **없음** (별도 관리 컨테이너 사용) | **있음** (기본 Fedora 기반 리눅스 셸) |
| **패키지 매니저** | 없음 (불변 이미지 단위 업데이트) | 있음 (`dnf` 탑재) |
| **기본 보안 모듈** | dm-verity, SELinux (`Enforcing`) | SELinux (**기본값 `Permissive`**, `Enforcing` 전환 필요) |
| **파드 접근 차단 (`exec`/`debug`)** | RBAC + Policy + Distroless로 차단 | **동일하게** RBAC + Policy + Distroless로 차단 |
| **노드 우회 접근 차단 방법** | `admin` / `control` 컨테이너 비활성화 | **SSH 키 제거 + SSM 세션 차단 + IMDSv2 강제** |

* **AWS Bottlerocket 조치:** 노드 User Data 설정에서 `admin` 및 `control` 관리 컨테이너를 비활성화(`enabled = false`)하여, 노드에 접속한 뒤 호스트 루트 셸(`sheltie`)이나 `ctr` CLI로 파드 컨테이너에 강제 진입하는 경로를 차단합니다. (`admin` 컨테이너는 기본 비활성화, `control` 컨테이너는 기본 활성화 상태이며, `control`을 끄면 SSM을 통한 노드 관리도 불가능해지므로 비상 시 노드 교체 절차를 준비해 둡니다.)
* **Amazon Linux 2023 (AL2023) 조치:**
  1. **SSH 차단:** 노드 그룹 생성 시 EC2 Key Pair를 미지정하고, 보안 그룹에서 22번 포트를 닫습니다.
  2. **AWS SSM 통제:** IAM 정책에서 `ssm:StartSession` 권한을 제거하거나 비상용 관리자 역할에만 MFA 조건부로 제한합니다. (필요시 노드 IAM Role에서 `AmazonSSMManagedInstanceCore` 정책 제거 및 에이전트 비활성화)
  3. **SELinux Enforcing 전환:** AL2023의 SELinux 기본값은 `Permissive`(위반을 기록만 하고 차단하지 않음)입니다. 워크로드 호환성을 검증한 뒤 `Enforcing` 모드로 전환하여 컨테이너 프로세스의 호스트 탈출을 커널 레벨에서 방어합니다.
  4. **IMDSv2 강제:** 파드 내부에서 노드 IAM 권한을 탈취하지 못하도록 IMDSv2를 필수로 강제하고 `HttpPutResponseHopLimit`을 `1`로 설정합니다.

---

## 3. 쿠버네티스 실전 적용 정책 모음 (YAML)

### ① RBAC: `pods/exec` 및 `pods/ephemeralcontainers` 권한 제거
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: pod-readonly-no-exec
rules:
  # 파드·서비스·이벤트 및 로그 조회만 허용
  # (pods/exec, pods/attach, pods/portforward, pods/ephemeralcontainers, nodes/proxy 제외)
  - apiGroups: [""]
    resources:
      - pods
      - pods/log
      - pods/status
      - services
      - events
    verbs: ["get", "list", "watch"]
  # 디플로이먼트 등 워크로드 상태 조회
  - apiGroups: ["apps"]
    resources:
      - deployments
      - replicasets
      - statefulsets
      - daemonsets
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: dev-readonly-binding
  namespace: production  # 적용할 네임스페이스 지정
subjects:
  - kind: Group
    name: dev-team
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: pod-readonly-no-exec
  apiGroup: rbac.authorization.k8s.io
```

### ② Pod Security Admission (PSA): 특권 디버깅 파드 차단
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    # 정책 위반 파드 생성 즉시 거부
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/enforce-version: latest
    # 감사 로그 기록 및 경고 출력
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
```

### ③ Kyverno Policy: 임시 컨테이너(`ephemeralContainers`) 원천 차단
```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: block-ephemeral-containers
  annotations:
    policies.kyverno.io/title: Block Ephemeral Containers
    policies.kyverno.io/category: Security
    policies.kyverno.io/severity: high
    policies.kyverno.io/description: >-
      kubectl debug를 통한 임시 컨테이너(ephemeralContainers) 추가를 전면 차단합니다.
spec:
  background: false
  rules:
    - name: deny-ephemeral-containers
      match:
        any:
          - resources:
              kinds:
                - Pod
                # kubectl debug는 pods/ephemeralcontainers 하위 리소스로 요청되므로 반드시 포함
                - Pod/ephemeralcontainers
      validate:
        # Kyverno 1.13+ 규칙 단위 설정 (구버전은 spec.validationFailureAction: Enforce 사용)
        failureAction: Enforce
        message: "보안 정책에 의해 실행 중인 파드에 임시 컨테이너(kubectl debug)를 추가할 수 없습니다."
        pattern:
          spec:
            # ephemeralContainers 필드가 존재하거나 비어있지 않으면 거부
            X(ephemeralContainers): "null"
```

### ④ OPA Gatekeeper Policy: 임시 컨테이너(`ephemeralContainers`) 원천 차단
> 임시 컨테이너 추가는 `pods/ephemeralcontainers` 하위 리소스에 대한 `UPDATE` 요청입니다. Gatekeeper의 ValidatingWebhookConfiguration 규칙에 이 하위 리소스가 포함되어 있는지 먼저 확인하세요. 포함되지 않으면 아래 정책은 평가되지 않습니다.

```yaml
apiVersion: templates.gatekeeper.sh/v1
kind: ConstraintTemplate
metadata:
  name: k8sblockephemeralcontainers
spec:
  crd:
    spec:
      names:
        kind: K8sBlockEphemeralContainers
  targets:
    - target: admission.k8s.gatekeeper.sh
      rego: |
        package k8sblockephemeralcontainers

        violation[{"msg": msg}] {
          count(input.review.object.spec.ephemeralContainers) > 0
          msg := "보안 정책에 의해 실행 중인 파드에 임시 컨테이너(kubectl debug)를 추가할 수 없습니다."
        }
---
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sBlockEphemeralContainers
metadata:
  name: block-all-ephemeral-containers
spec:
  enforcementAction: deny
  match:
    kinds:
      - apiGroups: [""]
        kinds: ["Pod"]
```

---

## 4. AWS EKS 워커 노드 보안 자동화 (Terraform)

### ① Amazon Linux 2023 (AL2023) 노드 그룹 보안 설정
```hcl
# 1. 워커 노드 IAM Role (AmazonSSMManagedInstanceCore 제외)
resource "aws_iam_role" "eks_al2023_node_role" {
  name = "eks-al2023-hardened-node-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = {
        Service = "ec2.amazonaws.com"
      }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "node_policies" {
  for_each = toset([
    "arn:aws:iam::aws:policy/AmazonEKSWorkerNodePolicy",
    "arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy",
    "arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly"
    # AmazonSSMManagedInstanceCore 정책을 의도적으로 제외하여 SSM 세션 우회 차단
  ])

  policy_arn = each.value
  role       = aws_iam_role.eks_al2023_node_role.name
}

# 2. Launch Template (IMDSv2 강제 및 Hop Limit 1 제한)
resource "aws_launch_template" "al2023_hardened" {
  name_prefix = "eks-al2023-hardened-"

  metadata_options {
    http_endpoint               = "enabled"
    http_tokens                 = "required" # IMDSv2 강제
    http_put_response_hop_limit = 1          # 파드에서 노드 IAM 메타데이터 접근 차단
  }

  block_device_mappings {
    device_name = "/dev/xvda"
    ebs {
      volume_size           = 30
      volume_type           = "gp3"
      encrypted             = true
      delete_on_termination = true
    }
  }
}

# 3. EKS Managed Node Group (AL2023, SSH 키 미지정)
resource "aws_eks_node_group" "al2023_nodes" {
  cluster_name    = var.cluster_name
  node_group_name = "al2023-hardened-ng"
  node_role_arn   = aws_iam_role.eks_al2023_node_role.arn
  subnet_ids      = var.private_subnet_ids
  ami_type        = "AL2023_x86_64_STANDARD"

  # remote_access 블록을 정의하지 않아 SSH 접속 원천 차단

  launch_template {
    id      = aws_launch_template.al2023_hardened.id
    version = aws_launch_template.al2023_hardened.latest_version
  }

  scaling_config {
    desired_size = 2
    max_size     = 4
    min_size     = 2
  }
}
```

### ② AWS Bottlerocket 노드 그룹 보안 설정 (관리 컨테이너 비활성화)
```hcl
resource "aws_launch_template" "bottlerocket_hardened" {
  name_prefix = "eks-bottlerocket-hardened-"

  metadata_options {
    http_endpoint               = "enabled"
    http_tokens                 = "required"
    http_put_response_hop_limit = 1
  }

  # Bottlerocket 관리 컨테이너 비활성화 (Base64 인코딩)
  user_data = base64encode(<<-EOF
    [settings.host-containers.admin]
    enabled = false

    [settings.host-containers.control]
    enabled = false
  EOF
  )
}

resource "aws_eks_node_group" "bottlerocket_nodes" {
  cluster_name    = var.cluster_name
  node_group_name = "bottlerocket-hardened-ng"
  # 위에서 만든 SSM 정책 제외 노드 Role을 재사용 (이름만 al2023, OS 공통으로 사용 가능)
  node_role_arn   = aws_iam_role.eks_al2023_node_role.arn
  subnet_ids      = var.private_subnet_ids
  ami_type        = "BOTTLEROCKET_x86_64"

  launch_template {
    id      = aws_launch_template.bottlerocket_hardened.id
    version = aws_launch_template.bottlerocket_hardened.latest_version
  }

  scaling_config {
    desired_size = 2
    max_size     = 4
    min_size     = 2
  }
}
```

---

## 5. Karpenter 기반 노드 보안 설정 (`EC2NodeClass` v1)

Karpenter로 노드를 동적 프로비저닝하는 경우, `EC2NodeClass` 매니페스트에서 IMDSv2 강제 및 OS별 보안 설정을 적용합니다.

### ① Bottlerocket용 `EC2NodeClass` (관리 컨테이너 비활성화)
```yaml
apiVersion: karpenter.k8s.aws/v1
kind: EC2NodeClass
metadata:
  name: bottlerocket-hardened
spec:
  amiFamily: Bottlerocket
  amiSelectorTerms:
    - alias: bottlerocket@latest
  role: "KarpenterNodeRole-eks-cluster"
  subnetSelectorTerms:
    - tags:
        karpenter.sh/discovery: "eks-cluster"
  securityGroupSelectorTerms:
    - tags:
        karpenter.sh/discovery: "eks-cluster"
  metadataOptions:
    httpEndpoint: enabled
    httpProtocolIPv6: disabled
    httpPutResponseHopLimit: 1
    httpTokens: required
  userData: |
    [settings.host-containers.admin]
    enabled = false

    [settings.host-containers.control]
    enabled = false
```

### ② Amazon Linux 2023용 `EC2NodeClass` (SSM 에이전트 중지 및 IMDSv2 강제)
```yaml
apiVersion: karpenter.k8s.aws/v1
kind: EC2NodeClass
metadata:
  name: al2023-hardened
spec:
  amiFamily: AL2023
  amiSelectorTerms:
    - alias: al2023@latest
  role: "KarpenterNodeRole-eks-cluster" # AmazonSSMManagedInstanceCore 제외된 Role
  subnetSelectorTerms:
    - tags:
        karpenter.sh/discovery: "eks-cluster"
  securityGroupSelectorTerms:
    - tags:
        karpenter.sh/discovery: "eks-cluster"
  metadataOptions:
    httpEndpoint: enabled
    httpProtocolIPv6: disabled
    httpPutResponseHopLimit: 1
    httpTokens: required
  userData: |
    MIME-Version: 1.0
    Content-Type: multipart/mixed; boundary="==MYBOUNDARY=="

    --==MYBOUNDARY==
    Content-Type: text/x-shellscript; charset="us-ascii"

    #!/bin/bash
    systemctl stop amazon-ssm-agent
    systemctl disable amazon-ssm-agent
    --==MYBOUNDARY==--
```

---

## 6. 감사 로그(Audit Log) 및 CloudTrail 탐지 및 알림 설정

차단 정책을 우회하려 하거나, 비상용 관리자(`cluster-admin`) 계정을 통해 `exec` / `debug` / SSM 세션을 실행할 때 이를 즉시 탐지하고 경보를 발생시키는 구성입니다.

### ① EKS Control Plane 감사 로그(Audit Log) 활성화 (Terraform)
```hcl
resource "aws_eks_cluster" "main" {
  name     = var.cluster_name
  role_arn = aws_iam_role.eks_cluster_role.arn

  # API 서버의 모든 exec, debug, portforward 요청을 기록하기 위해 audit 로그 활성화
  enabled_cluster_log_types = [
    "api",
    "audit",
    "authenticator"
  ]

  vpc_config {
    subnet_ids = var.private_subnet_ids
  }
}
```

### ② CloudWatch Logs Insights 탐지 쿼리 (`exec` / `debug` / `portforward` 시도 추적)
CloudWatch Log Group(`/aws/eks/<클러스터명>/cluster`)에서 차단되거나(`403 Forbidden`) 성공한(`200`/`101`) 내부 진입 시도를 조회합니다.

```sql
fields @timestamp, user.username, sourceIPs.0, objectRef.namespace, objectRef.name, objectRef.subresource, responseStatus.code
| filter @logStream like /^kube-apiserver-audit/
| filter objectRef.subresource in ["exec", "ephemeralcontainers", "attach", "portforward"]
| sort @timestamp desc
| limit 50
```

> `kubectl debug node/...`는 하위 리소스가 아니라 일반 파드 생성 요청으로 기록되므로 위 쿼리로는 잡히지 않습니다. PSA 위반으로 거부된(`403`) 파드 생성 이벤트나 `hostPID`/`hostPath`를 사용하는 파드 생성을 별도로 모니터링하세요.

### ③ AWS CloudTrail + EventBridge를 통한 SSM 우회 접속 탐지 규칙
AL2023 워커 노드에 대해 누군가 `ssm:StartSession`을 호출할 경우 즉시 알림(SNS/Slack 등)을 트리거하는 EventBridge 이벤트 패턴입니다.

```json
{
  "source": ["aws.ssm"],
  "detail-type": ["AWS API Call via CloudTrail"],
  "detail": {
    "eventSource": ["ssm.amazonaws.com"],
    "eventName": ["StartSession"]
  }
}
```

---

## 7. 최종 보안 적용 체크리스트

| 계층 (Layer) | 적용 대상 | 핵심 보안 조치 | 완료 여부 |
| :--- | :--- | :--- | :---: |
| **API 권한 (RBAC)** | 사용자 / 서비스 계정 | `pods/exec`, `pods/attach`, `pods/portforward`, `pods/ephemeralcontainers`, `nodes/proxy` 권한 제거 | [ ] |
| **클러스터 정책** | 네임스페이스 / 클러스터 | PSA `restricted` 적용 및 Kyverno / OPA 임시 컨테이너 차단 | [ ] |
| **애플리케이션 이미지** | 컨테이너 이미지 | Distroless / Scratch 이미지 사용으로 `sh` 및 셸 유틸리티 제거 | [ ] |
| **호스트 OS (Bottlerocket)** | 워커 노드 (EC2/Karpenter) | User Data로 `admin` / `control` 컨테이너 비활성화 | [ ] |
| **호스트 OS (AL2023)** | 워커 노드 (EC2/Karpenter) | SSH 키 미지정, SSM 차단/중지, SELinux `Enforcing` 전환, IMDSv2 강제 | [ ] |
| **탐지 및 감사 로그** | EKS Audit / CloudTrail | `audit` 로그 활성화 및 `exec`/`debug`/`StartSession` 경보 연동 | [ ] |

> **운영 권장 사항:** 컨테이너 내부 접속을 차단한 환경에서는 장애 분석과 디버깅을 위해 `kubectl logs` 권한만 허용하거나 중앙 집중식 로깅/모니터링 시스템(CloudWatch, Datadog, ELK 등)을 활용하는 것을 권장합니다.
