# 개발 워크스테이션 구축 미션


## 1. 프로젝트 개요

이 프로젝트는 개발 환경 구축의 기본 도구인 **터미널**, **Docker**, **Git/GitHub**를 직접 사용해보며 재현 가능한 개발 워크스테이션을 구성하는 것을 목표로 한다.

주요 목표는 다음과 같다.

- 리눅스/유닉스 계열 터미널 명령어 사용
- 파일 및 디렉토리 권한 이해
- Docker 설치 및 기본 명령어 실습
- Dockerfile 기반 커스텀 이미지 제작
- 포트 매핑을 통한 웹 서버 접속 확인
- Docker 볼륨을 통한 데이터 관리 검증
- Git 설정 및 GitHub 저장소 연동


## 2. 실행 환경

| 항목 | 내용 |
|---|---|
| OS | macOS |
| 터미널 | zsh |
| Docker 실행 환경 | OrbStack |
| Docker 버전 | 9.4.0, build 9d7ad9f |
| Git 버전 | 2.53.0 |


## 3. 수행 항목 체크리스트
| 구분 | 항목 | 완료 |
|---|---|---|
| 터미널 조작 로그 | 현재 위치 확인 | [ x ] |
| 터미널 조작 로그 | 목록 확인 및 숨김 파일 확인 | [ x ] |
| 터미널 조작 로그 | 디렉토리 생성 및 디렉토리로 이동 | [ x ] |
| 터미널 조작 로그 | 파일 생성, 파일 내용 확인, 파일 이동, 파일 복사, 파일 이름 변경, 파일 삭제  | [ x ] |
| 권한 실습 및 증거 기록 | 파일 권한 변경 실습 | [ x ] |
| 권한 실습 및 증거 기록 | 디렉토리 권한 변경 실습 | [ x ] |
| Docker 설치 및 기본 점검 | Docker 버전 확인 | [ x ] |
| Docker 설치 및 기본 점검 | Docker 데몬 확인 | [ x ] |
| Docker 기본 운영 명령 수행 | 이미지 목록 확인 | [ x ] |
| Docker 기본 운영 명령 수행 | 컨테이너 실행/중지 목록 확인 | [ x ] |
| Docker 기본 운영 명령 수행 | 로그 확인 | [ x ] |
| Docker 기본 운영 명령 수행 | 리소스 확인 | [ x ] |
| Docker 컨테이너 실행 실습 | hello-world 실행 확인 | [ x ] |
| Docker 컨테이너 실행 실습 | ubuntu 컨테이너 실행 및 내부 진입 후 명령 확인 | [ x ] |
| Docker 컨테이너 실행 실습 | ubuntu 컨테이너 종료/유지(attach/exec등)의 차이를 확인 | [ x ] |
| Dockerfile 기반 커스텀 이미지 제작 | 커스텀 이미지 빌드 및 컨테이너 실행 | [ x ] |
| 포트 매핑 및 접속 증거 | 포트 매핑 접속 확인 | [ x ] |
| Docker 볼륨 영속성 검증 | Docker볼륨 생성및 컨테이너에 연결 | [ x ] |
| Docker 볼륨 영속성 검증 | 컨테이너 삭제 전/후로 데이터를 확인하여 데이터 유지됨을 증명 | [ x ] |
| Git설정 및 Github연동 | Git 사용자 정보/기본 브랜치 설정완료 git config --list결과 기록 | [ x ] |
| Git설정 및 Github연동 | Github로그인 및 저장소 연동 | [ x ] |


## 4. 터미널 조작 로그 

### 4.1 현재 위치 확인

```bash
pwd
```

실행 결과:

```bash
thinkover20221658@c4r1s6 my-workspace % pwd
/Users/thinkover20221658/Documents/my-workspace
```

---

### 4.2 목록 확인 및 숨김 파일 확인
#### 목록 확인
```bash
ls
```

실행 결과:

```bash
thinkover20221658@c4r1s6 my-workspace % ls
PLAN.md		README.md
```


#### 숨김 파일 확인

```bash
ls -la
```

실행 결과:

```bash
thinkover20221658@c4r1s6 my-workspace % ls -la
total 32
drwxr-xr-x   5 thinkover20221658  thinkover20221658   160 Jul 28 13:01 .
drwx------+  4 thinkover20221658  thinkover20221658   128 Jul 28 12:33 ..
drwxr-xr-x  12 thinkover20221658  thinkover20221658   384 Jul 28 12:33 .git
-rw-r--r--   1 thinkover20221658  thinkover20221658  2462 Jul 28 13:05 PLAN.md
-rw-r--r--   1 thinkover20221658  thinkover20221658  9076 Jul 28 15:15 README.md
```
### 4.3 디렉토리 생성 및 디렉토리로 이동
#### 디렉토리 생성

```bash
mkdir test1 test2
ls -al
```
실행 결과:
```bash
thinkover20221658@c4r1s6 my-workspace % mkdir test1 test2
thinkover20221658@c4r1s6 my-workspace % ls -al
total 32
drwxr-xr-x   7 thinkover20221658  thinkover20221658   224 Jul 28 15:19 .
drwx------+  4 thinkover20221658  thinkover20221658   128 Jul 28 12:33 ..
drwxr-xr-x  12 thinkover20221658  thinkover20221658   384 Jul 28 12:33 .git
-rw-r--r--   1 thinkover20221658  thinkover20221658  2462 Jul 28 13:05 PLAN.md
-rw-r--r--   1 thinkover20221658  thinkover20221658  9507 Jul 28 15:18 README.md
drwxr-xr-x   2 thinkover20221658  thinkover20221658    64 Jul 28 15:19 test1
drwxr-xr-x   2 thinkover20221658  thinkover20221658    64 Jul 28 15:19 test2
```
#### 디렉토리로 이동

```bash
cd test1
pwd
```
실행 결과:
```bash
thinkover20221658@c4r1s6 my-workspace % cd test1 
thinkover20221658@c4r1s6 test1 % pwd
/Users/thinkover20221658/Documents/my-workspace/test1
thinkover20221658@c4r1s6 test1 %
```

###  4.4 파일 생성, 파일 내용 확인, 파일 이동, 파일 복사, 파일 이름 변경, 파일 삭제
#### 파일 생성

```bash
ls -al
echo "Hello workstation mission" > sample.txt
ls -la
```
실행 결과:

```bash
thinkover20221658@c4r1s6 test1 % ls -al
total 0
drwxr-xr-x  2 thinkover20221658  thinkover20221658   64 Jul 28 15:19 .
drwxr-xr-x  7 thinkover20221658  thinkover20221658  224 Jul 28 15:19 ..
thinkover20221658@c4r1s6 test1 % echo "Hello workstation mission" > sample.txt
thinkover20221658@c4r1s6 test1 % ls -al
total 8
drwxr-xr-x  3 thinkover20221658  thinkover20221658   96 Jul 28 15:23 .
drwxr-xr-x  7 thinkover20221658  thinkover20221658  224 Jul 28 15:19 ..
-rw-r--r--  1 thinkover20221658  thinkover20221658   26 Jul 28 15:23 sample.txt
```

### 파일 내용 확인

```bash

cat sample.txt
```

실행 결과:

```bash
thinkover20221658@c4r1s6 test1 % cat sample.txt 
Hello workstation mission
```

### 파일 이동

```bash
mv sample.txt ../test2
ls 
cd ../test2
ls
```

실행 결과:

```bash
thinkover20221658@c4r1s6 test1 % mv sample.txt ../test2 
thinkover20221658@c4r1s6 test1 % ls
thinkover20221658@c4r1s6 test1 % cd ../test2 
thinkover20221658@c4r1s6 test2 % ls
sample.txt
```

### 파일 복사

```bash
cp sample.txt sample-copy.txt
ls -la
```

실행 결과:

```bash
thinkover20221658@c4r1s6 test2 % cp sample.txt sample-copy.txt
thinkover20221658@c4r1s6 test2 % ls -la
total 16
drwxr-xr-x  4 thinkover20221658  thinkover20221658  128 Jul 28 15:30 .
drwxr-xr-x  7 thinkover20221658  thinkover20221658  224 Jul 28 15:19 ..
-rw-r--r--  1 thinkover20221658  thinkover20221658   26 Jul 28 15:30 sample-copy.txt
-rw-r--r--  1 thinkover20221658  thinkover20221658   26 Jul 28 15:23 sample.txt
```


### 파일 이름 변경

```bash
mv sample-copy.txt renamed-sample.txt
ls -la
```

실행 결과:

```bash
thinkover20221658@c4r1s6 test2 % mv sample-copy.txt renamed-sample.txt
thinkover20221658@c4r1s6 test2 % ls -la
total 16
drwxr-xr-x  4 thinkover20221658  thinkover20221658  128 Jul 28 15:31 .
drwxr-xr-x  7 thinkover20221658  thinkover20221658  224 Jul 28 15:19 ..
-rw-r--r--  1 thinkover20221658  thinkover20221658   26 Jul 28 15:30 renamed-sample.txt
-rw-r--r--  1 thinkover20221658  thinkover20221658   26 Jul 28 15:23 sample.txt
```

### 파일 삭제

```bash
rm renamed-sample.txt
ls -la
```

실행 결과:

```bash
thinkover20221658@c4r1s6 test2 % rm renamed-sample.txt 
thinkover20221658@c4r1s6 test2 % ls -la
total 8
drwxr-xr-x  3 thinkover20221658  thinkover20221658   96 Jul 28 15:31 .
drwxr-xr-x  7 thinkover20221658  thinkover20221658  224 Jul 28 15:19 ..
-rw-r--r--  1 thinkover20221658  thinkover20221658   26 Jul 28 15:23 sample.txt
```


## 5 권한 실습 및 증거 기록
### 5.1 파일 권한 변경 실습
변경 전:

```bash
ls -l sample.txt
```

실행 결과:

```bash
thinkover20221658@c4r1s6 test2 % ls -l sample.txt 
-rw-r--r--  1 thinkover20221658  thinkover20221658  26 Jul 28 15:23 sample.txt
```

권한 변경:

```bash
chmod 755 sample.txt
```

변경 후:

```bash
ls -la sample.txt
```

실행 결과:

```bash
thinkover20221658@c4r1s6 test2 % ls -la sample.txt 
-rwxr-xr-x  1 thinkover20221658  thinkover20221658  26 Jul 28 15:23 sample.txt
```

### 5.2 디렉토리 권한 변경 실습
일단 상위디렉토리로 이동해서 권한 상태확인
```bash
cd ..
ls -al
```

실행 결과:

```bash
thinkover20221658@c4r1s6 test2 % cd ..
thinkover20221658@c4r1s6 my-workspace % ls -al
total 40
drwxr-xr-x   7 thinkover20221658  thinkover20221658    224 Jul 28 15:19 .
drwx------+  4 thinkover20221658  thinkover20221658    128 Jul 28 12:33 ..
drwxr-xr-x  12 thinkover20221658  thinkover20221658    384 Jul 28 12:33 .git
-rw-r--r--   1 thinkover20221658  thinkover20221658   2462 Jul 28 13:05 PLAN.md
-rw-r--r--   1 thinkover20221658  thinkover20221658  12362 Jul 28 15:36 README.md
drwxr-xr-x   2 thinkover20221658  thinkover20221658     64 Jul 28 15:26 test1
drwxr-xr-x   3 thinkover20221658  thinkover20221658     96 Jul 28 15:31 test2
```

권한 변경:

```bash
chmod 644 test2
ls -ld test
```

실행 결과:

```bash
thinkover20221658@c4r1s6 my-workspace % chmod 644 test2
thinkover20221658@c4r1s6 my-workspace % ls -ld test2
drw-r--r--  3 thinkover20221658  thinkover20221658  96 Jul 28 15:31 test2
```

### 5.3 권한 의미 정리
![alt text](image/image-1.png)
![alt text](image/image-2.png)
- `r`: read, 읽기 권한
- `w`: write, 쓰기 권한
- `x`: execute, 실행 권한
해당 권한이 있을 경우, 각각 r,w,x 로 표시하고, 권한이 없을 경우엔 대시(-)를 표시한다


#### 권한 숫자 의미:

| 숫자 | 의미 |
|---|---|
| 4 | 읽기 |
| 2 | 쓰기 |
| 1 | 실행 |

#### 숫자로 권한 주는 방법:
| 권한 | 의미 |
|---|---|
| 755 | 소유자(u): 읽기/쓰기/실행, 그룹(g): 읽기/실행, 기타(o): 읽기/실행 |
| 644 | 소유자(u): 읽기/쓰기, 그룹(g): 읽기, 기타(o): 읽기 |

#### 문자 권한 의미:
| 문자 | 의미 |
|---|---|
| u | user(소유자)의 권한 |
| g | Group의 권한 |
| o | Other의 권한 |
| a | 모든 사용자 권한 |

#### 기호 의미:
| 기호 | 의미 |
|---|---|
| + | 해당 권한을 추가 한다 |
| - | 해당 권한을 제거 한다 |
| = | 해당 권한을 설정한대로 변경 한다 |

#### 문자로 권한 주는 방법:
| 권한 | 의미 |
|---|---|
| g+w | 그룹(g): 쓰기 권한 추가 |
| o-x | 기타(o): 실행(x) 권한 제거 |
| u+rwx | 소유자(u): 읽기/쓰기/실행 권한 추가 |
| ugo+rw | 소유자(u)/그룹(g)/기타(o): 읽기/쓰기 권한 추가 |
| u+x,g+rw,o-r | 소유자(u):실행 권한 추가, 그룹(g):읽기/쓰기 권한 추가, 기타(o): 읽기 권한 제거 |

## 6. Docker 설치 및 기본 점검

### 6.1 Docker 버전 확인

```bash
docker --version
```

실행 결과:

```bash
thinkover20221658@c4r1s6 my-workspace % docker --version
Docker version 29.4.0, build 9d7ad9f
```

### 6.2 Docker 데몬 확인

```bash
docker info
```

실행 결과:

```bash
thinkover20221658@c4r1s6 my-workspace % docker info
Client:
 Version:    29.4.0
 Context:    orbstack
 Debug Mode: false
 Plugins:
  buildx: Docker Buildx (Docker Inc.)
    Version:  v0.33.0
    Path:     /Users/thinkover20221658/.docker/cli-plugins/docker-buildx
  compose: Docker Compose (Docker Inc.)
    Version:  v5.1.2
    Path:     /Users/thinkover20221658/.docker/cli-plugins/docker-compose

Server:
 Containers: 0
  Running: 0
  Paused: 0
  Stopped: 0
 Images: 0
 Server Version: 29.4.0
 Storage Driver: overlayfs
  driver-type: io.containerd.snapshotter.v1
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
 Runtimes: runc io.containerd.runc.v2
 Default Runtime: runc
 Init Binary: docker-init
 containerd version: 77c84241c7cbdd9b4eca2591793e3d4f4317c590
 runc version: c241c0bb5e60a8e8c1b2e53d4eca8d0068d8d57e
 init version: de40ad0
 Security Options:
  seccomp
   Profile: builtin
  cgroupns
 Kernel Version: 6.19.13-orbstack-gbd1dc07b8cf4
 Operating System: OrbStack
 OSType: linux
 Architecture: x86_64
 CPUs: 6
 Total Memory: 15.67GiB
 Name: orbstack
 ID: 63ba9e77-9dd3-4cd3-8726-cf0aa0b26a4d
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
 Firewall Backend: iptables

WARNING: DOCKER_INSECURE_NO_IPTABLES_RAW is set
```

## 7. Docker 기본 운영 명령 수행
### 7.1 이미지 목록 확인

```bash
docker images
```

실행 결과:

```bash
thinkover20221658@c4r1s6 my-workspace % docker images
                                                                                  
IMAGE                ID             DISK USAGE   CONTENT SIZE   EXTRA
hello-world:latest   c3cbe1cc1aa5       21.8kB         9.49kB    U   
```
### 7.2 컨테이너 실행/중지 목록 확인

```bash
docker ps
docker ps -a
```

실행 결과:

```bash
thinkover20221658@c4r1s6 my-workspace % docker ps    
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
thinkover20221658@c4r1s6 my-workspace % docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
thinkover20221658@c4r1s6 my-workspace % docker ps -a
CONTAINER ID   IMAGE         COMMAND    CREATED         STATUS                     PORTS     NAMES
99e86289b961   hello-world   "/hello"   5 minutes ago   Exited (0) 5 minutes ago             focused_hodgkin
```
### 7.3 로그 확인

```bash
docker logs 
```

실행 결과:

```bash
thinkover20221658@c4r1s6 my-workspace % docker logs
docker: 'docker logs' requires 1 argument

Usage:  docker logs [OPTIONS] CONTAINER

Run 'docker logs --help' for more information
thinkover20221658@c4r1s6 my-workspace % docker logs --help
Usage:  docker logs [OPTIONS] CONTAINER

Fetch the logs of a container

Aliases:
  docker container logs, docker logs

Options:
      --details        Show extra details provided to logs
  -f, --follow         Follow log output
      --since string   Show logs since timestamp (e.g. "2013-01-02T13:23:37Z") or relative (e.g. "42m" for 42 minutes)
  -n, --tail string    Number of lines to show from the end of the logs (default "all")
  -t, --timestamps     Show timestamps
      --until string   Show logs before a timestamp (e.g. "2013-01-02T13:23:37Z") or relative (e.g. "42m" for 42 minutes)
```
그냥 docker logs 만 수행하면 위와 같이 에러가 난다 결국  docker logs 컨테이너 가 지정되어야 하는데 현시점 실행되고 있는 컨테이너가 없으므로 계속해서 실행하는 이미지를 받아서 테스트 해야한다. 참고로 hello-world는 메세지만 뿌리고 종료하기때문에 테스트가 안된다.
```bash
thinkover20221658@c4r1s6 my-workspace % docker logs ubuntu-test
root@e05537d3889a:/# ls
bin  boot  dev  etc  home  lib  lib64  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var
root@e05537d3889a:/# echo "Hello from Ubuntu container"
Hello from Ubuntu container
root@e05537d3889a:/# exit
exit
root@e05537d3889a:/# history
    1  ls
    2  echo "Hello from Ubuntu container"
```
### 7.4 리소스 확인

```bash
docker stats
```

실행 결과:

```bash
CONTAINER ID   NAME          CPU %     MEM USAGE / LIMIT    MEM %     NET I/O         BLOCK I/O     PIDS
e05537d3889a   ubuntu-test   0.00%     1012KiB / 15.67GiB   0.01%     1.13kB / 126B   22.3MB / 0B   1
```

## 8. Docker 컨테이너 실행 실습

### 8.1 hello-world 실행 확인

```bash
docker run hello-world
```

실행 결과:

```bash
thinkover20221658@c4r1s6 my-workspace % docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
4f55086f7dd0: Pull complete 
d5e71e642bf5: Download complete 
Digest: sha256:c3cbe1cc1aa588a64951ac6286e0df7b27fe2e6324b1001c619bb358770c0178
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/

```

---

### 8.2 ubuntu 컨테이너 실행 및 내부 진입 후 명령 확인
1.옵션설명(-it,--name)
 -i(interactive):사용자의 키보드 입력을 컨테이너 내부로전달한다.
 -t(tty):컨테이너에 가상터미널(TTY)를 할당하는내용.
 --name ubuntu-test :  컨테이너 이름을 ubuntu-test 라고 붙여준다.
2.이미지이름(ubuntu)
 이미지 이름으로 Docker Hub라는 저장소에서 최신버전 우분투 이미지를 다운로드해옵니다. 내 컴퓨터에 ubuntu이미지가 없다면.
3.실행명령어(bash)
 컨테이너가 생성된 직후 컨테이너 안에서 실행할 프로그램

```bash
docker run -it --name ubuntu-test ubuntu bash
```

컨테이너 내부에서 실행:

```bash
ls
echo "Hello from Ubuntu container"
```

실행 결과:

```bash
thinkover20221658@c4r1s6 my-workspace % docker run -it --name ubuntu-test ubuntu bash
Unable to find image 'ubuntu:latest' locally
latest: Pulling from library/ubuntu
ed819469700f: Pull complete 
a3679419df18: Pull complete 
e16351a257e4: Download complete 
Digest: sha256:3131b4cc82a783df6c9df078f86e01819a13594b865c2cad47bd1bca2b7063bb
Status: Downloaded newer image for ubuntu:latest
root@e05537d3889a:/# ls
bin  boot  dev  etc  home  lib  lib64  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var
root@e05537d3889a:/# echo "Hello from Ubuntu container"
Hello from Ubuntu container
```

### 8.3 ubuntu 컨테이너 종료/유지(attach/exec등)의 차이를 확인

#### 컨테이너 종료 후 attach/exec
##### 컨테이너를 다시 실행하라는 에러가 발생함(이렇게 실행시켜주어야 함 docker start -ai ubuntu-test )
```bash
thinkover20221658@c4r1s6 my-workspace % docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
thinkover20221658@c4r1s6 my-workspace % docker ps -a
CONTAINER ID   IMAGE         COMMAND    CREATED          STATUS                      PORTS     NAMES
e05537d3889a   ubuntu        "bash"     25 minutes ago   Exited (0) 13 seconds ago             ubuntu-test
99e86289b961   hello-world   "/hello"   50 minutes ago   Exited (0) 49 minutes ago             focused_hodgkin
```
```bash
thinkover20221658@c4r1s6 my-workspace % docker attach ubuntu-test     
cannot attach to a stopped container, start it first
```
```bash
thinkover20221658@c4r1s6 my-workspace % docker exec -it ubuntu-test bash
Error response from daemon: container e05537d3889a4321af545dae249a7358f6f4ea13f57cccb38b1980df5ff3a4cf is not running
```

#### 컨테이너 유지 상태에서 attach/exec
##### attach와 exec 차이 정리

- `docker attach`: 원래 실행 중인 컨테이너의 메인 프로세스에 직접 연결한다.
                  (새로운터미널에서 키를 입력하면 기존 터미널도 동일한 내용이 동시에 입력되고 새로운 터미널에서 exit하면 기존 터미널도 종료됨)
- `docker exec`: 실행 중인 컨테이너 안에서 새로운 프로세스를 실행해서 접속한다.
                  (새로운터미널에서 키를 입력하면 기존 터미널에 영향을 미치지 않음, exit해도 컨테이너 계속돌아감, 이전 터미널 살아있음)
- 일반적으로 컨테이너 내부에서 추가 명령을 실행할 때는 `exec`가 더 안전하고 자주 사용된다.

예시:
```bash
thinkover20221658@c4r1s6 my-workspace % docker attach ubuntu-test
root@e05537d3889a:/# history
    1  ls
    2  echo "Hello from Ubuntu container"
```
```bash
thinkover20221658@c4r1s6 my-workspace % docker exec -it ubuntu-test bash 
root@e05537d3889a:/# history
    1  ls
    2  echo "Hello from Ubuntu container"
```

## 9. Dockerfile 기반 커스텀 이미지 제작
### 9.1 커스텀 이미지 빌드
#### 선택한 베이스 이미지

이번 실습에서는 `nginx:alpine` 이미지를 베이스 이미지로 사용한다.

선택 이유:
- 가볍고 빠른 웹 서버 이미지
- 정적 HTML 파일을 쉽게 제공할 수 있음
- 포트 매핑 실습에 적합함
#### Dockerfile 만들기
- FROM,EXPOSE,HEALTHCHECK,CMD 와 같은 키워드는 Dockerfile reference
https://docs.docker.com/reference/dockerfile/ 에 정의되어있습니다.
- 주석은 # 로 표시하는데 예를들어 명령뒤에 주석을 하는경우( FROM nginx:alpine #여기는주석으로인정안함 ) 주석으로 인식하지 않는 문제가 생깁니다. 그러므로 주석은 단독으로 사용해야합니다.
- 

```
# nginx:alpine 이미지를 기반으로 구성 한다는 의미
FROM nginx:alpine

# app폴더의 내용을 /usr/share/nginx/html/ 폴더에 복사하라
COPY app/ /usr/share/nginx/html/

# 이미지 메타데이터에 기록되며 실행될 컨테이너는 내부적으로 80포트를 사용한다는 메타데이터 입니다
EXPOSE 80

# HEALTHCHECK [옵션] CMD 검사할명령어 -> 컨테이너가 정상상태인지 Docker가 주기적으로 검사하도록 설정한다.
# HEALTHCHECK
#  옵션:
#    --interval=30s
#    --timeout=3s
#  상태 검사 명령:
#    wget -qO- http://localhost/ || exit 1
# 30초마다 http://localhost/ 로 접속해보는데 3초 안에 응답하지 않거나 wget이 실패하면 HEALTHCHECK 실패로 판단한다

HEALTHCHECK --interval=30s --timeout=3s CMD wget -qO- http://localhost/ || exit 1

# wget: 웹 서버에 접속하여 콘텐츠를 가져오는 도구입니다.
# -q (quiet): 실행 과정을 화면에 출력하지 않도록 조용히 실행합니다.
# O- (output to stdout): 가져온 데이터를 파일로 저장하지 않고 표준 출력으로 보냅니다.
# http://localhost/: 자기 자신(컨테이너 내부)의 웹 서버 주소로 접속을 시도합니다.
# || exit 1: 앞의 wget 명령이 실패하면(서버가 응답하지 않으면) 강제로 에러 코드(1)를 반환하며 종료합니다.
# A || B -> A가 실패하면 B를 실행하라
# A && B -> A가 성공하면 B를 실행하라
```
#### 웹 서버 소스코드
##### app/index.html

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



#### 커스텀 포인트

| 항목 | 목적 |
|---|---|
| `nginx:alpine` 사용 | 가벼운 웹 서버 환경 구성 |
| `COPY app/` | 내가 만든 정적 웹 페이지를 컨테이너에 포함 |
| `EXPOSE 80` | 컨테이너가 80번 포트를 사용함을 명시 |
| `HEALTHCHECK` | 컨테이너 내부 웹 서버 상태 확인 |
#### 이미지 빌드
docker build : Docker이미지를 빌드하는 명령
-t 이미지이름:태그 이미지이름:workstation-web, 태그:1.0 태그를 생략하면 기본적으로 latest가 붙어요
. 은 빌드 컨텍스트 경로입니다. 현재디렉토리에있는 Dockerfile을 사용하고 현재디렉토리에있는 파일들을 빌드에 사용하라. 그러므로 현재 디렉토리 구조는 아래와 같아요
my-workspace/
├── Dockerfile
└── app/
    └── index.html
```bash
docker build -t workstation-web:1.0 .
```

실행 결과:

```bash
thinkover20221658@c4r1s6 my-workspace % docker build -t workstation-web:1.0 .
[+] Building 7.9s (7/7) FINISHED                                                                                                            docker:orbstack
 => [internal] load build definition from Dockerfile                                                                                                   0.2s
 => => transferring dockerfile: 185B                                                                                                                   0.0s
 => [internal] load metadata for docker.io/library/nginx:alpine                                                                                        2.6s
 => [internal] load .dockerignore                                                                                                                      0.2s
 => => transferring context: 2B                                                                                                                        0.0s
 => [internal] load build context                                                                                                                      0.3s
 => => transferring context: 301B                                                                                                                      0.0s
 => [1/2] FROM docker.io/library/nginx:alpine@sha256:4a73073bd557c65b759505da037898b61f1be6cbcc3c2c3aeac22d2a470c1752                                  3.2s
 => => resolve docker.io/library/nginx:alpine@sha256:4a73073bd557c65b759505da037898b61f1be6cbcc3c2c3aeac22d2a470c1752                                  0.2s
 => => sha256:46519e7231d2eb5604df229beb44d59719a489eaa7aca52982535a010b07a9ed 20.31MB / 20.31MB                                                       0.5s
 => => sha256:390dc935348d8070e695fbaae2a4bb114fb9e69c59f628e7576036ee9d5244c9 1.40kB / 1.40kB                                                         0.4s
 => => sha256:d0008c891db48b5f526d914bce9e8d889fe1a9d1f08291ae03fe97f871726f38 1.21kB / 1.21kB                                                         0.6s
 => => sha256:46f977ee452f4399c208714afa034868d6056864f8a0cf3c643ab143dd802c80 404B / 404B                                                             0.6s
 => => sha256:62bec68d7c31c4c8a19d812d84da5f7748e54690c037979945b6c5b6c924b142 957B / 957B                                                             0.2s
 => => sha256:1223f016b4e4a2c21f7c49d4837fbfd47a9da6436b511690ca1e582fc2810d59 627B / 627B                                                             0.3s
 => => sha256:3cd534fe98c64d68a1f4f1c83abb8d5cba7ecfd7be88e592389929d12e6253da 1.89MB / 1.89MB                                                         0.3s
 => => sha256:55afa1ecc21d2bb5e5045f32dafee56272ffd89860bac26f6c32123439af26a4 3.85MB / 3.85MB                                                         0.3s
 => => extracting sha256:55afa1ecc21d2bb5e5045f32dafee56272ffd89860bac26f6c32123439af26a4                                                              0.2s
 => => extracting sha256:3cd534fe98c64d68a1f4f1c83abb8d5cba7ecfd7be88e592389929d12e6253da                                                              0.1s
 => => extracting sha256:1223f016b4e4a2c21f7c49d4837fbfd47a9da6436b511690ca1e582fc2810d59                                                              0.1s
 => => extracting sha256:62bec68d7c31c4c8a19d812d84da5f7748e54690c037979945b6c5b6c924b142                                                              0.1s
 => => extracting sha256:46f977ee452f4399c208714afa034868d6056864f8a0cf3c643ab143dd802c80                                                              0.1s
 => => extracting sha256:d0008c891db48b5f526d914bce9e8d889fe1a9d1f08291ae03fe97f871726f38                                                              0.1s
 => => extracting sha256:390dc935348d8070e695fbaae2a4bb114fb9e69c59f628e7576036ee9d5244c9                                                              0.1s
 => => extracting sha256:46519e7231d2eb5604df229beb44d59719a489eaa7aca52982535a010b07a9ed                                                              0.4s
 => [2/2] COPY app/ /usr/share/nginx/html/                                                                                                             0.2s
 => exporting to image                                                                                                                                 0.9s
 => => exporting layers                                                                                                                                0.4s
 => => exporting manifest sha256:c2da67acfd946aabb0de413d27b50807f8188022aaa458ef37fec99e0161265a                                                      0.0s
 => => exporting config sha256:e772a87d4aec531e56fc07671113ec349a8a28edf1afe42918e0ca077cf25082                                                        0.1s
 => => exporting attestation manifest sha256:51c27040f2ce8cd22e9b2b77bcde8aa4d310efffb19ea4f8dd4f2bc4a43a2b50                                          0.1s
 => => exporting manifest list sha256:27b49d0cc51252d7253dd23c4d333cbac0fdeea8cb15e6e826508be439916b67                                                 0.0s
 => => naming to docker.io/library/workstation-web:1.0                                                                                                 0.0s
 => => unpacking to docker.io/library/workstation-web:1.0
```
```bash
thinkover20221658@c4r1s6 my-workspace % docker images
IMAGE                 ID             DISK USAGE   CONTENT SIZE   EXTRA
hello-world:latest    c3cbe1cc1aa5       21.8kB         9.49kB    U   
ubuntu:latest         3131b4cc82a7        159MB         45.3MB    U   
workstation-web:1.0   27b49d0cc512       93.9MB         26.1MB   
```

### 9.2 컨테이너 실행
### 컨테이너 실행
-d container를 백그라운드에서 실행시키는 옵션(-d: detached mode)
EXPOSE 80 만으로 브라우저에서 바로접속할수없습니다 실행할때 -p 옵션으로 연결해야합니다.
-p 8080:80 --> (host)내컴퓨터의 8080포트 를 컨테이너의 80포트로 연결하라는 의미입니다
```bash
docker run -d --name ws-web -p 8080:80 workstation-web:1.0
```
```bash
thinkover20221658@c4r1s6 my-workspace % docker run -d --name ws-web -p 8080:80 workstation-web:1.0
10825ae93b15bc1cd48ffb253df74777fa0768ae829ddc76ea2a57e7255838ea
thinkover20221658@c4r1s6 my-workspace % docker ps
CONTAINER ID   IMAGE                 COMMAND                  CREATED         STATUS                            PORTS                                     NAMES
10825ae93b15   workstation-web:1.0   "/docker-entrypoint.…"   9 seconds ago   Up 8 seconds (health: starting)   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   ws-web
```

## 10. 포트 매핑 및 접속 증거
### 포트 매핑 접속 확인
80 포트로 접근하면 서버접속에 실패한다.
```bash
thinkover20221658@c4r1s6 my-workspace % curl http://localhost:80
curl: (7) Failed to connect to localhost port 80 after 0 ms: Couldn't connect to server
```
8080 포트로 접근해야지 정상적인 웹페이지가 나타난다
```bash
thinkover20221658@c4r1s6 my-workspace % curl http://localhost:8080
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
![alt text](image/image-3.png)
## 11. Docker 볼륨 영속성 검증
### 11.1 Docker 볼륨 생성 및 컨테이너에 연결
#### 볼륨 생성 및 확인
```bash
thinkover20221658@c4r1s6 my-workspace % docker volume create ws-web-volume
ws-web-volume
thinkover20221658@c4r1s6 my-workspace % docker volume ls
DRIVER    VOLUME NAME
local     ws-web-volume
```
#### 현재실행중인 컨테이너 중지
```bash
thinkover20221658@c4r1s6 my-workspace % docker stop ws-web
ws-web
thinkover20221658@c4r1s6 my-workspace % docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```
#### 기존 컨테이너 삭제
```bash
thinkover20221658@c4r1s6 my-workspace % docker ps -a
CONTAINER ID   IMAGE                 COMMAND                  CREATED          STATUS                          PORTS     NAMES
10825ae93b15   workstation-web:1.0   "/docker-entrypoint.…"   25 minutes ago   Exited (0) About a minute ago             ws-web
e05537d3889a   ubuntu                "bash"                   2 hours ago      Exited (0) 2 hours ago                    ubuntu-test
99e86289b961   hello-world           "/hello"                 3 hours ago      Exited (0) 3 hours ago                    focused_hodgkin
thinkover20221658@c4r1s6 my-workspace % docker rm ws-web
ws-web
thinkover20221658@c4r1s6 my-workspace % docker ps -a
CONTAINER ID   IMAGE         COMMAND    CREATED       STATUS                   PORTS     NAMES
e05537d3889a   ubuntu        "bash"     2 hours ago   Exited (0) 2 hours ago             ubuntu-test
99e86289b961   hello-world   "/hello"   3 hours ago   Exited (0) 3 hours ago             focused_hodgkin
```
#### 볼륨을 연결해서 다시실행
nginx의 기본 웹 루트 경로는 보통 /usr/share/nginx/html 입니다.
-v 볼륨이름:컨테이너안의경로
ws-web-volume 이라는 Docker 볼륨을 컨테이너 내부의 /usr/share/nginx/html 경로에 연결한다
```bash
docker run -d --name ws-web -p 8080:80 -v ws-web-volume:/usr/share/nginx/html workstation-web:1.0
```
#### 볼륨상세확인
```bash
thinkover20221658@c4r1s6 my-workspace % docker volume inspect ws-web-volume
[
    {
        "CreatedAt": "2026-07-28T19:46:21+09:00",
        "Driver": "local",
        "Labels": null,
        "Mountpoint": "/var/lib/docker/volumes/ws-web-volume/_data",
        "Name": "ws-web-volume",
        "Options": null,
        "Scope": "local"
    }
]

```
#### 컨테이너에 볼륨이 연결되었는지 확인
```bash
thinkover20221658@c4r1s6 my-workspace % docker inspect ws-web
[
    {
        "Id": "a6851a22d1b22b80d3f47256efb272fdc92b29b245142861909fce82d824cd37",
        "Created": "2026-07-28T10:54:00.07570133Z",
        "Path": "/docker-entrypoint.sh",
        "Args": [
            "nginx",
            "-g",
            "daemon off;"
        ],
        "State": {
            "Status": "running",
            "Running": true,
            "Paused": false,
            "Restarting": false,
            "OOMKilled": false,
            "Dead": false,
            "Pid": 1681,
            "ExitCode": 0,
            "Error": "",
            "StartedAt": "2026-07-28T10:54:00.306561282Z",
            "FinishedAt": "0001-01-01T00:00:00Z",
            "Health": {
                "Status": "healthy",
                "FailingStreak": 0,
                "Log": [
                    {
                        "Start": "2026-07-28T19:57:00.798736896+09:00",
                        "End": "2026-07-28T19:57:00.868297495+09:00",
                        "ExitCode": 0,
                        "Output": "<!DOCTYPE html>\n<html lang=\"ko\">\n<head>\n  <meta charset=\"UTF-8\" />\n  <title>Docker Workstation Mission</title>\n</head>\n<body>\n  <h1>Hello Docker!</h1>\n  <p>Dockerfile 기반 커스텀 NGINX 웹 서버입니다.</p>\n</body>\n</html>\n"
                    },
                    {
                        "Start": "2026-07-28T19:57:30.871385972+09:00",
                        "End": "2026-07-28T19:57:30.903013987+09:00",
                        "ExitCode": 0,
                        "Output": "<!DOCTYPE html>\n<html lang=\"ko\">\n<head>\n  <meta charset=\"UTF-8\" />\n  <title>Docker Workstation Mission</title>\n</head>\n<body>\n  <h1>Hello Docker!</h1>\n  <p>Dockerfile 기반 커스텀 NGINX 웹 서버입니다.</p>\n</body>\n</html>\n"
                    },
                    {
                        "Start": "2026-07-28T19:58:00.90492699+09:00",
                        "End": "2026-07-28T19:58:00.958463383+09:00",
                        "ExitCode": 0,
                        "Output": "<!DOCTYPE html>\n<html lang=\"ko\">\n<head>\n  <meta charset=\"UTF-8\" />\n  <title>Docker Workstation Mission</title>\n</head>\n<body>\n  <h1>Hello Docker!</h1>\n  <p>Dockerfile 기반 커스텀 NGINX 웹 서버입니다.</p>\n</body>\n</html>\n"
                    },
                    {
                        "Start": "2026-07-28T19:58:30.960412132+09:00",
                        "End": "2026-07-28T19:58:31.037701058+09:00",
                        "ExitCode": 0,
                        "Output": "<!DOCTYPE html>\n<html lang=\"ko\">\n<head>\n  <meta charset=\"UTF-8\" />\n  <title>Docker Workstation Mission</title>\n</head>\n<body>\n  <h1>Hello Docker!</h1>\n  <p>Dockerfile 기반 커스텀 NGINX 웹 서버입니다.</p>\n</body>\n</html>\n"
                    },
                    {
                        "Start": "2026-07-28T19:59:01.040193517+09:00",
                        "End": "2026-07-28T19:59:01.072761193+09:00",
                        "ExitCode": 0,
                        "Output": "<!DOCTYPE html>\n<html lang=\"ko\">\n<head>\n  <meta charset=\"UTF-8\" />\n  <title>Docker Workstation Mission</title>\n</head>\n<body>\n  <h1>Hello Docker!</h1>\n  <p>Dockerfile 기반 커스텀 NGINX 웹 서버입니다.</p>\n</body>\n</html>\n"
                    }
                ]
            }
        },
        "Image": "sha256:27b49d0cc51252d7253dd23c4d333cbac0fdeea8cb15e6e826508be439916b67",
        "ResolvConfPath": "/var/lib/docker/containers/a6851a22d1b22b80d3f47256efb272fdc92b29b245142861909fce82d824cd37/resolv.conf",
        "HostnamePath": "/var/lib/docker/containers/a6851a22d1b22b80d3f47256efb272fdc92b29b245142861909fce82d824cd37/hostname",
        "HostsPath": "/var/lib/docker/containers/a6851a22d1b22b80d3f47256efb272fdc92b29b245142861909fce82d824cd37/hosts",
        "LogPath": "/var/lib/docker/containers/a6851a22d1b22b80d3f47256efb272fdc92b29b245142861909fce82d824cd37/a6851a22d1b22b80d3f47256efb272fdc92b29b245142861909fce82d824cd37-json.log",
        "Name": "/ws-web",
        "RestartCount": 0,
        "Driver": "overlayfs",
        "Platform": "linux",
        "MountLabel": "",
        "ProcessLabel": "",
        "AppArmorProfile": "",
        "ExecIDs": null,
        "HostConfig": {
            "Binds": [
                "ws-web-volume:/usr/share/nginx/html"
            ],
            "ContainerIDFile": "",
            "LogConfig": {
                "Type": "json-file",
                "Config": {
                    "max-file": "5",
                    "max-size": "20m"
                }
            },
            "NetworkMode": "bridge",
            "PortBindings": {
                "80/tcp": [
                    {
                        "HostIp": "",
                        "HostPort": "8080"
                    }
                ]
            },
            "RestartPolicy": {
                "Name": "no",
                "MaximumRetryCount": 0
            },
            "AutoRemove": false,
            "VolumeDriver": "",
            "VolumesFrom": null,
            "ConsoleSize": [
                32,
                186
            ],
            "CapAdd": null,
            "CapDrop": null,
            "CgroupnsMode": "private",
            "Dns": null,
            "DnsOptions": [],
            "DnsSearch": [],
            "ExtraHosts": null,
            "GroupAdd": null,
            "IpcMode": "private",
            "Cgroup": "",
            "Links": null,
            "OomScoreAdj": 0,
            "PidMode": "",
            "Privileged": false,
            "PublishAllPorts": false,
            "ReadonlyRootfs": false,
            "SecurityOpt": null,
            "UTSMode": "",
            "UsernsMode": "",
            "ShmSize": 8414822400,
            "Runtime": "runc",
            "Isolation": "",
            "CpuShares": 0,
            "Memory": 0,
            "NanoCpus": 0,
            "CgroupParent": "",
            "BlkioWeight": 0,
            "BlkioWeightDevice": [],
            "BlkioDeviceReadBps": [],
            "BlkioDeviceWriteBps": [],
            "BlkioDeviceReadIOps": [],
            "BlkioDeviceWriteIOps": [],
            "CpuPeriod": 0,
            "CpuQuota": 0,
            "CpuRealtimePeriod": 0,
            "CpuRealtimeRuntime": 0,
            "CpusetCpus": "",
            "CpusetMems": "",
            "Devices": [],
            "DeviceCgroupRules": null,
            "DeviceRequests": null,
            "MemoryReservation": 0,
            "MemorySwap": 0,
            "MemorySwappiness": null,
            "OomKillDisable": null,
            "PidsLimit": null,
            "Ulimits": [],
            "CpuCount": 0,
            "CpuPercent": 0,
            "IOMaximumIOps": 0,
            "IOMaximumBandwidth": 0,
            "MaskedPaths": [
                "/proc/acpi",
                "/proc/asound",
                "/proc/interrupts",
                "/proc/kcore",
                "/proc/keys",
                "/proc/latency_stats",
                "/proc/sched_debug",
                "/proc/scsi",
                "/proc/timer_list",
                "/proc/timer_stats",
                "/sys/devices/virtual/powercap",
                "/sys/firmware"
            ],
            "ReadonlyPaths": [
                "/proc/bus",
                "/proc/fs",
                "/proc/irq",
                "/proc/sys",
                "/proc/sysrq-trigger"
            ]
        },
        "Storage": {
            "RootFS": {
                "Snapshot": {
                    "Name": "overlayfs"
                }
            }
        },
        "Mounts": [
            {
                "Type": "volume",
                "Name": "ws-web-volume",
                "Source": "/var/lib/docker/volumes/ws-web-volume/_data",
                "Destination": "/usr/share/nginx/html",
                "Driver": "local",
                "Mode": "z",
                "RW": true,
                "Propagation": ""
            }
        ],
        "Config": {
            "Hostname": "a6851a22d1b2",
            "Domainname": "",
            "User": "",
            "AttachStdin": false,
            "AttachStdout": false,
            "AttachStderr": false,
            "ExposedPorts": {
                "80/tcp": {}
            },
            "Tty": false,
            "OpenStdin": false,
            "StdinOnce": false,
            "Env": [
                "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
                "NGINX_VERSION=1.31.3",
                "PKG_RELEASE=1",
                "DYNPKG_RELEASE=1",
                "NJS_VERSION=1.0.0",
                "NJS_RELEASE=1",
                "ACME_VERSION=0.4.1"
            ],
            "Cmd": [
                "nginx",
                "-g",
                "daemon off;"
            ],
            "Healthcheck": {
                "Test": [
                    "CMD-SHELL",
                    "wget -qO- http://localhost/ || exit 1"
                ],
                "Interval": 30000000000,
                "Timeout": 3000000000
            },
            "Image": "workstation-web:1.0",
            "Volumes": null,
            "WorkingDir": "/",
            "Entrypoint": [
                "/docker-entrypoint.sh"
            ],
            "Labels": {
                "maintainer": "NGINX Docker Maintainers <docker-maint@nginx.com>"
            },
            "StopSignal": "SIGQUIT"
        },
        "NetworkSettings": {
            "SandboxID": "05b8d66354f3eb573963677efda3b67fb87ad320329f902ec78580f4acc74a6d",
            "SandboxKey": "/var/run/docker/netns/05b8d66354f3",
            "Ports": {
                "80/tcp": [
                    {
                        "HostIp": "0.0.0.0",
                        "HostPort": "8080"
                    },
                    {
                        "HostIp": "::",
                        "HostPort": "8080"
                    }
                ]
            },
            "Networks": {
                "bridge": {
                    "IPAMConfig": null,
                    "Links": null,
                    "Aliases": null,
                    "DriverOpts": null,
                    "GwPriority": 0,
                    "NetworkID": "ed134a18140063c5069292d8b217ba5e6d56ca98e38f1e4708b569edf6a9605b",
                    "EndpointID": "1a6ad054e62c3d2366b6dab4b514ed7996ee8fea240f2e17fc7412aa6177f963",
                    "Gateway": "192.168.215.1",
                    "IPAddress": "192.168.215.2",
                    "MacAddress": "de:83:08:05:f4:42",
                    "IPPrefixLen": 24,
                    "IPv6Gateway": "",
                    "GlobalIPv6Address": "",
                    "GlobalIPv6PrefixLen": 0,
                    "DNSNames": null
                }
            }
        },
        "ImageManifestDescriptor": {
            "mediaType": "application/vnd.oci.image.manifest.v1+json",
            "digest": "sha256:c2da67acfd946aabb0de413d27b50807f8188022aaa458ef37fec99e0161265a",
            "size": 1997,
            "platform": {
                "architecture": "amd64",
                "os": "linux"
            }
        }
    }
]
```
### 11.2 컨테이너 삭제 전/후로 데이터를 확인하여 데이터 유지됨을 증명
#### 실행되고있는 ws-web 컨테이너에 접근해서 docker volume이 연결된 /usr/share/nginx/html/ 폴더의 index.html 내용을 수정한다
실행되고있던 컨테이너에 별도의 sh 프로세서를 실행시키면서 접근함
```bash
thinkover20221658@c4r4s1 my-workspace % docker exec -it ws-web sh
```
ws-web-volume 이 맵핑된 폴더(/usr/share/nginx/html/)로 이동하여 index.html 이 존재하는지 확인함
```bash
/ # cd /usr/share/nginx/html/
/usr/share/nginx/html # ls -al
total 8
drwxr-xr-x    1 root     root            36 Jul 29 06:16 .
drwxr-xr-x    1 root     root             8 Jul 15 23:31 ..
-rw-r--r--    1 root     root           497 Jul 15 16:53 50x.html
-rw-r--r--    1 root     root           231 Jul 29 05:47 index.html
```
index.html 의 내용을 수정
```bash
/usr/share/nginx/html # vi index.html 
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <title>Docker Workstation Mission</title>
</head>
<body>
  <h1>Hello Docker!</h1>
  <p>Dockerfile ...... ......... NGINX ... ................</p>
</body>
</html>
```
위의 내용을 아래의 내용으로 변경
```bash
/usr/share/nginx/html # vi index.html 
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <title>Docker Workstation Mission</title>
</head>
<body>
  <h1>Hello Docker! Saved</h1>
  <p>Dockerfile ...... ......... NGINX ... ................</p>
</body>
</html>
```
위에서 Hello Docker! 를 Hello Docker! Saved 로 변경 후 exit로 컨테이너를 빠저나옴
```bash
/usr/share/nginx/html # exit
exit
```
빠저나온 후에 http://localhost:8080 에 접속해 보면 내용이 Saved로 변경된것을 확인할수있다.
![alt text](image/image-4.png)
#### 실행되고있는 ws-web 컨테이너를 중지시키고 ws-web 컨테이너를 삭제한다
```bash
thinkover20221658@c4r4s1 my-workspace % docker ps
CONTAINER ID   IMAGE                 COMMAND                   CREATED          STATUS                    PORTS                                     NAMES
dda3af27fc26   workstation-web:1.0   "/docker-entrypoint.…"   36 minutes ago   Up 36 minutes (healthy)   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   ws-web
thinkover20221658@c4r4s1 my-workspace % docker stop ws-web
ws-web
thinkover20221658@c4r4s1 my-workspace % docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
thinkover20221658@c4r4s1 my-workspace % 
```
ws-web 컨테이너 삭제
```bash
thinkover20221658@c4r4s1 my-workspace % docker rm ws-web
ws-web
thinkover20221658@c4r4s1 my-workspace % docker ps -a
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```
#### ws-web2 컨테이너를 workstation-web:1.0 이미지를 사용하여 새롭게 생성하면서 이전에 사용했던 ws-web-volume 을 새로운 컨테이너에 연결한다
```bash
thinkover20221658@c4r4s1 my-workspace % docker run -d --name ws-web2 -p 8080:80 -v ws-web-volume:/usr/share/nginx/html workstation-web:1.0
2cf3a2f57bd2386dc501c55b123a4ea5d21e447ae0face921a04e0a7f8ec07c3
```
#### 실행되고있는 ws-web2 컨테이너에 접근해서 index.html 이 이전에 수정했던 내용으로 되어있는지 확인한다.
```bash
thinkover20221658@c4r4s1 my-workspace % docker exec -it ws-web2 sh
/ # cat /usr/share/nginx/html/index.html 
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <title>Docker Workstation Mission</title>
</head>
<body>
  <h1>Hello Docker! Saved</h1>
  <p>Dockerfile 기반 커스텀 NGINX 웹 서버입니다.</p>
</body>
</html>
```
#### Docker volume의 주 사용목적은 컨테이너를 삭제해도 서비스에서 사용하고 보존해야할 데이터가 있는경우
    DB데이터 저장, 사용자가 업로드한 파일저장, 여러컨테이너가 같은 데이터를 공유해야할때 volume데이터를 연결해서 사용함

## 12. Git설정 및 Github연동
### 12.1 Git 사용자 정보/기본 브랜치 설정완료 git config --list결과 기록
#### Git 사용자 정보 설정
```bash
thinkover20221658@c4r4s1 my-workspace % git config --global user.name "aha645"
thinkover20221658@c4r4s1 my-workspace % git config --global user.email "likylove@naver.com"
```
#### Git기본 브랜치를 main으로 설정하고 git config --list 결과 출력
```bash
thinkover20221658@c4r4s1 my-workspace % git config --global init.defaultBranch main
thinkover20221658@c4r4s1 my-workspace % git config --list
credential.helper=osxkeychain
user.name=aha645
user.email=likylove@naver.com
init.defaultbranch=main
core.repositoryformatversion=0
core.filemode=true
core.bare=false
core.logallrefupdates=true
core.ignorecase=true
core.precomposeunicode=true
remote.origin.url=https://github.com/aha645/my-workspace.git
remote.origin.fetch=+refs/heads/*:refs/remotes/origin/*
branch.main.remote=origin
branch.main.merge=refs/heads/main
branch.main.vscode-merge-base=origin/main
thinkover20221658@c4r4s1 my-workspace % 
```
### 12.2 Github로그인 및 저장소 연동
#### 현재폴더를 git 저장소로 초기화
```bash
git init
```
```bash
thinkover20221658@c4r4s1 my-workspace % git init
/Users/thinkover20221658/Mission/my-workspace/.git/ 안의 기존 깃 저장소를 다시 초기화했습니다
```
#### 폴더 안의 모든 파일을 장바구니(Staging Area)에 담기
```bash
git add .
```
```bash
thinkover20221658@c4r4s1 my-workspace % git add .
thinkover20221658@c4r4s1 my-workspace % git status
현재 브랜치 main
브랜치가 'origin/main'에 맞게 업데이트된 상태입니다.

커밋할 변경 사항:
  (use "git restore --staged <file>..." to unstage)
	수정함:        README.md
	새 파일:       image/image-3.png
	새 파일:       image/image-4.png
```
#### "수정내용 커밋"이라는 메시지와 함께 내 컴퓨터에 저장
```bash
git commit -m "수정내용 커밋"
```
```bash
thinkover20221658@c4r4s1 my-workspace % git commit -m "수정내용커밋"
[main 5d775c1] 수정내용커밋
 3 files changed, 151 insertions(+), 12 deletions(-)
 create mode 100644 image/image-3.png
 create mode 100644 image/image-4.png
```
#### 내 컴퓨터와 GitHub 저장소를 연결
```bash
git remote add origin https://github.com/aha645/my-workspace.git
```
#### Github의 내용을 먼저 가져오기
```bash
git pull origin main
```
```bash
thinkover20221658@c4r4s1 my-workspace % git pull origin main
https://github.com/aha645/my-workspace URL에서
 * branch            main       -> FETCH_HEAD
이미 업데이트 상태입니다.
```
#### 내컴퓨터의 main브랜치 내용을 origin(Github)의 main브랜치로 보냅니다.
```bash
thinkover20221658@c4r4s1 my-workspace % git push -u origin main
오브젝트 나열하는 중: 5, 완료.
오브젝트 개수 세는 중: 100% (5/5), 완료.
Delta compression using up to 6 threads
오브젝트 압축하는 중: 100% (3/3), 완료.
오브젝트 쓰는 중: 100% (3/3), 280 bytes | 280.00 KiB/s, 완료.
Total 3 (delta 2), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (2/2), completed with 2 local objects.
To https://github.com/aha645/my-workspace.git
   ebaa471..83afff8  main -> main
branch 'main' set up to track 'origin/main'.
```
github사이트에서 확인
![alt text](image/image-5.png)