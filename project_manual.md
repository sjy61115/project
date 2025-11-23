# 📘 Kubernetes Project Manual: Guestbook Application

이 문서는 이 프로젝트의 구조를 전혀 모르는 사람도 이해하고 실행할 수 있도록 작성된 **완전 가이드**입니다.

## 1. 프로젝트 개요 (Big Picture)

이 프로젝트는 **방명록(Guestbook)** 웹 애플리케이션을 Kubernetes 클러스터 위에 배포하는 시스템입니다.
시스템은 크게 두 부분으로 나뉩니다:

1.  **프론트엔드 (Frontend)**: 사용자가 웹 브라우저로 접속하는 화면 (Nginx 웹 서버)
2.  **백엔드 (Backend)**: 실제 데이터를 처리하는 서버 (Tomcat 와스 서버)

### 🚦 트래픽 흐름 (Traffic Flow)
사용자가 사이트에 접속했을 때 신호가 이동하는 길입니다:

1.  **사용자 (User)**
    ⬇️ (인터넷/브라우저)
2.  **MetalLB (Load Balancer)**: 외부에서 들어오는 문지기. 실제 IP 주소를 부여합니다.
    ⬇️
3.  **Ingress (Nginx Ingress Controller)**: 교통 정리 경찰. `sobottle.store`라는 도메인을 보고 올바른 서비스로 안내합니다.
    ⬇️
4.  **Frontend Service (`nginx-deploy-svc`)**: 프론트엔드 파드들로 가는 다리.
    ⬇️
5.  **Frontend Pod (`nginx-deploy`)**: 실제 웹페이지를 보여주는 서버.
    ⬇️ (내부 통신)
6.  **Backend Service (`tomcat-deploy-svc`)**: 백엔드 파드들로 가는 다리.
    ⬇️
7.  **Backend Pod (`tomcat-deploy`)**: 데이터를 처리하는 서버.

---

## 2. 파일별 상세 설명 (Files Breakdown)

각 YAML 파일이 어떤 역할을 하는지 설명합니다.

### 🌐 네트워크 및 외부 접속 관련
| 파일명 | 역할 | 비유 |
| :--- | :--- | :--- |
| **`metallb-config.yaml`** | **IP 주소 할당기**<br>외부에서 접속 가능한 IP 대역(`192.168.114.200~210`)을 설정합니다. | "우리 가게 주소는 200번지부터 210번지까지 쓸 수 있어"라고 등록하는 것. |
| **`nginx-ingress.yaml`** | **도메인 연결기**<br>`sobottle.store`라는 주소로 들어오면 Nginx 서비스로 보내라고 설정합니다. | "간판에 'sobottle.store'라고 써진 손님은 1층 로비로 안내해" |
| **`nginx-deploy-svc.yaml`** | **프론트엔드 대표 번호**<br>여러 개의 Nginx 파드를 하나로 묶어주는 내부 주소입니다. | "상담원 연결(0번)"을 누르면 상담원 중 한 명에게 연결해주는 대표 전화. |
| **`tomcat-deploy-svc.yaml`** | **백엔드 대표 번호**<br>Tomcat 파드들을 묶어줍니다. 특이하게 고정 IP `10.100.100.200`을 씁니다. | "직원 전용 핫라인". 외부엔 공개 안 되고 내부 직원끼리만 씀. |

### 📦 서버(애플리케이션) 배포 관련
| 파일명 | 역할 | 비유 |
| :--- | :--- | :--- |
| **`nginx-deploy.yaml`** | **프론트엔드 공장**<br>Nginx 서버(파드)를 3개(`replicas: 3`) 만들고 관리합니다. | "Nginx 로봇을 항상 3명 유지해. 한 명 아프면 새로 뽑아." |
| **`tomcat-deploy.yaml`** | **백엔드 공장**<br>Tomcat 서버(파드)를 3개 만들고 관리합니다. | "Tomcat 로봇도 3명 유지해." |

### 📈 자동 크기 조절 (Auto Scaling)
| 파일명 | 역할 | 비유 |
| :--- | :--- | :--- |
| **`nginx-deploy-hpa.yaml`** | **프론트엔드 자동 증설**<br>CPU 사용량이 50% 넘으면 파드를 최대 9개까지 늘립니다. | "손님 많아지면 알바생 최대 9명까지 더 불러!" |
| **`tomcat-deploy-hpa.yaml`** | **백엔드 자동 증설**<br>마찬가지로 바쁘면 Tomcat 서버를 최대 9개까지 늘립니다. | "주방도 바쁘면 요리사 더 불러!" |

---

## 3. 실행 가이드 (Step-by-Step)

이 프로젝트를 처음부터 실행하는 순서입니다.

### 1단계: 네임스페이스 생성 (방 만들기)
가장 먼저, 프론트엔드와 백엔드가 살 공간(Namespace)을 만들어야 합니다.
```bash
kubectl create namespace front
kubectl create namespace back
```

### 2단계: MetalLB 설정 (주소지 등록)
외부 접속을 위한 IP 대역을 등록합니다.
```bash
kubectl apply -f metallb-config.yaml
```

### 3단계: 애플리케이션 배포 (직원 채용)
프론트엔드와 백엔드 서버를 생성합니다.
```bash
# 백엔드 먼저 (보통 뒤쪽부터 켜는 게 안정적)
kubectl apply -f tomcat-deploy.yaml
kubectl apply -f tomcat-deploy-svc.yaml

# 프론트엔드
kubectl apply -f nginx-deploy.yaml
kubectl apply -f nginx-deploy-svc.yaml
```

### 4단계: 외부 연결 설정 (간판 달기)
도메인을 연결합니다.
```bash
kubectl apply -f nginx-ingress.yaml
```

### 5단계: 자동 스케일링 설정 (비상 대책)
바쁠 때를 대비한 설정을 켭니다.
```bash
kubectl apply -f nginx-deploy-hpa.yaml
kubectl apply -f tomcat-deploy-hpa.yaml
```

---

## 4. 접속 테스트 (확인하기)

1.  **IP 확인**: Ingress가 어떤 IP를 받았는지 확인합니다.
    ```bash
    kubectl get svc -n ingress-nginx
    # EXTERNAL-IP 확인 (예: 192.168.114.200)
    ```
2.  **Hosts 파일 설정**: `sobottle.store`가 위 IP를 가리키도록 PC의 `hosts` 파일을 수정합니다.
    *   `C:\Windows\System32\drivers\etc\hosts` 파일에 추가:
        ```text
        192.168.114.200 sobottle.store
        ```
3.  **접속**: 브라우저 주소창에 `http://sobottle.store` 입력!

---

## 5. 문제 해결 (Troubleshooting)

*   **접속이 안 돼요!**
    *   `kubectl get pods -n front` 와 `kubectl get pods -n back` 명령어로 파드들이 `Running` 상태인지 확인하세요.
    *   `kubectl get svc -n ingress-nginx` 명령어로 EXTERNAL-IP가 잘 떴는지 확인하세요 (`<pending>`이면 MetalLB 문제).
*   **502 Bad Gateway 에러가 떠요!**
    *   Nginx는 켜졌는데 Tomcat(백엔드)과 연결이 안 되는 상황입니다.
    *   `tomcat-deploy-svc`가 잘 켜져 있는지, IP가 `10.100.100.200`으로 잘 잡혔는지 확인하세요.

---

## 6. (심화) 데이터베이스(DB) 별도 구축 및 연결

이 프로젝트의 소스코드(`index.jsp`)에는 **DB 접속 정보가 고정(Hardcoded)**되어 있습니다.
따라서 코드를 수정하지 않고 실행하려면, **DB 서버를 코드에 적힌 그대로** 만들어야 합니다.

### 1단계: 고정된 설정 확인 (`index.jsp`)
소스코드에 다음과 같이 박혀있습니다:
*   **DB IP**: `10.0.2.33` (이 IP를 가진 VM을 만들어야 합니다!)
*   **DB 이름**: `test`
*   **사용자**: `dbuser`
*   **비밀번호**: `dbuser`

### 2단계: DB용 VM 생성 및 IP 설정
1.  새로운 가상머신(Ubuntu 등)을 생성합니다.
2.  이 VM의 IP를 **`10.0.2.33`**으로 고정 설정합니다.
    *   주의: `10.0.2.x` 대역은 보통 VirtualBox의 NAT 대역입니다. Kubernetes 클러스터가 이 IP에 접근할 수 있는지 네트워크 구성을 확인해야 합니다. (같은 NAT 네트워크 안에 있거나, 포트포워딩 등이 필요할 수 있음)

### 3단계: MariaDB 설치 및 설정 (DB VM에서 실행)
```bash
# 1. 설치
sudo apt update
sudo apt install -y mariadb-server

# 2. 외부 접속 허용 설정
# /etc/mysql/mariadb.conf.d/50-server.cnf 파일을 열어서
# bind-address = 127.0.0.1 부분을 0.0.0.0 으로 변경
sudo sed -i 's/bind-address            = 127.0.0.1/bind-address            = 0.0.0.0/' /etc/mysql/mariadb.conf.d/50-server.cnf
sudo systemctl restart mariadb

# 3. DB 및 사용자 생성 (코드에 적힌 그대로!)
sudo mysql -u root -p <<EOF
CREATE DATABASE test;
CREATE USER 'dbuser'@'%' IDENTIFIED BY 'dbuser';
GRANT ALL PRIVILEGES ON test.* TO 'dbuser'@'%';
FLUSH PRIVILEGES;
EOF
```

이제 별도의 이미지 빌드 없이, 기존 이미지를 그대로 사용해도 이 DB(`10.0.2.33`)로 접속하게 됩니다.

