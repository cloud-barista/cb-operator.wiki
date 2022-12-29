
### [각 FW별 컨테이너 이미지를 최신 버전으로 업데이트]

[점검 대상]
- CB-Spider: https://hub.docker.com/r/cloudbaristaorg/cb-spider/tags?page=1&ordering=last_updated
- CB-Tumblebug: https://hub.docker.com/r/cloudbaristaorg/cb-tumblebug/tags?page=1&ordering=last_updated
- CB-Ladybug: https://hub.docker.com/r/cloudbaristaorg/cb-ladybug/tags?page=1&ordering=last_updated
- CB-Dragonfly: https://hub.docker.com/r/cloudbaristaorg/cb-dragonfly/tags?page=1&ordering=last_updated
- cb-webtool: https://hub.docker.com/r/cloudbaristaorg/cb-webtool/tags?page=1&ordering=last_updated
- cb-mapui: https://hub.docker.com/r/cloudbaristaorg/cb-mapui/tags?page=1&ordering=last_updated

[반영 대상]
- Docker Compose files
  - https://github.com/cloud-barista/cb-operator/blob/master/docker-compose-mode-files/docker-compose.yaml
  - https://github.com/cloud-barista/cb-operator/blob/master/docker-compose-mode-files/docker-compose-df-only.yaml
- Helm chart
  - https://github.com/cloud-barista/cb-operator/blob/master/helm-chart/Chart.yaml
  - https://github.com/cloud-barista/cb-operator/blob/master/helm-chart/charts/cb-spider/Chart.yaml
  - https://github.com/cloud-barista/cb-operator/blob/master/helm-chart/charts/cb-tumblebug/Chart.yaml
  - https://github.com/cloud-barista/cb-operator/blob/master/helm-chart/charts/cb-ladybug/Chart.yaml
  - https://github.com/cloud-barista/cb-operator/blob/master/helm-chart/charts/cb-dragonfly/Chart.yaml
  - https://github.com/cloud-barista/cb-operator/blob/master/helm-chart/charts/cb-webtool/Chart.yaml
  - https://github.com/cloud-barista/cb-operator/blob/master/helm-chart/charts/cb-tumblebug/charts/cb-tumblebug-mapui/Chart.yaml

### [각 FW별 환경변수 및 포트를 점검하여, 신규 환경변수 및 포트는 추가하고, operator 환경에 맞게 변경]

[점검 대상]
- CB-Spider
  - https://github.com/cloud-barista/cb-spider/blob/master/setup.env
  - https://github.com/cloud-barista/cb-spider/blob/master/Dockerfile
- CB-Tumblebug
  - https://github.com/cloud-barista/cb-tumblebug/blob/main/conf/setup.env
  - https://github.com/cloud-barista/cb-tumblebug/blob/main/Dockerfile
- CB-Ladybug
  - https://github.com/cloud-barista/cb-ladybug/blob/master/conf/setup.env
  - https://github.com/cloud-barista/cb-ladybug/blob/master/Dockerfile
- CB-Dragonfly
  - https://github.com/cloud-barista/cb-dragonfly/blob/master/Dockerfile
- cb-webtool
  - https://github.com/cloud-barista/cb-webtool/blob/master/conf/setup.env
  - https://github.com/cloud-barista/cb-webtool/blob/master/Dockerfile
- cb-mapui
  - https://github.com/cloud-barista/cb-mapui/blob/main/Dockerfile

[반영 대상]
- Docker Compose files
  - https://github.com/cloud-barista/cb-operator/blob/master/docker-compose-mode-files/docker-compose.yaml
  - https://github.com/cloud-barista/cb-operator/blob/master/docker-compose-mode-files/docker-compose-df-only.yaml
- Helm chart
  - https://github.com/cloud-barista/cb-operator/blob/master/helm-chart/charts/cb-spider/values.yaml
  - https://github.com/cloud-barista/cb-operator/blob/master/helm-chart/charts/cb-tumblebug/values.yaml
  - https://github.com/cloud-barista/cb-operator/blob/master/helm-chart/charts/cb-ladybug/values.yaml
  - https://github.com/cloud-barista/cb-operator/blob/master/helm-chart/charts/cb-dragonfly/values.yaml
  - https://github.com/cloud-barista/cb-operator/blob/master/helm-chart/charts/cb-webtool/values.yaml
  - https://github.com/cloud-barista/cb-operator/blob/master/helm-chart/charts/cb-tumblebug/charts/cb-tumblebug-mapui/values.yaml

### [각 FW별 `*.conf` 및 static/asset 파일을 점검하여, 신규 파일은 추가하고, 기존 파일은 업데이트하며, operator 환경에 맞게 변경]

[점검 대상]
- CB-Spider: 
  - https://github.com/cloud-barista/cb-spider/tree/master/conf
- CB-Tumblebug: 
  - https://github.com/cloud-barista/cb-tumblebug/tree/main/conf
  - https://github.com/cloud-barista/cb-tumblebug/tree/main/assets
- CB-Ladybug: 
  - https://github.com/cloud-barista/cb-ladybug/tree/master/conf
- CB-Dragonfly: 
  - https://github.com/cloud-barista/cb-dragonfly/tree/master/conf
- cb-webtool: 
  - https://github.com/cloud-barista/cb-webtool/tree/master/conf
- cb-mapui: N/A

[반영 대상]
- Docker Compose files
  - https://github.com/cloud-barista/cb-operator/tree/master/docker-compose-mode-files/conf
- Helm chart
  - https://github.com/cloud-barista/cb-operator/tree/master/helm-chart/charts 아래 각 chart의 `files/conf` 디렉토리
  - 새로 추가된 YAML 파일이 있다면, 각 FW의 `configmap.yaml`에 해당 항목을 추가 <br>
    (예: https://github.com/cloud-barista/cb-operator/blob/master/helm-chart/charts/cb-tumblebug/templates/configmap.yaml)