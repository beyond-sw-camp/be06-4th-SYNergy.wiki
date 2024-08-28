<br>

## 📌 상세 기술 스택


- OS : Ubuntu 22.04
- Container : Docker v27.2.0
- Orchestration : Kubernetes v1.29.12
- k8s Dashboard : v2.7.0
- CNI : Calico v3.27.0
- CI/CD : Jenkins v2.473
<!--
- Monitoring : Prometheus, Grafana(dashboard_ID - 315)
- Notification : Slack plugin
-->

<br>

## 🖥️ SYNerge 네트워크 운영 환경
<!--
<p align="center">
<img width="80%" src="./img/k8s_system.png"></p>
-->

- CentOS 8 기반의 리눅스 가상 머신 5대로 구성된 k8s 클러스터를 구축
- Master Node :1대 ( 4 core , 12GB )
- Worker Node: 4대 ( 2 core , 8GB )
- k8s 클러스터 내부의 Pod 간 통신을 위한 네트워크 플러그인 위해 Calico CNI 설치
- Service 생성시 LoadBalance Type 사용을 위해 Metallb를 설치
- 같은 네트워크 대역폭을 사용하여 하나의 k8s 클러스터를 구성하기 위해 네트워크 장치로 브릿지를 사용

<br>

## CI/CD 의 필요성 ❓

#### 팀원끼리 기능을 만든 후 하루에 여러번 코드변경 및 통합하는 과정이 지속적으로 반복되고
#### 그에 따라 충돌이 자주 발생하거나 코드품질이 하향될 수 있다.
#### ➡ 개발주기 초기에 문제를 감지하고 충돌없이 코드품질이 유지되도록 보장해주면서 
#### 동시에 작업할 수 있도록 해주는 CI의 필요성이 대두되었다.
#### 개발자가 코드 변경에 따른 빌드 및 테스트 과정을 수동으로 해야하고 그에 따른 코드 검증 및 배포에 시간이 많이 소요된다. 
#### ➡ 새로운 기능을 추가하거나, 에러를 수정할 때마다 지속적으로 배포해줄 수 있는 CD의 필요성이 대두되었다.

<br>

## CI/CD 의 기대효과 💥

#### 통합된 코드를 자동으로 빌드하고 테스트할 수 있고, 이를 통해 코드 충돌이나 오류를 빠르게 발견하고 수정이 가능해지며, 
#### 코드를 안정적으로 배포 가능한 상태로 유지하며, 자동으로 실제 운영 환경에 배포가 가능해진다. 
#### 또한 코드의 버그나 이슈가 초기에 발견되 수정비용이 줄어들고, 그에 따라 리스크가 감소된다. 


  <br>

---



## 🖥️ 운영 환경 : 쿠버네티스 & 컨테이너 운영 환경 구성

### 🧐 쿠버네티스를 이용한 이유

### ✅ 유연성
#### 단일 서버에 여러 컨테이너를 배포하거나 여러 서버에 분산하여 컨테이너를 배포할 때 자동으로 관리해주고 
#### 트래픽의 양에 따라서 리소스를 많이 할당하거나 적게 할당해주는 유연성을 가지고 있다.

<br>

### ✅ 일관성 및 자가치유기능

#### 쿠버네티스를 사용하면 개발부터 프로덕션까지 일관된 운영 환경을 유지할 수 있다. 이는 환경 간 불일치로 인한 문제를 줄여주고 
#### 배포 및 운영 과정에서 발생하는 오류를 최소화할 수 있다. 또한 실패한 컨테이너를 자동으로 감지하고 재시작하거나, 
#### 정상적으로 동작하지 않는 노드를 제외하는 등 자가 치유 기능을 제공해 시스템의 안정성을 유지하게 해준다.


### ✔️ Calico CNI
<!--
<p align="center">
<img width="80%" src="./img/cni_benchmark.jpg"><br>Calico CNI를 사용한 k8s 클러스터의 네트워크 성능 테스트 결과</p>
-->

### 📁 &nbsp;&nbsp;k8s 클러스터 구성도

<br>

[//]: # (![클러스터 구성도]&#40;./img/clusterArchitecture.jpg&#41;)

#### ✅ k8s 클러스터는 총 5대의 노드로 클러스터를 구성했다.

<details>
  <summary><b>노드 상세 정보</b></summary> 
  <br>

- #### 쿠버네티스는 클러스터의 네트워크 환경을 효율적으로 관리하고 네트워크 구성 요소와 밀접하게 통합되는 가상 네트워크 드라이버를 설치해줘야하므로 CNI 소프트웨어 중에서 Calico를 선택했다.
    #### Calico는 다른 CNI 소프트웨어에 비해서 자원소모량이 적어 한정적인 자원을 효율적으로 사용이 가능하다. 
    #### 또한 간단한 배포와 운영, 그리고 클라우드 및 다양한 환경에서 잘 작동하는 네트워크 관리 도구라는 점에서 쿠버네티스와 젠킨스를 처음 접하는 팀원이 많으므로  Calico를 선택했다.

- #### Calico는 LoadBalancer Type의 서비스를 제공하지 않으므로, "metallb" 를 추가로 사용하게 되었다.
- #### "metrics" 는 HPA를 통한 Autoscaling 구현 즉, metrics를 기반으로 파드의 수를 자동으로 조절하기 위해 사용했다.

</details>
<br>

<details>
<summary><b>Pod 상세 설명</b></summary>  
<br>

### ✅ 각 Worker 노드에는 다음과 같은 파드가 공통적으로 생성된다.

> - **calico-node : 네트워크 정책을 관리하고 구성하는 역할**
> - **kube-proxy: 파드 간 통신 및 클러스터 내 네트워크 트래픽을 관리하는 역할**
> - **metalib-system : 클러스터 내에서 로드 밸런싱 및 외부 서비스 노출을 담당하는 역할**

<br>

### ✅ Master Node에는 다음과 같은 파드들이 추가된다.

> **kube-system Namespace**
>
> - **coredns : 클러스터 내에서 DNS 서버 역할**
> - **calico-kube-controllers : 클러스터 내에서 네트워크 정책을 관리하고 구성하는 역할**
> - **metrics-server : 클러스터 내에서 파드 및 노드의 리소스 사용량 및 성능 지표를 수집하고 노출하는 역할**

<br>

> **metallb-system Namespace**
>
> - **metallb-speaker : 외부 라우팅 장치와 통신하여 로드 밸런서에 할당된 IP 주소를 라우팅하는 역할**
> - **metallb-controller : 클러스터 내에서 IP 주소 범위를 관리하고, 외부 서비스에 IP 주소를 동적으로 할당하고 회수하는 역할**

 <br>

> **Calico**
> 
> - **calico-node: 각 노드에서 실행되는 데몬으로, 파드 네트워크 트래픽을 라우팅하고 네트워크 정책을 관리**
> - **calico-kube-controllers: Calico의 네트워크 정책 및 IP 관리와 관련된 작업을 수행하는 컨트롤러 파드**

<br>

> **Control Plane**
> 
> - **kube-apiserver: 쿠버네티스 API 서버로 모든 클러스터 관리 명령이 이 서버를 통해 전달**
> - **etcd: 클러스터의 상태를 저장하는 분산형 키-값 데이터베이스**
> - **kube-controller-manager: 파드 상태 관리, 레플리카셋, 노드 상태 확인 등의 다양한 컨트롤러를 실행**
> - **kube-scheduler: 새로 생성된 파드가 어떤 워커 노드에 배포될지를 결정하는 스케줄러**
> - **cloud-controller-manager (클라우드 환경에서): 클라우드와 관련된 자원 관리(예: 클라우드 로드밸런서)를 담당**

---

</>
</details>


<!--
### 🖥️ 모니터링 시스템
- Prometheus와 Grafana를 이용한 모니터링 시스템 구축
- Prometheus는 k8s 클러스터 내부에서 동작하며, 클러스터 내부의 master 노드와 worker 노드에 설치되어 있는 node-exporter를 통해 metric 데이터를 수집
- Grafana는 Prometheus의 NodePort 주소로 연동하여 metric 데이터를 시각화
- Grafana 대시보드를 통해 클러스터의 상태를 실시간으로 확인 가능 
-->

<br>

## ✨젠킨스 파이프라인(배포 시나리오)
<details>
    <summary>
<span style="font-size:150%"> 백엔드 배포 시나리오 </span></summary>
<!--
<p align="center">
<img width="80%" src="img/jenkins-backend.png"></p>
-->

1. 🚀 git push
    - 각 브랜치에서 작업이 끝난 후 PR을 요청하여 develop 브랜치에 push를 진행한다.
2. 🔗 webhook
    - merge가 이뤄지면 14149 포트번호로 포트포워딩 되어 있는 젠킨스 서버로 Webhook이 이뤄진다.
3. 🛠️ Project Clean ~ Project Build
    - 최초 깃허브에서 프로젝트를 clone한 뒤 backend 프로젝트로 이동한다.
    - 먼저 Spring Boot 프로젝트를 clean하여 기존에 존재했던 target 폴더를 지운다.
    - 그 다음 Spring Boot 프로젝트를 compile 하여 target 폴더를 생성한다.
    - target 폴더가 생성되고 난 뒤 mvn test를 통해 테스트를 진행한다.
    - 테스트가 완료된 Spring Boot 프로젝트를 mvn package하여 배포할 수 있는 jar 파일을 생성한다.
4. 📦 Docker Build ~ Docker Push
    - Spring Boot 프로젝트에 포함되어 있는 도커 파일을 바탕으로 docker build를 하여 새로운 버전의 도커 이미지를 생성한다.
    - 생성된 도커 이미지를 docker push 명령어를 통해서 도커 허브에 이미지를 업로드한다.
5. 🚀 Docker Image Push
    - 도커 허브에 이미지를 업로드하게 되면 새로운 버전으로 업로드 된다. ex) lat32t:backend1.x
6. ⚙️ Send Artifacts ~ Modify and Apply Deployment
    - 도커 허브에 이미지를 업로드하는 과정이 성공적으로 완료되면 k8s master 노드의 ssh 서버로 접속하여 기존의 Spring Boot 프로젝트에 있던
백엔드 메니페스트 파일을 옮긴다.
    - k8s master 노드로 옮겨진 백엔드 메니페스트 파일을 kubectl apply 명령어를 통해서 적용시킨다.
7. ⚙️ K8S Deployment Docker Image Update
    - 백엔드 메니페스트 파일이 적용되면 이전에 도커 허브로 올렸던 최신 버전의 도커 이미지를 바탕으로 새로운 Deployment를 생성하게 된다.
</br>
</details>

<details>
    <summary>
<span style="font-size:150%"> 프론트엔드 배포 시나리오 </span></summary>
<!--
<p align="center">
<img width="80%" src="img/jenkins-front.png"></p>
-->

1. 🚀 git push
   - 각 브랜치에서 작업이 끝난 후 PR을 요청하여 develop 브랜치에 push를 진행한다.
2. 🔗 webhook
   - merge가 이뤄지면 14149 포트번호로 포트포워딩 되어 있는 젠킨스 서버로 Webhook이 이뤄진다.
3. 🔧 Install Dependencies
    - frontend 폴더로 이동하여 package.json 파일을 바탕으로 npm install을 진행한다.
4. 🛠️ Project Test ~ Project Build
    - npm install 과정이 정상적으로 완료된 뒤 npm run test를 통해 미리 작성한 테스트 코드를 실행한다.
    - 테스트가 정상적으로 완료되면 npm run build를 통해 dist 폴더를 생성해준다. 
5. 📦 Docker Build ~ Docker Push
   - frontend 프로젝트에 포함되어 있는 도커 파일을 바탕으로 docker build를 하여 새로운 버전의 도커 이미지를 생성한다.
   - 생성된 도커 이미지를 docker push 명령어를 통해서 도커 허브에 이미지를 업로드한다.
6. 🚀 Docker Image Push
   - 도커 허브에 이미지를 업로드하게 되면 새로운 버전으로 업로드 된다. ex) lat32t:frontend1.x
7. ⚙️ Send Artifacts ~ Modify and Apply Deployment
   - 도커 허브에 이미지를 업로드하는 과정이 성공적으로 완료되면 k8s master 노드의 ssh 서버로 접속하여 기존의 프론트엔드 프로젝트에 있던
   백엔드 메니페스트 파일을 옮긴다.
   - k8s master 노드로 옮겨진 프론트엔드 메니페스트 파일을 kubectl apply 명령어를 통해서 적용시킨다.
8. ⚙️ K8S Deployment Docker Image Update
   - 프론트엔드 메니페스트 파일이 적용되면 이전에 도커 허브로 올렸던 최신 버전의 도커 이미지를 바탕으로 새로운 Deployment를 생성하게 된다.

</details>


<!--
<details>
    <summary>
<span style="font-size:150%"> Slack 알림 </span></summary>
<p align="center">
<img width="50%" src="img/slack_notification.png"></p>

- 성공과 실패 메시지에 포함되는 내용
  - 슬렉 알림 색깔 ex) Green, Red
  - 성공 및 실패 메시지 ex) SUCCESSFUL, FAILED
  - 어떤 파이프라인 stage에서 발생한 이벤트인지 ex) stage - 'Git Clone'
  - 현재 작업의 이름, 빌드 번호, 빌드 url ex) Job Info - 'frontend-pipe[100]'(http://[Jenkins_URL]) 

- ✅ 성공 메시지 <br>
  - 파이프라인이 성공적으로 완료되었을 때 발생하는 메시지<br>
  <img width="50%" src="img/slack_success.png">

- ❌ 실패 메시지 <br>
  - 파이프라인이 실패했을 때 발생하는 메시지<br>
  <img width="50%" src="img/slack_fail.png">

</details>
-->