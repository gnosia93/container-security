# container-security


### 1. 컨테이너 내부 접근(exec, debug) 차단 ###

![](https://github.com/gnosia93/container-security/blob/main/images/k8s-exec-debug.jpg)



## 1. 네트워크 격리 및 인바운드/아웃바운드 통제 (2.6.1 네트워크 접근) ##

* 핵심 질문: "파드 간 통신이 무분별하게 열려 있거나, 침해된 파드가 외부 C&C 서버로 개인정보를 유출할 수 있지 않나요?"
* 다룰 내용:
  * Kubernetes NetworkPolicy (Cilium / Calico / VPC CNI): 기본 차단(Default Deny) 정책 및 네임스페이스/파드 간 최소 권한 통신 허용
	* EKS 엔드포인트 접근 통제: 클러스터 API 서버를 Public이 아닌 Private 전용으로 잠그고 Bastion/VPN을 통해서만 접근하도록 구성
	* Egress(아웃바운드) 통제: NAT Gateway / AWS Network Firewall을 통한 외부 도메인 화이트리스트 제어
