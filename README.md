# 학습 노트

## 파일 구조



## 포트 정리하기 전 컴포즈 구조
### 아이디어 초안
![포트 정리하기 전 구조 초안](docs/images/port_initial_idea.png)
### 리터칭
![포트 정리하기 전 구조 리터칭](docs/images/port_retouching.png)


## 포트 정리 후 컴포즈 구조
![포트 정리 후 구조](docs/images/port_completed.png)

맥에서 거는 번호는 맥 번호, 컨테이너끼리는 서비스 이름과 컨테이너 번호
localhost는 명령을 실행하는 나 자신
compose는 연결을 설치하고 퇴장하고, 요청은 도커가 넘겨 준다

## 네트워크 격리 후 컴포즈 구조
![네트워크 격리 후 구조](docs/images/port_network.png)


## localhost의 의미
| curl을 치는 곳 | 서비스가 도는 곳 | 건물(호스트) 칸에 쓸 것 | 예시 |
|---|---|---|---|
| 맥 | 맥 | `localhost` (같은 건물) | `curl -i http://localhost:8079/health` |
| 맥 | EC2 | EC2의 공인 IP나 도메인 (다른 건물) | `curl -i http://<EC2 공인 IP>/health` |
| EC2 (SSH로 들어가서) | EC2 | `localhost` (같은 건물) | `curl -i http://localhost/health` |

> 기준: curl을 치는 기계와 서비스가 도는 기계가 같으면 `localhost`, 다르면 상대 기계의 IP·도메인.
> 서버에서는 `HTTP_PORT=80`이라 포트를 생략할 수 있다 (http 기본 포트).
