# container-security


## 0. 컨테이너 내부 접근(exec, debug) 차단

![](images/k8s-exec-debug.jpg)

* [Kubernetes 컨테이너 및 노드 내부 접근(exec, debug) 차단 통합 보안 가이드](topics/k8s-exec-debug-complete-security-guide-v3.md)

## 0-1. EKS 컴퓨팅 옵션별 보안 이점 (ISMS-P 매핑)

| 옵션 | 핵심 보안 이점 | 주요 ISMS-P 항목 | 문서 |
| :--- | :--- | :--- | :--- |
| EKS Auto Mode | 불변 노드(읽기 전용 루트 FS, SELinux), SSH/SSM 차단, 21일 자동 교체·자동 패치 | 2.6.2, 2.10.2, 2.10.8, 2.10.9 | [가이드](topics/eks-auto-mode-security.md) |
| EKS on Fargate | Pod마다 전용 VM·커널, 특권/HostNetwork 불가, IMDS 없음, Pod별 보안그룹 | 2.6.1, 2.6.2(독립 서버), 2.6.4, 2.10.8 | [가이드](topics/eks-fargate-security.md) |
| EKS Hybrid Nodes | 데이터는 온프레미스, 컨트롤 플레인은 AWS 관리, 임시 IAM 자격증명, 기존 보안 솔루션 재사용 | 2.5.x, 2.6.7, 2.9.4, 2.10.9, 3.3.4 | [가이드](topics/eks-hybrid-nodes-security.md) |

* [컨테이너 환경의 백신: 노드 에이전트는 어떻게 컨테이너를 보는가 (2.10.9 악성코드 통제)](topics/container-antivirus-node-agent.md)
* [컨테이너 취약성 유형과 통제 방법 (NIST SP 800-190 · OWASP K8s Top 10 · ISMS-P 매핑)](topics/container-vulnerability-types-and-controls.md)

## 1. 네트워크 격리 및 인바운드/아웃바운드 통제 (2.6.1 네트워크 접근)

* 핵심 질문: "파드 간 통신이 무분별하게 열려 있거나, 침해된 파드가 외부 C&C 서버로 개인정보를 유출할 수 있지 않나요?"
* 다룰 내용:
  * Kubernetes NetworkPolicy (Cilium / Calico / VPC CNI): 기본 차단(Default Deny) 정책 및 네임스페이스/파드 간 최소 권한 통신 허용
  * EKS 엔드포인트 접근 통제: 클러스터 API 서버를 Public이 아닌 Private 전용으로 잠그고 Bastion/VPN을 통해서만 접근하도록 구성
  * Egress(아웃바운드) 통제: AWS Network Firewall(NAT Gateway 앞단) / Route 53 Resolver DNS Firewall을 통한 외부 도메인 화이트리스트 제어



## 2. 시크릿(Secret) 및 개인정보 암호화 관리 (2.7.1 암호정책 적용, 2.7.2 암호키 관리)

* 핵심 질문: "DB 비밀번호나 API 키가 쿠버네티스 기본 Secret(Base64 인코딩)이나 Git 저장소에 평문으로 노출되어 있지 않나요?"
* 다룰 내용:
  * KMS Envelope Encryption: EKS etcd에 저장되는 Secret 리소스 자체를 AWS KMS 키로 암호화
  * External Secrets Operator (ESO): AWS Secrets Manager / Parameter Store와 연동하여 클러스터 외부에서 안전하게 시크릿을 주입하고 주기적 교체(Rotation) 자동화
  * 통신 구간 암호화(TLS/mTLS): ALB/NLB ACM 인증서 적용 및 서비스 메시(Istio / Cilium)를 통한 파드 간 내부 트래픽 암호화



## 3. 파드 권한 및 클라우드 IAM 최소 권한 통제 (2.5.3 사용자 인증, 2.5.5 특수 계정 및 권한 관리)

* 핵심 질문: "특정 파드가 해킹당했을 때, 워커 노드의 과도한 IAM 권한을 훔쳐 S3나 RDS의 개인정보에 접근할 수 있지 않나요?"
* 다룰 내용:
  * EKS Pod Identity / IRSA: 노드 IAM Role이 아닌 파드(ServiceAccount) 단위로 최소 권한 IAM Role을 매핑하여 권한 비대화 차단
  * 파드 보안 컨텍스트(SecurityContext): `runAsNonRoot: true`, `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false` 강제 적용


## 4. 컨테이너 이미지 무결성 및 취약점 점검 (2.10.8 패치관리, 2.11.2 취약점 점검 및 조치)

* 핵심 질문: "악성코드가 심어진 비인가 이미지가 배포되거나, 심각한 CVE 취약점이 있는 베이스 이미지가 운영에 방치되고 있지 않나요?"
* 다룰 내용:
  * CI/CD 및 ECR 취약점 스캔: Trivy, Amazon Inspector를 활용한 빌드/푸시 단계 취약점 탐지 및 Critical/High 등급 배포 차단
  * 이미지 서명 및 검증: Cosign(Sigstore) + Kyverno를 연동하여 서명된 공식 이미지 외에는 클러스터에 절대 배포되지 않도록(Admission 차단) 구성



## 5. 런타임 이상행위 탐지 및 침해사고 대응 (2.11.3 이상행위 분석 및 모니터링, 2.11.5 사고 대응 및 복구)

* 핵심 질문: "파드 내부 접근을 막았더라도, 애플리케이션 취약점(RCE 등)을 통해 파드 안에서 갑자기 셸이 실행되거나 암호화폐 채굴, 비정상 파일 변조가 일어나면 어떻게 탐지하나요?"
* 다룰 내용:
  * AWS GuardDuty EKS Protection: EKS 감사 로그 및 런타임 모니터링(Runtime Monitoring)을 통한 실시간 위협 탐지
  * Falco / Tetragon (eBPF 기반): 컨테이너 내부에서 비정상 프로세스 실행, 민감 파일(/etc/shadow 등) 열람 시 즉시 알림 및 자동 대응 (Tetragon은 프로세스 강제 종료, Falco는 Falco Talon 등 대응 엔진 연동으로 파드 격리)


## 6. 서비스 연속성, 백업 및 재해복구(DR) (2.12.1 재해·재난 대비 안전조치, 2.9.3 백업 및 복구관리)

* 핵심 질문: "클러스터나 가용영역(AZ)에 장애가 났을 때 개인정보처리시스템의 가용성과 데이터 복구를 어떻게 보장하나요?"
* 다룰 내용:
  * Velero를 활용한 정기 백업: 쿠버네티스 리소스 및 영구 볼륨(EBS) 스냅샷의 S3 자동 백업 및 복구 테스트 증적
  * 다중 가용영역(Multi-AZ) 및 오토스케일링: Karpenter / HPA / PDB(PodDisruptionBudget)를 통한 무중단 운영 및 장애 격리
