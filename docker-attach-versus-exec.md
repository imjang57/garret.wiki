# docker attach versus exec

docker 명령어인 `attach` 와 `exec` 의 차이점:

- `docker attach` 는 컨테이너에서 실행 중인 프로세스의 `stdin`, `out` 을 연결하는 것
- `docker exec` 는 컨테이너 안에서 새로운 프로세스를 생성하는 것

[docker attach 명령 document](https://docs.docker.com/engine/reference/commandline/attach/)에 보면 다음과 같이 설명한다.:

> docker attach : Attach local standard input, output, and error streams to a running container

[docker exec 명령 document](https://docs.docker.com/engine/reference/commandline/exec/)에 보면 다음과 같이 설명한다.:

> docker exec : Run a command in a running container
