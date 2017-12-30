# Docker stop 오래 걸리는 문제

[docker document - docker stop](https://docs.docker.com/engine/reference/commandline/stop/#options)에 보면 다음과 같이 설명한다.

> The main process inside the container will receive SIGTERM, and after a grace period, SIGKILL.

즉, `docker stop` 을 실행하면 `SIGTERM` 을 날리고 graceful period (default 10 second) 가 지나면 `SIGKILL` 을 날린다. `SIGTERM` 이나 `SIGKILL` 의 자세한 내용은 [POSIX SIGNAL](https://en.wikipedia.org/wiki/Signal_(IPC)#POSIX_signals)에 대해 검색해보자. 간단히 말하면 `SIGTERM` 은 Process 에 의해 interrupt 될 수 있는데 bash 는 이를 무시하도록 구현되어 있다. 때문에 bash 로 while 무한 루프를 돌리면 `SIGTERM` 이 무시되어서 `docker stop` 할 때 무조건 timeout(기본값 10초)만큼 기다렸다가 종료된다.

[moby project github](https://github.com/moby/moby)의 [docker stop issue](https://github.com/moby/moby/issues/3766)를 보면 잘 나와있는데 다음과 같이 언급되어 있다.

> bash not responding to the sigterm and thus always having the 10 second timeout.

참고로 Dockerfile 에서 CMD 나 ENTRYPOINT 를 추가할 때 문자열 형태로 하면 `bash -c` 를 이용하여 실행하는 형태가 되므로 bash 에 의해 실행되는 형태가 된다. 그러므로 json list 형태로 작성하는게 좋다. 만약 문자열 형태로 써야 한다면 `exec` 명령을 활용하자.

```
CMD echo I'm executed using sh! && \
    exec supervisord -n
```
