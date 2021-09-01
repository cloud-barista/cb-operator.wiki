
## 서브시스템 구조

CB-Bridge 서브시스템은 다음 그림에서 보는 바와 같이 Cloud-Barista 개발 지원 기능 블록, Cloud-Barista 실행 관리 기능 블록, Cloud-Barista 운용 지원 기능 블록으로 구성되며, 각 블록별 제공 기능은 다음과 같다.

<br>
<center><img src="https://raw.githubusercontent.com/cloud-barista/cb-operator/master/docs/images/4-32.png" alt="멀티 클라우드 서비스 공통 플랫폼 운용 관리 프레임워크 구조도" width="600"/></center>
<br>

- Cloud-Barista 개발 지원 기능 <br>
Cloud-Barista 개발에 도움을 주는 기능을 제공하며, Cloud-Barista 공통 활용 패키지와 Cloud-Barista 지속적 통합 기능으로 구성되어 있다.
- Cloud-Barista 실행 관리 기능 <br>
사용자의 Cloud-Barista 시스템 가동 및 종료 요청에 따라 모든 프레임워크를 가동 및 종료 시키며, Cloud-Barista 시스템 가동의 경우 이미지 관리 기능으로부터 얻은 대상 프레임워크 이미지를 이용하여 오케스트레이션 기능을 통해서 대상 프레임워크의 실행을 요청한다.
- Cloud-Barista 운용 지원 기능 <br>
Cloud-Barista 시스템 운용을 지원하는 기능을 제공하며, Cloud-Barista 컨테이너 오케스트레이션 기능, Cloud-Barista API 중계 및 추적 관리, Cloud-Barista 상태 모니터링 기능으로 구성되어 있다.
