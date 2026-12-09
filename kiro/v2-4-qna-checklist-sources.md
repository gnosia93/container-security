# [4/4] 발표자용 자료 (장표에는 넣지 않음)

## 추가 예상 질문과 답변
Q1~Q12는 v1 문서 5장을 그대로 씁니다. 아래는 금융 고객과 도입 검토 고객을 위해 바꾸거나 더한 질문입니다.

**Q13. 금융회사는 무엇이 다른가요?**
전자금융감독규정의 망분리와 클라우드 이용 절차가 더해지고, ISMS-P 심사를 금융보안원이 맡는 경우가 있습니다. 장표 17의 타임라인처럼 규제가 빠르게 바뀌고 있으니 세부 사항은 금융보안원 기준으로 확인합니다.

**Q14. 망분리가 완전히 풀리면 컨테이너 쓰기가 쉬워지나요?**
역량 있는 회사부터 엄격한 대체 통제를 전제로 단계적으로 추진되고, 기준은 2027년 1분기에 나올 예정입니다. "쉬워진다"기보다 "대체 통제를 증명하면 쓸 수 있다"로 바뀌는 것이라, 오늘 다룬 통제와 증적이 그대로 준비 자료가 됩니다.

**Q15. 금융보안원 CSP 안전성 평가에 EKS도 들어가나요?**
AWS는 금융보안원과 매년 CSP 안전성 평가를 진행합니다. 2023년 평가는 서울 리전 4개 AZ의 데이터센터와 리전에서 제공하는 서비스가 범위였고 고객 59곳이 참여했습니다. 최신 연도 보고서와 서비스 범위는 AWS 담당자를 통해 확인해 달라고 안내합니다.

**Q16. 개발·테스트 환경은 인터넷을 써도 되나요?**
2022년 개선안으로 개발·테스트 서버의 망분리 예외가 생겼지만 적용 조건이 있습니다. 조건은 금융보안원 해설로 확인하고, 운영 환경은 승인된 이미지 반입 경로를 유지하는 것이 안전합니다.

**Q17. 컨테이너가 VM보다 덜 안전한가요?**
격리 강도만 보면 VM이 강합니다. 대신 컨테이너는 배포 전 정책 강제, 코드로 남는 구성, 빠른 교체 덕분에 통제를 자동화하기 쉽습니다. 민감한 워크로드는 전용 노드나 Pod마다 격리되는 Fargate를 씁니다.

**Q18. 컨테이너 보안 SaaS를 써도 되나요?**
금융권은 2026년 4월 개정으로 금융보안원 등의 평가를 통과한 SaaS만 내부망에서 쓸 수 있고, 반기별 점검과 정보보호위원회 보고가 필요합니다. 해당 제품이 평가를 받았는지 먼저 확인합니다. 비금융권도 개인정보가 담긴 로그가 해외에 저장되면 국외 이전(3.3.4) 문제가 생깁니다.

**Q19. 외부 취약점 분석·평가가 연 2회로 늘면 컨테이너 환경은 어떻게 점검하나요?**
수동으로는 감당하기 어렵습니다. 노드 OS는 기존 방식으로, 쿠버네티스 설정은 CIS EKS Benchmark 자동 점검으로, 이미지는 레지스트리 지속 스캔으로 나눕니다. API 엔드포인트와 인그레스 같은 외부 접점은 자산 목록에 넣어 점검 범위에 포함합니다.

**Q20. 운영 인력이 적은데 어디까지 직접 해야 하나요?**
컨트롤 플레인은 AWS가 운영합니다. EKS Auto Mode는 노드 AMI 패치와 교체(최대 21일)를 AWS가 맡고, Fargate는 노드를 관리할 필요가 없습니다. 고객이 꼭 직접 해야 하는 것은 권한, 네트워크 정책, 로그 보관, 이미지 관리입니다.

## 발표 전 체크리스트
- [ ] 보안 전문 SA나 ISMS-P·금융 컨설팅 파트너에게 Q&A 동석을 요청
- [ ] 사전 설문: 업종, EKS 운영 여부와 규모, 망분리 여부, 최근 심사에서 받은 결함
- [ ] 금융: 2026.11 혁신방안의 후속 조치와 전자금융감독규정 개정 상황을 발표 직전에 다시 확인
- [ ] 고시: 「개인정보의 안전성 확보조치 기준」 2025년 개정분(제4·5·6·8조, 2026.10.31 시행)을 확인하고 장표 13의 인터넷망 차단 기준과 장표 14의 보관기간을 대조
- [ ] 금융보안원 CSP 안전성 평가의 최신 연도 범위를 AWS 내부에서 확인
- [ ] 데모 녹화본 준비
- [ ] 모든 장표 하단에 면책 문구와 출처
- [ ] 특정 제품을 언급할 때는 예시임을 밝힘

**외워 둘 숫자**: 60%(1분 안에 사라지는 컨테이너), 67%(출시 지연), 10대→500대(정밀 점검), 2027.7.1(ISMS-P 의무 인증), 1년·2년(접속기록), 4시간(exec 유휴 타임아웃), 연 2회(대형 금융사 외부 취약점 평가), 2027년 1분기(망분리 해제 기준)

## 출처

**규제와 정책**
- ISMS-P 실효성 강화방안(2026.4.10): [매일경제](https://www.mk.co.kr/news/it/12013633)
- ISMS-P 의무 인증 2027.7.1: [DLA Piper](https://www.dlapiperdataprotection.com/?c=KR&t=law)
- 안전성 확보조치 기준 해설서 개정(2026.11): [조선비즈 영문](https://biz.chosun.com/en/en-it/2026/11/05/CNAWEPBIEVDZHAYSAA5DV7E5TE/)
- 안전성 확보조치 기준 개정 시행일: [Digital Policy Alert](https://digitalpolicyalert.org/change/15641-personal-information-protection-commission-amendment-to-standards-for-measures-to-ensure-the-safety-of-personal-information)
- ISMS-P 2023 점검항목과 결함사례(영문): [Prowler](https://github.com/prowler-cloud/prowler/blob/master/prowler/compliance/aws/kisa_isms_p_2023_aws.json)
- 금융권 클라우드·망분리 개선(2022.4): [The Korean Law Blog](https://www.thekoreanlawblog.com/2022/08/korean-cloud-computing-laws.html)
- 망분리 개선 로드맵(2024.8): [매일경제 영문](https://www.mk.co.kr/en/economy/11092106)
- SaaS 망분리 예외 상시화(2026.4): [조선비즈 영문](https://biz.chosun.com/en/en-finance/2026/04/17/CW7IMYSNURHA7KNK4PDTLEU4PM/), [조선일보 영문](https://www.chosun.com/english/market-money-en/2026/04/20/UBBLU7N2VVCS5F64NDH3OCZ6TM/)
- 전 금융권 보안체계 혁신방안(2026.11.5): [매일경제 영문](https://www.mk.co.kr/en/economy/12198214), [서울경제 영문](https://en.sedaily.com/finance/2026/11/06/korea-to-fully-lift-network-separation-rules-for-ai-security)

**조사 데이터**
- [Red Hat 2024](https://www.redhat.com/en/resources/kubernetes-adoption-security-market-trends-overview): 출시 지연 67%, 감사 실패 26%
- [Sysdig 2025](https://www.sysdig.com/press-releases/2025-usage-report): 수명 1분 이하 60%, 머신 ID 4만 배, 운영 중 취약점 6% 미만
- [CNCF 2025](https://www.cncf.io/blog/2026/01/20/kubernetes-fuels-ai-growth-organizational-culture-remains-the-decisive-factor/): 쿠버네티스 운영 환경 사용 82%

**AWS**
- [K-ISMS 인증 범위](https://aws.amazon.com/compliance/services-in-scope/K-ISMS/)
- [금융보안원 CSP 안전성 평가 2023](https://aws.amazon.com/blogs/security/aws-completes-the-2023-south-korea-csp-safety-assessment-program/)
- [CSAP 하 등급](https://aws.amazon.com/blogs/security/aws-achieves-cloud-security-assurance-program-csap-low-tier-certification-in-aws-seoul-region/)
- [EKS 운영자 무접근 설계 검증](https://aws.amazon.com/blogs/security/amazon-elastic-kubernetes-service-gets-independent-affirmation-of-its-zero-operator-access-design/)
- [EKS 프라이빗 클러스터](https://docs.aws.amazon.com/eks/latest/userguide/private-clusters.html), [API 엔드포인트 기본 공개](https://docs.aws.amazon.com/eks/latest/userguide/cluster-endpoint.html), [컨트롤 플레인 로그](https://docs.aws.amazon.com/eks/latest/userguide/control-plane-logs.html), [네트워크 정책](https://docs.aws.amazon.com/eks/latest/userguide/cni-network-policy.html)
- [ECR pull through cache](https://docs.aws.amazon.com/AmazonECR/latest/userguide/pull-through-cache.html), [ECR 계정 간 복제](https://docs.aws.amazon.com/AmazonECR/latest/userguide/replication.html), [ECR managed signing](https://docs.aws.amazon.com/AmazonECR/latest/userguide/managed-signing.html)
- [EKS Auto Mode 노드 최대 21일](https://docs.aws.amazon.com/eks/latest/userguide/auto-upgrade.html), [GuardDuty Runtime Monitoring](https://docs.aws.amazon.com/guardduty/latest/ug/runtime-monitoring.html), [EKS 버전 지원 기간](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html)

**기술 근거**
- [exec 안 명령이 감사 로그에 남지 않음 (Teleport)](https://goteleport.com/blog/how-to-tie-kubernetes-logs-to-individual-engineers/)
- [exec 유휴 타임아웃 기본 4시간 (CIS)](https://www.tenable.com/audits/items/CIS_Kubernetes_v1.5.1_Level_1.audit:8db3cc423f837e3bfbaedb74611f6539)

출처 내용은 라이선스 준수를 위해 요약하고 재구성했습니다.
