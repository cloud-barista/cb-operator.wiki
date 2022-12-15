## cb-operator 개요
- Cloud-Barista 시스템의 실행, 상태정보 제공, 종료 등을 지원하는 관리 도구 입니다.
- 2가지 모드를 제공합니다.
  - [Docker Compose 모드](../Docker-Compose-mode)
  - [Kubernetes 모드](../K8s-mode)
- Cloud-Barista 실행 환경에 따른 모드 선택 가이드
  - Cloud-Barista를 단일 노드에서, Kubernetes 클러스터 없이 간단히 실행하고 싶다 → [Docker Compose 모드](../Docker-Compose-mode)
  - Cloud-Barista를 단일 노드에서, Kubernetes 클러스터 상에 실행하고 싶다 → [Kubernetes 모드](../K8s-mode)
  - 다중 노드로 구성된 Kubernetes 클러스터에 Cloud-Barista를 실행하고 싶다 → [Kubernetes 모드](../K8s-mode)