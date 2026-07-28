# 개발 워크스테이션 구축 미션

## 1. 프로젝트 개요

이 프로젝트는 개발 환경 구축의 기본 도구인 **터미널**, **Docker**, **Git/GitHub**를 직접 사용해보며 재현 가능한 개발 워크스테이션을 구성하는 것을 목표로 한다.

주요 목표는 다음과 같다.

- 리눅스/유닉스 계열 터미널 명령어 사용
- 파일 및 디렉토리 권한 이해
- Docker 설치 및 기본 명령어 실습
- Dockerfile 기반 커스텀 이미지 제작
- 포트 매핑을 통한 웹 서버 접속 확인
- 바인드 마운트와 Docker 볼륨을 통한 데이터 관리 검증
- Git 설정 및 GitHub 저장소 연동

---

## 2. 실행 환경

| 항목 | 내용 |
|---|---|
| OS | 예: macOS / Ubuntu / Windows WSL |
| 터미널 | 예: zsh / bash / Windows Terminal |
| Docker 실행 환경 | 예: OrbStack / Docker Desktop / Linux Docker Engine |
| Docker 버전 | 아래 명령 결과 참고 |
| Git 버전 | 아래 명령 결과 참고 |

### Docker 버전 확인

```bash
docker --version
```

실행 결과:

```bash
thinkover20221658@c3r3s3 my-workspace % docker --version
Docker version 28.5.2, build ecc6942
```

### Docker 데몬 동작 확인
#### 현재 실행 중인 도커 시스템의 전반적인 상태와 상세 정보를 확인하는 명령
- 컨테이너및이미지상태
- 시스템하드웨어정보
- 도커설정및환경정보

```bash
docker info
```

실행 결과:

```bash
thinkover20221658@c3r3s3 my-workspace % docker info
Client:
 Version:    28.5.2
 Context:    orbstack
 Debug Mode: false
 Plugins:
  buildx: Docker Buildx (Docker Inc.)
    Version:  v0.29.1
    Path:     /Users/thinkover20221658/.docker/cli-plugins/docker-buildx
  compose: Docker Compose (Docker Inc.)
    Version:  v2.40.3
    Path:     /Users/thinkover20221658/.docker/cli-plugins/docker-compose

Server:
 Containers: 0
  Running: 0
  Paused: 0
  Stopped: 0
 Images: 0
 Server Version: 28.5.2
 Storage Driver: overlay2
  Backing Filesystem: btrfs
  Supports d_type: true
  Using metacopy: false
  Native Overlay Diff: true
  userxattr: false
 Logging Driver: json-file
 Cgroup Driver: cgroupfs
 Cgroup Version: 2
 Plugins:
  Volume: local
  Network: bridge host ipvlan macvlan null overlay
  Log: awslogs fluentd gcplogs gelf journald json-file local splunk syslog
 CDI spec directories:
  /etc/cdi
  /var/run/cdi
 Swarm: inactive
 Runtimes: io.containerd.runc.v2 runc
 Default Runtime: runc
 Init Binary: docker-init
 containerd version: 1c4457e00facac03ce1d75f7b6777a7a851e5c41
 runc version: d842d7719497cc3b774fd71620278ac9e17710e0
 init version: de40ad0
 Security Options:
  seccomp
   Profile: builtin
  cgroupns
 Kernel Version: 6.17.8-orbstack-00308-g8f9c941121b1
 Operating System: OrbStack
 OSType: linux
 Architecture: x86_64
 CPUs: 6
 Total Memory: 15.67GiB
 Name: orbstack
 ID: d1fba65d-66ee-41f0-bd02-8802144915dd
 Docker Root Dir: /var/lib/docker
 Debug Mode: false
 Experimental: false
 Insecure Registries:
  ::1/128
  127.0.0.0/8
 Live Restore Enabled: false
 Product License: Community Engine
 Default Address Pools:
   Base: 192.168.97.0/24, Size: 24
   Base: 192.168.107.0/24, Size: 24
   Base: 192.168.117.0/24, Size: 24
   Base: 192.168.147.0/24, Size: 24
   Base: 192.168.148.0/24, Size: 24
   Base: 192.168.155.0/24, Size: 24
   Base: 192.168.156.0/24, Size: 24
   Base: 192.168.158.0/24, Size: 24
   Base: 192.168.163.0/24, Size: 24
   Base: 192.168.164.0/24, Size: 24
   Base: 192.168.165.0/24, Size: 24
   Base: 192.168.166.0/24, Size: 24
   Base: 192.168.167.0/24, Size: 24
   Base: 192.168.171.0/24, Size: 24
   Base: 192.168.172.0/24, Size: 24
   Base: 192.168.181.0/24, Size: 24
   Base: 192.168.183.0/24, Size: 24
   Base: 192.168.186.0/24, Size: 24
   Base: 192.168.207.0/24, Size: 24
   Base: 192.168.214.0/24, Size: 24
   Base: 192.168.215.0/24, Size: 24
   Base: 192.168.216.0/24, Size: 24
   Base: 192.168.223.0/24, Size: 24
   Base: 192.168.227.0/24, Size: 24
   Base: 192.168.228.0/24, Size: 24
   Base: 192.168.229.0/24, Size: 24
   Base: 192.168.237.0/24, Size: 24
   Base: 192.168.239.0/24, Size: 24
   Base: 192.168.242.0/24, Size: 24
   Base: 192.168.247.0/24, Size: 24
   Base: fd07:b51a:cc66:d000::/56, Size: 64

WARNING: DOCKER_INSECURE_NO_IPTABLES_RAW is set
```

### Git 버전 확인

```bash
git --version
```

실행 결과:

```bash
# TODO: 실제 출력 붙여넣기
```

---

## 3. 전체 진행 계획

### 1단계. GitHub 저장소 생성

- GitHub에서 새 Repository 생성
- 로컬 프로젝트 폴더 생성
- README.md, Dockerfile, app 디렉토리 구성
- GitHub 원격 저장소와 연결

### 2단계. 터미널 기본 명령어 실습

다음 작업을 터미널에서 수행하고 결과를 기록한다.

- 현재 위치 확인
- 파일 목록 확인
- 숨김 파일 확인
- 디렉토리 이동
- 파일/디렉토리 생성
- 복사
- 이동 또는 이름 변경
- 삭제
- 파일 내용 확인
- 빈 파일 생성

### 3단계. 파일 권한 실습

파일 1개와 디렉토리 1개에 대해 권한을 확인하고 변경한다.

- `ls -l`로 권한 확인
- `chmod`로 권한 변경
- 변경 전/후 비교
- `755`, `644` 권한의 의미 정리

### 4단계. Docker 설치 및 기본 점검

- `docker --version`
- `docker info`
- `docker images`
- `docker ps`
- `docker ps -a`

서울캠퍼스 환경에서는 Docker Desktop 대신 **OrbStack**을 실행한 뒤 동일하게 `docker` 명령어를 사용한다.

### 5단계. Docker 기본 컨테이너 실습

- `hello-world` 실행
- `ubuntu` 컨테이너 실행
- 컨테이너 내부 진입
- `ls`, `echo` 명령 실행
- 컨테이너 종료/유지 차이 관찰

### 6단계. Dockerfile 기반 웹 서버 이미지 제작

- NGINX 베이스 이미지 사용
- 정적 HTML 파일 추가
- Dockerfile 작성
- 이미지 빌드
- 컨테이너 실행

### 7단계. 포트 매핑 확인

- `-p <host_port>:<container_port>` 옵션 사용
- 브라우저 또는 `curl`로 접속 확인
- 접속 성공 화면을 스크린샷으로 저장

### 8단계. 바인드 마운트 검증

- 호스트의 `app/` 디렉토리를 컨테이너 내부와 연결
- 호스트 파일 수정
- 컨테이너 재빌드 없이 변경 사항 반영 확인

### 9단계. Docker 볼륨 영속성 검증

- Docker 볼륨 생성
- 컨테이너에 볼륨 연결
- 컨테이너 내부에서 파일 생성
- 컨테이너 삭제 후 새 컨테이너에서 데이터 유지 확인

### 10단계. Git/GitHub 연동

- Git 사용자 정보 설정
- 기본 브랜치 설정
- GitHub 저장소 연결
- VSCode에서 GitHub 로그인 및 연동 확인
- 민감정보 노출 여부 확인

---

## 4. 프로젝트 구조

```bash
.
├── README.md
├── Dockerfile
├── app
│   └── index.html
├── logs
│   └── terminal-log.md
└── screenshots
    ├── docker-web.png
    ├── bind-mount-before.png
    ├── bind-mount-after.png
    └── github-vscode-link.png
```

---

## 5. 수행 항목 체크리스트

| 구분 | 항목 | 완료 |
|---|---|---|
| 터미널 | 현재 위치 확인 | [ ] |
| 터미널 | 목록 확인 및 숨김 파일 확인 | [ ] |
| 터미널 | 이동, 생성, 복사, 이름 변경, 삭제 | [ ] |
| 터미널 | 파일 내용 확인, 빈 파일 생성 | [ ] |
| 권한 | 파일 권한 변경 실습 | [ ] |
| 권한 | 디렉토리 권한 변경 실습 | [ ] |
| Docker | Docker 버전 확인 | [ ] |
| Docker | Docker 데몬 확인 | [ ] |
| Docker | 이미지 목록 확인 | [ ] |
| Docker | 컨테이너 실행/중지/목록 확인 | [ ] |
| Docker | 로그 확인 | [ ] |
| Docker | 리소스 확인 | [ ] |
| Dockerfile | 커스텀 이미지 빌드 | [ ] |
| 포트 | 포트 매핑 접속 확인 | [ ] |
| 마운트 | 바인드 마운트 변경 반영 확인 | [ ] |
| 볼륨 | Docker 볼륨 영속성 확인 | [ ] |
| Git | Git 사용자 정보 설정 | [ ] |
| GitHub | GitHub 저장소 연동 | [ ] |
| 보안 | 민감정보 제거 확인 | [ ] |

---

## 6. 터미널 조작 로그

### 현재 위치 확인

```bash
pwd
```

실행 결과:

```bash
# TODO: 실제 출력 붙여넣기
```

---

### 목록 확인

```bash
ls
```

실행 결과:

```bash
# TODO: 실제 출력 붙여넣기
```

---

### 숨김 파일 포함 목록 확인

```bash
ls -la
```

실행 결과:

```bash
# TODO: 실제 출력 붙여넣기
```

---

### 디렉토리 생성 및 이동

```bash
mkdir workstation-mission
cd workstation-mission
pwd
```

실행 결과:

```bash
# TODO: 실제 출력 붙여넣기
```

---

### 파일 생성

```bash
touch sample.txt
ls -la
```

실행 결과:

```bash
# TODO: 실제 출력 붙여넣기
```

---

### 파일 내용 작성 및 확인

```bash
echo "Hello workstation mission" > sample.txt
cat sample.txt
```

실행 결과:

```bash
# TODO: 실제 출력 붙여넣기
```

---

### 파일 복사

```bash
cp sample.txt sample-copy.txt
ls -la
```

실행 결과:

```bash
# TODO: 실제 출력 붙여넣기
```

---

### 파일 이동 및 이름 변경

```bash
mv sample-copy.txt renamed-sample.txt
ls -la
```

실행 결과:

```bash
# TODO: 실제 출력 붙여넣기
```

---

### 파일 삭제

```bash
rm renamed-sample.txt
ls -la
```

실행 결과:

```bash
# TODO: 실제 출력 붙여넣기
```

---

## 7. 권한 실습

### 파일 권한 변경

변경 전:

```bash
ls -l sample.txt
```

실행 결과:

```bash
# TODO: 실제 출력 붙여넣기
```

권한 변경:

```bash
chmod 644 sample.txt
```

변경 후:

```bash
ls -l sample.txt
```

실행 결과:

```bash
# TODO: 실제 출력 붙여넣기
```

### 디렉토리 권한 변경

```bash
mkdir permission-test
ls -ld permission-test
```

실행 결과:

```bash
# TODO: 실제 출력 붙여넣기
```

권한 변경:

```bash
chmod 755 permission-test
ls -ld permission-test
```

실행 결과:

```bash
# TODO: 실제 출력 붙여넣기
```

### 권한 의미 정리

- `r`: read, 읽기 권한
- `w`: write, 쓰기 권한
- `x`: execute, 실행 권한

권한 숫자 의미:

| 숫자 | 의미 |
|---|---|
| 4 | 읽기 |
| 2 | 쓰기 |
| 1 | 실행 |

예시:

| 권한 | 의미 |
|---|---|
| 755 | 소유자: 읽기/쓰기/실행, 그룹: 읽기/실행, 기타: 읽기/실행 |
| 644 | 소유자: 읽기/쓰기, 그룹: 읽기, 기타: 읽기 |

---

## 8. Docker 설치 및 기본 점검

### Docker 버전

```bash
docker --version
```

실행 결과:

```bash
# TODO: 실제 출력 붙여넣기
```

### Docker 정보 확인

```bash
docker info
```

실행 결과:

```bash
# TODO: 실제 출력 붙여넣기
```

### 이미지 목록 확인

```bash
docker images
```

실행 결과:

```bash
# TODO: 실제 출력 붙여넣기
```

---

## 9. Docker 기본 운영 명령

### hello-world 실행

```bash
docker run hello-world
```

실행 결과:

```bash
# TODO: 실제 출력 붙여넣기
```

---

### Ubuntu 컨테이너 실행 및 내부 진입

```bash
docker run -it --name ubuntu-test ubuntu bash
```

컨테이너 내부에서 실행:

```bash
ls
echo "Hello from Ubuntu container"
exit
```

실행 결과:

```bash
# TODO: 실제 출력 붙여넣기
```

---

### 컨테이너 목록 확인

실행 중인 컨테이너 확인:

```bash
docker ps
```

실행 결과:

```bash
# TODO: 실제 출력 붙여넣기
```

전체 컨테이너 확인:

```bash
docker ps -a
```

실행 결과:

```bash
# TODO: 실제 출력 붙여넣기
```

---

### 로그 확인

```bash
docker logs ubuntu-test
```

실행 결과:

```bash
# TODO: 실제 출력 붙여넣기
```

---

### 리소스 확인

```bash
docker stats --no-stream
```

실행 결과:

```bash
# TODO: 실제 출력 붙여넣기
```

---

### attach와 exec 차이 정리

- `docker attach`: 실행 중인 컨테이너의 메인 프로세스에 직접 연결한다.
- `docker exec`: 실행 중인 컨테이너 안에서 새로운 명령을 실행한다.
- 일반적으로 컨테이너 내부에서 추가 명령을 실행할 때는 `exec`가 더 안전하고 자주 사용된다.

예시:

```bash
docker exec -it <container_name> bash
```

---

## 10. Dockerfile 기반 커스텀 웹 서버

### 선택한 베이스 이미지

이번 실습에서는 `nginx:alpine` 이미지를 베이스 이미지로 사용한다.

선택 이유:

- 가볍고 빠른 웹 서버 이미지
- 정적 HTML 파일을 쉽게 제공할 수 있음
- 포트 매핑 실습에 적합함

---

## 11. 웹 서버 소스코드

### app/index.html

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <title>Docker Workstation Mission</title>
</head>
<body>
  <h1>Hello Docker!</h1>
  <p>Dockerfile 기반 커스텀 NGINX 웹 서버입니다.</p>
</body>
</html>
```

---

## 12. Dockerfile

```Dockerfile
FROM nginx:alpine

COPY app/ /usr/share/nginx/html/

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=3s \
  CMD wget -qO- http://localhost/ || exit 1
```

### 커스텀 포인트

| 항목 | 목적 |
|---|---|
| `nginx:alpine` 사용 | 가벼운 웹 서버 환경 구성 |
| `COPY app/` | 내가 만든 정적 웹 페이지를 컨테이너에 포함 |
| `EXPOSE 80` | 컨테이너가 80번 포트를 사용함을 명시 |
| `HEALTHCHECK` | 컨테이너 내부 웹 서버 상태 확인 |

---

## 13. 이미지 빌드 및 컨테이너 실행

### 이미지 빌드

```bash
docker build -t workstation-web:1.0 .
```

실행 결과:

```bash
# TODO: 실제 출력 붙여넣기
```

---

### 컨테이너 실행

```bash
docker run -d --