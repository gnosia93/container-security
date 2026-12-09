# 컨테이너 환경 ISMS-P 대응 세미나 준비 자료 (60분)

## 0. 세미나 방향

- **청중**: 고객사 보안 담당자. ISMS-P는 발표자보다 잘 알고, 컨테이너는 잘 모릅니다.
- **발표자 역할**: 컨테이너가 어떻게 동작하는지 아는 사람입니다. ISMS-P 해석을 가르치는 자리가 아닙니다.
- **구성 원칙**: ISMS-P 항목 번호를 목차로 씁니다. 항목마다 세 가지를 말합니다.
  1. 컨테이너에서 무엇이 달라지는지
  2. 무엇으로 대신하는지
  3. 심사 때 무엇을 보여주는지(증적)

**오프닝 멘트 예시**
> 저는 컨테이너 쪽 사람이고, 인증기준 해석은 여러분이 더 잘 아십니다. 오늘은 여러분이 아시는 항목이 컨테이너에서 어떻게 구현되고, 심사 때 무엇을 보여줄 수 있는지에 집중하겠습니다.

**계속 반복할 핵심 메시지 3개**
1. ISMS-P가 컨테이너를 막는 것이 아닙니다. 서버를 전제로 한 증적 방식이 맞지 않는 것입니다.
2. 통제 목적은 같고 구현과 증적이 바뀝니다. 바뀐 부분은 지침과 위험평가에 남깁니다.
3. 앞으로 심사는 실제 시스템을 점검합니다. 문서가 아니라 설정이 실제로 막혀 있어야 합니다.

---

## 1. 60분 진행표

| 시간 | 파트 | 장표 | 핵심 메시지 |
|---|---|---|---|
| 0~5분 | 오프닝: 왜 지금인가 | 1~3 | 심사가 서류 확인에서 실제 점검으로 바뀐다 |
| 5~15분 | 보안 담당자를 위한 컨테이너 기초 | 4~6 | 서버와 무엇이 다른가 |
| 15~40분 | ISMS-P 항목별 대응 | 7~14 | 목적은 같고, 구현과 증적이 다르다 |
| 40~50분 | 데모 | 15~16 | 기본 설정은 열려 있다. 감사 로그에도 한계가 있다 |
| 50~55분 | 대응 순서와 점검 목록 | 17~18 | 무엇부터 할까 |
| 55~60분 | Q&A | 19 | 애매한 질문은 "확인 후 회신" 목록에 적기 |

---

## 2. 장표별 내용

### 파트 1. 오프닝 (5분)

**장표 1. 제목**
컨테이너 환경의 ISMS-P 대응: 항목별로 무엇이 달라지고, 무엇을 증적으로 남기나

**장표 2. 오늘 다루는 것과 다루지 않는 것**
- 다루는 것: 컨테이너의 특성, 영향받는 ISMS-P 항목, 대체 통제와 증적 예시
- 다루지 않는 것: 법령 해석, 심사 통과 보장. 결함 판단은 인증기관과 심사원이 하고, 법적 요건은 최신 고시와 법무 검토로 확인합니다.
- 핵심 메시지 3개를 보여줍니다.

**장표 3. 왜 지금인가** (숫자 위주로)
- 2026.4.10 개인정보보호위원회·과기정통부 「인증제 실효성 강화방안」
  - 서면 심사에서 현장 실증형 심사로 바뀝니다. 예비심사에서 모의침투와 소스코드 진단을 합니다.
  - 정밀 점검 자산이 10대에서 최대 500대로 늘어납니다.
  - 대형 사업자는 2027년부터 강화 인증 대상이 되고, 인터넷에 연결된 자산을 모두 범위에 넣어야 합니다.
  - 상시 점검으로 바뀌고, 중대 결함을 고치지 않으면 인증이 취소됩니다.
- 개인정보보호법 개정: 일정 기준 사업자의 ISMS-P 의무 인증이 2027.7.1부터 시행됩니다.
- 해외 조사
  - 컨테이너를 쓰는 조직의 82%가 쿠버네티스를 운영 환경에서 사용합니다(CNCF 2025).
  - 67%가 보안 우려 때문에 컨테이너 서비스 출시를 늦췄고, 26%는 최근 1년 안에 감사에서 떨어졌습니다(Red Hat 2024).
- 말할 것: "인증 기업에서 사고가 이어진 뒤 심사가 실제 시스템을 보는 쪽으로 바뀌고 있습니다. 컨테이너 환경도 설정이 실제로 막혀 있어야 합니다."

### 파트 2. 보안 담당자를 위한 컨테이너 기초 (10분)

**장표 4. 서버 세계와 컨테이너 세계 대응표**

| 익숙한 것 (서버) | 컨테이너 환경 | 보안상 의미 |
|---|---|---|
| 서버 | 노드 (컨테이너가 올라가는 서버) | 여러 서비스가 한 노드와 커널을 같이 씀 |
| 설치된 프로그램 | 이미지 (실행 파일 묶음, 실행 중 변경 안 함) | 패치는 새 이미지로 교체하는 것 |
| 실행 중인 프로세스 | 컨테이너 / Pod | 수명이 짧고 IP가 계속 바뀜 |
| 서버 관리 콘솔 | 쿠버네티스 API (kubectl) | 이 권한이 사실상 전체 서버의 관리자 권한 |
| 소프트웨어 저장소 | 레지스트리 | 외부 이미지가 들어오는 경로 |
| SSH 접속 | kubectl exec | 기존 서버접근제어를 거치지 않는 경로 |
| 배포 절차 | CI/CD, GitOps | 변경 승인 기록이 Git에 남음 |

**장표 5. 컨테이너의 5가지 특성과 심사 영향**

| 특성 | 내용 | 영향받는 심사 영역 |
|---|---|---|
| 짧은 수명 | 컨테이너의 60%가 1분 안에 사라짐(Sysdig 2025) | 자산 목록, 로그 보관, 사고 조사 |
| 고치지 않고 교체 | 실행 중에는 패치하지 않음 | 패치관리 |
| 노드 공유 | 컨테이너 하나가 뚫리면 같은 노드의 다른 서비스도 위험 | 독립 서버 요구, 격리 |
| 기본 통신 허용 | Pod끼리 기본 제한이 없음 | 네트워크 영역 분리 |
| 외부 이미지 의존 | 인터넷 레지스트리에서 이미지를 받음 | 인터넷 차단, 공급망 |

**장표 6. 책임 분담 (EKS 기준, 2.10.2 클라우드 보안)**
- AWS: 컨트롤 플레인(API 서버, etcd) 운영. AWS K-ISMS 인증 범위에 EKS, ECR, ECS가 들어 있습니다.
- 고객: 클러스터 설정(엔드포인트 공개 여부, 권한, 로깅), 노드, 이미지, 워크로드, 데이터
- Fargate나 Auto Mode를 쓰면 노드 관리의 일부가 AWS로 넘어갑니다.
- 말할 것: "2.10.2에서 요구하는 책임 분담 문서에 이 그림을 그대로 쓰시면 됩니다."

### 파트 3. ISMS-P 항목별 대응 (25분, 장표당 약 3분)

장표마다 같은 틀을 씁니다: 기존 심사 → 컨테이너에서 생기는 문제 → 대체 통제 → 보여줄 증적.

#### 장표 7. 자산 관리 (1.2.1 정보자산 식별, 2.1.3 정보자산 관리)
- **한 줄 멘트**: 자산 단위를 Pod가 아니라 오래 유지되는 것으로 바꿉니다.
- **기존 심사**: 호스트명, IP, OS, 담당자, 중요도가 적힌 서버 목록
- **문제**: Pod는 수시로 생기고 사라지고 IP도 바뀝니다. 목록은 만드는 순간 틀립니다.
- **대체 통제**
  - 자산 단위를 클러스터, 노드그룹, 네임스페이스, 워크로드(Deployment 등), 이미지(리포지토리와 digest)로 정합니다.
  - 개인정보를 처리하는 워크로드에 라벨을 붙여 중요도를 매깁니다.
  - IaC/GitOps 저장소를 원장으로 쓰고, 실제 상태를 주기적으로 자동 추출해 대조합니다.
- **증적**: 컨테이너 자산 분류 기준을 넣은 지침, 날짜가 찍힌 자동 추출 목록, 개인정보 처리 워크로드 목록, 레지스트리 목록
- **AWS 예**: AWS Config, Resource Explorer, 태그 정책

#### 장표 8. 계정과 특수권한 (2.5.1 사용자 계정 관리, 2.5.3 사용자 인증, 2.5.5 특수 계정 및 권한 관리, 2.5.6 접근권한 검토)
- **한 줄 멘트**: 쿠버네티스 관리자 권한은 특수권한입니다. 그리고 머신 계정이 사람 계정보다 훨씬 많습니다.
- **기존 심사**: 1인 1계정, 특수권한 최소화와 승인, 정기 권한 검토, 외부 접속 시 MFA
- **문제**
  - kubeconfig와 cluster-admin을 여럿이 같이 씁니다.
  - 서비스어카운트 같은 머신 계정이 사람 계정의 평균 4만 배입니다(Sysdig 2025).
  - 모든 Pod가 노드의 IAM 역할을 같이 씁니다.
- **대체 통제**
  - IdP SSO와 MFA로 사람을 식별하고 공용 계정은 금지합니다.
  - cluster-admin은 특수권한으로 지정해 최소 인원에게만, 승인을 받아 기간을 정해 부여합니다.
  - 권한은 네임스페이스 단위로 줍니다.
  - 워크로드마다 서비스어카운트를 나누고 AWS 권한은 Pod 단위로 줍니다.
  - 분기마다 권한을 검토합니다.
- **증적**: 권한 보유자 목록(EKS access entry와 RBAC 바인딩 추출), 특수권한 승인 기록, 분기 검토 결과, MFA 설정 화면
- **AWS 예**: IAM Identity Center와 EKS access entries, EKS Pod Identity, IAM Access Analyzer

#### 장표 9. 시스템 접근 (2.6.2 정보시스템 접근)
- **한 줄 멘트**: kubectl exec는 기존 서버접근제어를 거치지 않는 문입니다.
- **기존 심사**: 모든 서버 접속은 접근제어 솔루션을 거칩니다. 명령을 기록하고, 세션 타임아웃을 두고, 우회 경로가 없어야 합니다. 주요 서비스는 독립 서버로 운영합니다.
- **문제**
  - kubectl exec, port-forward, debug는 SSH 기반 접근제어를 거치지 않습니다. 안내서 결함사례의 "접근제어 우회 경로 존재"와 같은 유형입니다.
  - 쿠버네티스 감사 로그에는 exec를 열었다는 사실만 남고, 셸 안에서 친 명령은 남지 않습니다.
  - exec 세션의 유휴 타임아웃 기본값은 4시간입니다.
  - `kubectl debug node`로 노드 파일시스템에 접근하는 Pod를 만들 수 있습니다.
  - 여러 서비스가 한 노드를 같이 씁니다.
- **대체 통제**
  - API 엔드포인트를 비공개로 하고 접속 경로를 하나로 만듭니다. 쿠버네티스 API를 지원하는 접근제어 제품으로 세션을 기록합니다.
  - 운영 환경의 exec 권한은 소수에게 승인할 때만 줍니다.
  - Pod Security로 노드에 접근하는 Pod를 차단합니다.
  - 노드에 직접 접속하지 못하게 합니다.
  - 개인정보를 처리하는 워크로드는 전용 노드그룹이나 Fargate에서 돌립니다.
- **증적**: 엔드포인트 설정 화면, 접속 경로 구성도, exec 권한 보유자 목록, 세션 기록 샘플, 감사 로그 샘플
- **AWS 예**: EKS private endpoint, 컨트롤 플레인 audit 로그, SSM Session Manager 세션 로깅, EKS Auto Mode(노드 SSH/SSM 차단), Fargate(Pod마다 격리)

#### 장표 10. 네트워크·DB·인터넷 (2.6.1 네트워크 접근, 2.6.4 데이터베이스 접근, 2.6.7 인터넷 접속 통제)
- **한 줄 멘트**: 쿠버네티스는 기본이 "모두 허용"이고, 이미지는 기본이 "인터넷에서 받기"입니다.
- **기존 심사**: DMZ·내부·DB 영역을 나누고 영역 사이를 통제합니다. DB 접근은 IP로 통제하고, 주요 서버는 인터넷을 차단합니다. 법적 대상자의 PC는 인터넷망을 차단합니다.
- **문제**
  - Pod 간 통신이 기본으로 허용되어 영역 분리 증적이 없습니다.
  - DB 접근제어 솔루션의 IP 기반 정책은 Pod IP가 바뀌면 깨집니다.
  - 노드가 인터넷 레지스트리에서 이미지를 받습니다. 결함사례의 "내부망 서버의 불필요한 인터넷 직접 접속"에 해당합니다.
  - 권한 설정이 가능한 엔지니어가 인터넷이 되는 PC에서 kubectl을 씁니다. 일평균 이용자 100만 명 이상 처리자는 이런 PC가 인터넷망 차단 대상입니다.
- **대체 통제**
  - 네임스페이스마다 기본 차단(default-deny) 정책을 걸고 필요한 통신만 허용합니다.
  - 영역별로 노드그룹과 서브넷을 나누고, 민감도가 높으면 클러스터를 나눕니다.
  - DB 접근은 Pod 단위 보안그룹으로 제한합니다.
  - 노드 서브넷에서 인터넷 경로를 없애고, AWS 서비스는 VPC 엔드포인트로 접근합니다.
  - 외부 이미지는 반입용 레지스트리에서 받아 스캔하고 승인한 뒤 운영 레지스트리로 복사합니다. 허용하지 않은 레지스트리의 이미지는 배포를 막습니다.
  - 운영 권한자는 망분리 단말이나 VDI에서만 접속합니다.
- **증적**: Pod 대역과 영역을 표시한 구성도, 네트워크 정책 목록과 차단 로그, 노드 서브넷 라우팅 테이블, VPC 엔드포인트 목록, 이미지 반입 승인 기록
- **AWS 예**: VPC CNI 네트워크 정책, Security Groups for Pods, VPC 엔드포인트, ECR pull through cache(반입 계정에 구성), Network Firewall, Route 53 Resolver DNS Firewall, WorkSpaces

#### 장표 11. 로그와 접속기록 (2.9.4 로그 및 접속기록 관리, 2.9.5 로그 및 접속기록 점검)
- **한 줄 멘트**: 로그는 두 종류입니다. 관리자가 클러스터에 한 일, 그리고 직원이 개인정보에 한 일입니다.
- **기존 심사**
  - 로그 위·변조를 막아야 합니다.
  - 접속기록은 1년 이상 보관합니다. 5만 명 이상 또는 고유식별정보·민감정보를 처리하는 시스템은 2년 이상입니다.
  - 필수 항목은 계정, 접속일시, 접속지, 처리한 정보주체 정보, 수행업무입니다.
  - 월 1회 이상 점검합니다.
- **문제**
  - 컨테이너 로그는 노드에 잠깐 있다가 Pod나 노드와 함께 사라집니다.
  - EKS 컨트롤 플레인 로그는 기본으로 꺼져 있습니다.
  - 누가 어떤 고객 정보를 조회·수정·다운로드했는지는 인프라 로그에 없습니다. 이 기록은 애플리케이션이 남겨야 합니다.
- **대체 통제**
  - 노드 에이전트로 로그를 바로 중앙에 모읍니다.
  - 보존기간을 설정하고 변경할 수 없게 저장합니다.
  - 컨트롤 플레인 audit, authenticator 로그를 켭니다.
  - 접속기록 필수 항목은 애플리케이션 설계 요건으로 명시합니다.
  - 월 점검은 쿼리와 알림으로 자동화하고 결과 보고서를 남깁니다.
- **증적**: 로그 관리 지침(종류, 보존기간, 점검 주기, 담당자), 수집 구성도, 보존기간과 Object Lock 설정 화면, 월간 점검 보고서, 접속기록 샘플
- **AWS 예**: EKS control plane logging, CloudWatch Observability 애드온(Fluent Bit), CloudWatch Logs 보존 설정, S3 Object Lock, CloudTrail

#### 장표 12. 패치·취약점·악성코드 (2.10.8 패치관리, 2.11.2 취약점 점검 및 조치, 2.10.9 악성코드 통제)
- **한 줄 멘트**: 컨테이너는 고쳐 쓰지 않고 새로 만들어 바꿉니다. 백신도 같은 원리로 위치가 바뀝니다.
- **기존 심사**: 서버 OS 패치 현황, 서버 점검표를 쓰는 정기 취약점 진단, 서버마다 백신 설치와 최신화
- **문제**
  - 실행 중인 컨테이너는 패치하지 않고, 이미지를 다시 만들어 교체합니다.
  - 이미지 안 오픈소스 패키지 패치 누락은 안내서 결함사례에 나오는 유형입니다.
  - 서버 점검표 항목이 컨테이너와 맞지 않습니다.
  - 1분짜리 컨테이너마다 백신을 깔 수 없습니다. 그런데 2.10.9 증적 예시는 "백신 설치 현황"입니다.
- **대체 통제**
  - 지침에서 패치를 "베이스 이미지 재빌드 주기와 재배포"로 정의합니다.
  - 레지스트리를 계속 스캔하고, 심각한 취약점이 있는 이미지는 배포를 막습니다.
  - 노드를 정기적으로 교체하고 쿠버네티스 버전을 관리합니다(EKS 표준 지원 14개월).
  - 진단 기준은 노드 OS 점검, CIS Kubernetes/EKS Benchmark, 이미지 스캔으로 정합니다.
  - 악성코드는 노드에 백신이나 EDR을 두고, 컨테이너는 런타임 위협 탐지, 이미지 스캔, 읽기 전용 파일시스템으로 막습니다. 이 내용을 지침과 위험평가에 대체 통제로 적습니다.
- **증적**: 이미지 스캔 리포트, 배포 차단 정책과 차단 기록, 재빌드 이력, 노드 이미지 버전과 교체 이력, 버전 업그레이드 계획, 노드 백신/EDR 현황, 런타임 탐지 설정 화면과 대응 기록
- **AWS 예**: Inspector(ECR 향상된 스캔), 관리형 노드그룹 AMI 업데이트, EKS Auto Mode(노드 최대 수명 21일), Bottlerocket, GuardDuty Runtime Monitoring(EKS on Fargate는 미지원), GuardDuty Malware Protection for EC2

#### 장표 13. 개발·운영 분리, 변경관리, 키 관리 (2.8.3 시험과 운영 환경 분리, 2.8.6 운영환경 이관, 2.9.1 변경관리, 2.7.1 암호정책 적용, 2.7.2 암호키 관리)
- **한 줄 멘트**: 하루 수십 번 배포하는 환경에서는 Git 승인 이력이 변경 승인서가 됩니다.
- **기존 심사**: 개발과 운영 분리, 승인된 운영 이관, 변경 기록, 암호키 관리 절차
- **문제**
  - dev와 prod를 한 클러스터의 네임스페이스로만 나눕니다.
  - 개발자가 운영에 직접 배포하고, 배포가 잦아 수기 승인이 불가능합니다.
  - Secret 매니페스트는 base64 인코딩일 뿐이라 Git이나 Helm values에 두면 평문과 같습니다. 2026.11 개정 해설서도 키를 소스코드나 설정파일에 평문으로 두지 말라고 권고합니다.
- **대체 통제**
  - 환경마다 클러스터와 계정을 나눕니다.
  - GitOps를 써서 PR 승인을 변경 승인으로 삼고, 운영 클러스터에서는 사람의 쓰기 권한을 없앱니다.
  - 서명된 이미지만 배포되게 합니다.
  - 분리가 어려우면 2.8.3 점검항목이 인정하는 보완통제(상호 검토, 모니터링, 변경 승인, 책임 추적)를 기록으로 남깁니다.
  - 키는 외부 시크릿 저장소와 KMS에 두고, CI에서 시크릿을 스캔합니다.
- **증적**: 환경·계정 구성도, PR 승인과 배포 이력, 서명 검증 정책, 시크릿 저장소 연동 구성, 키 정책과 교체 주기
- **AWS 예**: AWS Organizations, ECR managed signing과 배포 시 서명 검증, ECR 태그 변경 금지, Secrets Manager와 Secrets Store CSI Driver, EKS 봉투 암호화(1.28 이상 기본 적용, 고객 관리 키 선택 가능)

#### 장표 14. 그 밖에 챙길 항목
- **2.11.3 이상행위 분석 및 모니터링, 2.11.5 사고 대응 및 복구**: 대응 절차에 컨테이너용 순서를 넣습니다. Pod 격리, 노드 cordon, 볼륨 스냅샷, 로그 보존 순입니다. 컨테이너는 금방 사라지므로 탐지와 보존이 먼저입니다.
- **2.9.3 백업 및 복구관리**: 클러스터 상태와 영구 볼륨을 백업합니다. 설정은 Git으로 다시 만들 수 있습니다.
- **3.3.4 개인정보 국외이전**: 해외 SaaS 로그·보안 도구에 개인정보가 담긴 로그가 저장되면 국외 이전 문제가 생깁니다. 마스킹하거나 국내 리전에 저장합니다.
- **AWS 예**: GuardDuty Extended Threat Detection for EKS, AWS Backup for EKS

### 파트 4. 데모 (10분)

장표 15는 데모 A, 장표 16은 데모 B입니다. 진행 방법은 3장을 보세요.

### 파트 5. 대응 순서와 점검 목록 (5분)

**장표 17. 무엇부터 할까**
1. **문서**: 지침에 컨테이너 보안 항목을 넣고, 위험평가(1.2.3)와 보호대책 선정(1.2.4)에 대체 통제와 남는 위험을 적습니다.
2. **구조**: 환경과 계정을 나누고, API 엔드포인트를 비공개로 하고, 사설 레지스트리를 쓰면서 노드의 인터넷을 막고, SSO를 붙입니다.
3. **증적 자동화**: 상시 점검에 대비해 권한 목록, 스캔 결과, 정책 위반, 로그 설정을 주기적으로 뽑습니다. 출발점으로 Prowler의 KISA ISMS-P 2023 AWS 점검(EKS 항목 포함)과 AWS Config의 K-ISMS 적합성 팩을 쓸 수 있습니다.
4. **사전 협의**: 자산 단위, 백신 대체 근거, kubectl 접근 경로를 심사 전에 심사기관과 공유합니다.

**장표 18. 모의해킹에서 먼저 드러나는 설정**

| 설정 | 왜 위험한가 | 확인 방법 |
|---|---|---|
| API 엔드포인트가 인터넷에 열려 있음 (EKS 기본값은 공개, 0.0.0.0/0) | 자격증명이 유출되면 어디서나 접근 가능 | 엔드포인트 설정과 허용 CIDR |
| cluster-admin이 붙은 서비스어카운트 | Pod 하나가 뚫리면 클러스터 전체가 넘어감 | RBAC 바인딩 점검 |
| privileged 또는 hostPath Pod | 노드 장악 | Pod Security 적용 여부 |
| Pod에서 노드 IAM 자격증명에 접근 가능 | AWS 권한 탈취 | IMDSv2와 hop limit 1, Pod Identity 사용 여부 |
| 노드와 Pod의 인터넷 통신 | 악성코드 다운로드, 정보 유출 | 라우팅 테이블, egress 정책 |
| 평문 시크릿 | 키 유출 | Git, 이미지, 환경변수 스캔 |

### 파트 6. Q&A (5분)

5장의 예상 질문을 참고합니다. 답이 애매한 질문은 "확인 후 회신" 목록에 적고 넘어갑니다.

---

## 3. 데모 시나리오

데모는 현장 네트워크 문제에 대비해 녹화본을 꼭 준비하세요. 아래 내용은 관리형 노드그룹(Amazon Linux)을 쓰는 데모 전용 클러스터 기준입니다.

### 데모 A. 기본은 모두 열려 있다 (약 4분, 2.6.1)

준비: VPC CNI 애드온에서 네트워크 정책 기능을 켭니다(`enableNetworkPolicy`).

```bash
kubectl create ns app-a
kubectl create ns app-b
kubectl -n app-b run web --image=public.ecr.aws/docker/library/nginx --port=80 --expose

# 1) 정책 없음: 다른 네임스페이스에서 접속 성공
kubectl -n app-a run client --rm -it --restart=Never \
  --image=public.ecr.aws/docker/library/busybox -- wget -qO- -T 3 web.app-b

# 2) app-b에 기본 차단 정책 적용
kubectl apply -f - <<'EOF'
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: app-b
spec:
  podSelector: {}
  policyTypes: ["Ingress"]
EOF

# 3) 다시 시도: 시간 초과로 실패
kubectl -n app-a run client --rm -it --restart=Never \
  --image=public.ecr.aws/docker/library/busybox -- wget -qO- -T 3 web.app-b
```

말할 것: "쿠버네티스는 기본이 전부 허용입니다. 2.6.1의 영역 분리 증적은 이런 정책 목록과 차단 로그가 됩니다."

### 데모 B. 누가 들어갔는지는 남지만, 안에서 한 일은 남지 않는다 (약 5분, 2.6.2 / 2.9.4)

준비: 컨트롤 플레인 감사 로그를 켭니다. 로그가 반영되기까지 몇 분 걸리므로 미리 한 번 실행해 결과 화면을 준비해 둡니다.

```bash
aws eks update-cluster-config --name <클러스터명> \
  --logging '{"clusterLogging":[{"types":["audit","authenticator"],"enabled":true}]}'

# 시연: 컨테이너에 들어가 명령 실행
kubectl -n app-b exec -it web -- sh
# (컨테이너 안에서) cat /etc/passwd 입력 후 exit
```

CloudWatch Logs Insights에서 로그 그룹 `/aws/eks/<클러스터명>/cluster`를 조회합니다.

```
fields @timestamp, user.username, objectRef.namespace, objectRef.name, requestURI
| filter objectRef.subresource = "exec"
| sort @timestamp desc
| limit 20
```

- 보여줄 결과: 누가, 언제, 어느 Pod에 `sh`로 들어갔는지는 남습니다. 안에서 실행한 `cat /etc/passwd`는 어디에도 없습니다.
- 말할 것: "2.6.2의 접속 경로 통제와 행위 기록을 채우려면 exec 권한 자체를 줄이거나, 세션을 기록하는 접속 경로를 따로 둬야 합니다."

### 데모 C (시간 여유가 있을 때). 컨테이너 하나로 노드까지 (약 3분, 2.6.2 독립 서버 요구)

`hostpath-demo.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hostpath-demo
spec:
  containers:
  - name: c
    image: public.ecr.aws/docker/library/busybox
    command: ["sleep", "3600"]
    securityContext:
      privileged: true
    volumeMounts:
    - name: host
      mountPath: /host
  volumes:
  - name: host
    hostPath:
      path: /
```

```bash
kubectl create ns demo
kubectl -n demo apply -f hostpath-demo.yaml
kubectl -n demo exec -it hostpath-demo -- ls /host/etc   # 노드의 파일이 보임

# Pod Security(restricted)를 적용하고 다시 만들면 거부됨
kubectl -n demo delete pod hostpath-demo
kubectl label ns demo pod-security.kubernetes.io/enforce=restricted
kubectl -n demo apply -f hostpath-demo.yaml
```

말할 것: "노드를 같이 쓰는 것이 왜 위험한지, 그리고 정책 하나로 막을 수 있다는 것을 보여드렸습니다. '주요 서비스는 독립 서버로' 요구에 대한 답이 이런 격리 정책과 전용 노드입니다."

---

## 4. 발표자용 보안 용어 정리

| 용어 | 뜻 | 컨테이너에서 대응되는 것 |
|---|---|---|
| 인증 범위 | 인증을 받는 서비스, 시스템, 조직의 범위 | 어떤 클러스터와 AWS 계정이 범위인지 먼저 정해야 함 |
| 정보자산 | 보호 대상 목록 | 클러스터, 노드그룹, 네임스페이스, 워크로드, 이미지 |
| 증적 | 통제가 실제로 동작한다는 것을 보여주는 자료(화면, 보고서, 로그) | 설정 화면, 자동 추출 리포트, 로그 샘플 |
| 결함 | 심사에서 지적된 미흡 사항 | 결함을 받으면 보완조치를 하고 확인받음 |
| 보완조치 | 결함을 고치는 것 | |
| 보완통제(대체통제) | 원래 방법 대신 같은 목적을 이루는 다른 통제 | 백신 대신 런타임 탐지, 서버 목록 대신 워크로드 목록 |
| 위험평가, 위험수용 | 위험을 평가하고, 남는 위험을 경영진이 승인하는 것 | 대체 통제의 근거를 여기에 적음 |
| 개인정보처리시스템 | 개인정보를 처리하는 시스템 | 해당 워크로드와 DB |
| 개인정보취급자 | 개인정보를 다루는 직원 | 운영자, 개발자도 해당될 수 있음 |
| 접속기록 | 개인정보취급자가 개인정보처리시스템에 접속한 기록(필수 5개 항목) | 애플리케이션이 남겨야 함. 감사 로그만으로는 부족 |
| 서버접근제어 | 서버 접속을 중계하고 기록하는 솔루션(PAM) | kubectl 경로도 포함해야 함 |
| DB접근제어 | DB 접속과 쿼리를 중계하고 기록하는 솔루션 | Pod IP가 바뀌는 문제 |
| 망분리, 인터넷망 차단 | 업무망을 인터넷과 분리하는 것 | 노드의 인터넷 통신, 운영자 PC |
| 취약점 진단 | 서버, 웹, DB 등의 정기 점검 | CIS Benchmark, 이미지 스캔 |
| 모의해킹(모의침투) | 실제로 공격을 시도해 보는 점검 | 2026 개편으로 심사에 도입 |
| 사후심사, 갱신심사 | 인증 후 매년 사후심사, 3년마다 갱신 | 증적은 한 번이 아니라 매년 필요 |
| 인증기관 | KISA, 금융보안원 | 금융회사는 금융보안원 심사일 수 있음 |

**외워 둘 숫자**: 60%(1분 안에 사라지는 컨테이너), 67%(보안 우려로 출시를 늦춘 조직), 10대에서 500대(정밀 점검 자산), 2027.7.1(ISMS-P 의무 인증), 1년·2년(접속기록 보관), 4시간(exec 유휴 타임아웃 기본값)

---

## 5. 예상 질문과 답변

**Q1. 컨테이너도 자산 목록에 하나하나 올려야 하나요?**
Pod 단위로는 불가능하고 의미도 없습니다. 오래 유지되는 단위(클러스터, 노드그룹, 네임스페이스, 워크로드, 이미지)를 자산으로 정하고 분류 기준을 지침에 적습니다. 실행 중인 Pod 목록은 필요할 때 API로 바로 뽑을 수 있다는 점을 보여줍니다.

**Q2. 컨테이너마다 백신을 깔아야 하나요?**
노드에 백신이나 EDR을 두고, 컨테이너는 런타임 위협 탐지와 이미지 스캔으로 대신합니다. 2.10.9의 목적(예방, 탐지, 대응)에 맞춰 지침과 위험평가에 대체 통제로 적습니다. 인정 여부는 심사원이 판단하므로 사전 협의를 권합니다.

**Q3. 지금 쓰는 서버접근제어 솔루션으로 쿠버네티스도 통제되나요?**
SSH와 RDP만 중계하는 제품이라면 kubectl 경로는 통제되지 않습니다. 제품이 쿠버네티스 API 프록시를 지원하는지 먼저 확인합니다. 지원하지 않으면 쿠버네티스를 지원하는 접근제어 제품(예: QueryPie KAC, Teleport)을 추가하거나, exec 권한을 막고 긴급할 때만 승인 후 여는 절차로 운영합니다. 감사 로그에는 셸 안 명령이 남지 않는다는 점을 같이 설명합니다. 특정 제품 언급은 예시라고 밝힙니다.

**Q4. 쿠버네티스 감사 로그가 법에서 말하는 접속기록인가요?**
감사 로그만으로는 부족합니다. 감사 로그는 관리자가 클러스터에 한 행위입니다. 법정 접속기록은 개인정보취급자가 어떤 정보주체의 정보를 어떻게 처리했는지를 담아야 하므로 애플리케이션이 남겨야 합니다. 두 로그 모두 중앙에 보관합니다.

**Q5. 망분리 환경에서 이미지는 어떻게 들여오나요?**
반입용 레지스트리(또는 별도 계정)에서 외부 이미지를 받아 스캔하고 승인한 뒤 운영 레지스트리로 복사합니다. 운영 노드는 인터넷 경로 없이 VPC 엔드포인트로만 사설 레지스트리에 접근합니다. 허용하지 않은 레지스트리의 이미지는 배포를 막습니다. 반입 승인 기록이 증적입니다.

**Q6. 개발과 운영을 한 클러스터에서 네임스페이스로 나누면 안 되나요?**
원칙은 클러스터와 계정을 나누는 것입니다. 불가피하면 2.8.3 점검항목이 상호 검토, 모니터링, 변경 승인, 책임 추적 같은 보완통제를 인정합니다. 그 기록이 있어야 하고, 노드그룹 분리, 네트워크 정책, 권한 분리도 함께 적용합니다.

**Q7. 취약점 진단은 기존 서버 점검표로 하면 되나요?**
노드 OS에는 기존 방식이 일부 맞지만, Bottlerocket 같은 컨테이너 전용 OS는 항목이 다릅니다. 쿠버네티스와 컨테이너는 CIS Kubernetes/EKS Benchmark와 이미지 스캔을 기준으로 삼고, 어떤 기준으로 점검했는지 문서로 남깁니다.

**Q8. cluster-admin은 특수계정인가요?**
2.5.5 특수 계정 및 권한으로 관리하는 것이 맞습니다. 보유자를 최소화하고, 승인 후 부여하고, 사용을 기록하고, 정기적으로 검토합니다. 서비스어카운트에 cluster-admin이 붙어 있는지도 점검합니다.

**Q9. EKS 컨트롤 플레인도 우리 책임인가요?**
컨트롤 플레인 운영은 AWS 책임이고, AWS K-ISMS 인증 범위에 EKS가 들어 있습니다. 고객은 클러스터 설정(엔드포인트, 권한, 로깅), 노드, 워크로드, 데이터를 책임집니다. 이 분담을 2.10.2 문서에 반영합니다.

**Q10. Fargate나 Auto Mode를 쓰면 심사가 쉬워지나요?**
노드 관리 책임이 AWS로 넘어가 노드 패치와 직접 접속 관련 부담이 줄어듭니다. Fargate는 Pod마다 격리되고, Auto Mode는 노드 최대 수명이 21일이며 SSH/SSM 접속을 막습니다. 대신 도구 제약을 확인해야 합니다. 예를 들어 GuardDuty 런타임 모니터링은 EKS on Fargate를 지원하지 않고, Fargate에는 노드 백신을 설치할 수 없으니 대체 통제 논리가 필요합니다.

**Q11. 모의해킹이 들어오면 무엇이 먼저 문제가 되나요?**
장표 18의 6가지입니다. 공개된 API 엔드포인트, 과도한 권한의 서비스어카운트, privileged·hostPath Pod, Pod에서 노드 IAM 자격증명 접근, 노드와 Pod의 인터넷 통신, 평문 시크릿입니다.

**Q12. 이렇게 하면 심사 통과가 보장되나요?**
보장할 수 없습니다. 결함 판단은 심사원과 인증기관의 권한입니다. 그래서 통제 목적으로 설명하고, 실제로 동작하는 증적을 준비하고, 심사 전에 협의하는 것이 중요합니다. **발표자는 통과를 약속하지 않습니다.**

**Q13. 금융회사는 무엇이 다른가요?**
전자금융감독규정의 망분리 요건이 추가로 적용되고, 인증 심사를 금융보안원이 맡는 경우가 있습니다. 2024.8 망분리 개선 로드맵과 2026.4 SaaS 이용 규정 완화가 있었지만, 세부 사항은 금융보안원 기준으로 확인합니다.

---

## 6. 발표 전 체크리스트

- [ ] 보안 전문 SA나 ISMS-P 컨설팅 파트너에게 Q&A 동석을 요청
- [ ] 모든 장표에 ISMS-P 항목 번호 표기 (청중은 번호로 생각함)
- [ ] 청중에게 미리 물어볼 것: 컨테이너 운영 여부, 망분리 여부, 업종(금융 여부), 최근 심사에서 받은 결함
- [ ] 데모 녹화본 준비
- [ ] 최신 고시 확인: 「개인정보의 안전성 확보조치 기준」 2025년 개정분(제4·5·6·8조는 2026.10.31 시행). 이 자료의 접속기록 보관기간과 인터넷망 차단 기준은 2023년 고시 기준입니다.
- [ ] 장표 하단에 면책 문구: "기술 구현 참고 자료이며, 인증 기준 해석과 결함 판단은 인증기관과 심사원의 권한입니다."

---

## 7. 출처

- 인증제 실효성 강화방안 (2026.4.10): [매일경제](https://www.mk.co.kr/news/it/12013633)
- 인증 기업 사고 이후 개편 배경: [조선일보 영문](https://www.chosun.com/english/national-en/2025/12/06/RVNANWJGBVEFXLGSWOFADR2BQ4/)
- ISMS-P 의무 인증 2027.7.1 시행: [DLA Piper](https://www.dlapiperdataprotection.com/?c=KR&t=law)
- 안전성 확보조치 기준 해설서 개정 (2026.11): [조선비즈 영문](https://biz.chosun.com/en/en-it/2026/11/05/CNAWEPBIEVDZHAYSAA5DV7E5TE/)
- 안전성 확보조치 기준 개정 시행일: [Digital Policy Alert](https://digitalpolicyalert.org/change/15641-personal-information-protection-commission-amendment-to-standards-for-measures-to-ensure-the-safety-of-personal-information)
- ISMS-P 2023 점검항목, 증적 예시, 결함사례 (영문): [Prowler 매핑](https://github.com/prowler-cloud/prowler/blob/master/prowler/compliance/aws/kisa_isms_p_2023_aws.json), [Prowler Hub](https://hub.prowler.com/compliance/kisa_isms_p_2023_aws)
- 금융권 망분리 개선 로드맵: [Lexology](https://www.lexology.com/library/detail.aspx?g=ca09f37c-8eee-44a3-998a-7d8a2d7191d4), SaaS 규정 완화: [조선일보 영문](https://www.chosun.com/english/market-money-en/2026/04/20/UBBLU7N2VVCS5F64NDH3OCZ6TM/)
- 쿠버네티스 운영 환경 사용률 82%: [CNCF 2025 연례 조사](https://www.cncf.io/blog/2026/01/20/kubernetes-fuels-ai-growth-organizational-culture-remains-the-decisive-factor/)
- 출시 지연 67%, 감사 실패 26%: [Red Hat 2024](https://www.redhat.com/en/resources/kubernetes-adoption-security-market-trends-overview)
- 1분 이하 컨테이너 60%, 머신 ID 4만 배: [Sysdig 2025](https://www.sysdig.com/press-releases/2025-usage-report)
- 감사 로그에 exec 안 명령이 남지 않음: [Teleport 블로그](https://goteleport.com/blog/how-to-tie-kubernetes-logs-to-individual-engineers/), 오픈소스 대안: [CNCF 블로그 (Security Profiles Operator)](https://www.cncf.io/blog/2025/10/07/auditing-user-activity-in-pods-and-nodes-with-the-security-profiles-operator/)
- exec 유휴 타임아웃 기본 4시간: [CIS Kubernetes Benchmark 항목](https://www.tenable.com/audits/items/CIS_Kubernetes_v1.5.1_Level_1.audit:8db3cc423f837e3bfbaedb74611f6539)
- Pod 간 통신 기본 무제한: [EKS 문서](https://docs.aws.amazon.com/eks/latest/userguide/cni-network-policy.html)
- EKS API 엔드포인트 기본 공개: [EKS 문서](https://docs.aws.amazon.com/eks/latest/userguide/cluster-endpoint.html)
- AWS K-ISMS 인증 범위 서비스: [AWS](https://aws.amazon.com/compliance/services-in-scope/K-ISMS/)
- EKS 기본 봉투 암호화: [EKS 문서](https://docs.aws.amazon.com/eks/latest/userguide/envelope-encryption.html)
- GuardDuty 런타임 모니터링의 EKS on Fargate 미지원: [GuardDuty 문서](https://docs.aws.amazon.com/guardduty/latest/ug/runtime-monitoring.html)
- EKS Auto Mode 노드 최대 21일: [EKS 문서](https://docs.aws.amazon.com/eks/latest/userguide/auto-upgrade.html), SSH/SSM 차단: [AWS 샘플 문서](https://aws-samples.github.io/sample-apex-skills/docs/skills/eks/eks-security/references/auto-mode-security/)
- EKS 버전 지원 기간: [EKS 문서](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html)
- ECR pull through cache: [ECR 문서](https://docs.aws.amazon.com/AmazonECR/latest/userguide/pull-through-cache.html), managed signing: [ECR 문서](https://docs.aws.amazon.com/AmazonECR/latest/userguide/managed-signing.html)
- AWS Backup for EKS: [AWS 블로그](https://aws.amazon.com/blogs/aws/secure-eks-clusters-with-the-new-support-for-amazon-eks-in-aws-backup/)
- GuardDuty Extended Threat Detection for EKS: [AWS 블로그](https://aws.amazon.com/blogs/aws/amazon-guardduty-expands-extended-threat-detection-coverage-to-amazon-eks-clusters/)
- AWS Config K-ISMS 적합성 팩: [AWS Config 문서](https://docs.aws.amazon.com/config/latest/developerguide/operational-best-practices-for-k-isms.html)
- QueryPie KAC: [QueryPie 문서](https://querypie.atlassian.net/wiki/spaces/QM/pages/580289624/10.0.0-en+Kubernetes)

출처 내용은 라이선스 준수를 위해 요약하고 재구성했습니다.
