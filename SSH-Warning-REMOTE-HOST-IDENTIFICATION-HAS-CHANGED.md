SSH 접속 시 아래와 같은 메시지가 보이는 경우가 있다.

```
WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!
```

SSH 가 보안상의 이유로 Remote Host 의 Host Key 를 저장하는데, 어떤 이유(OS 재설치 등)로 Remote Host 의 Host Key 가 변경된 경우 발생할 수 있다.

아래와 같이 실행하면 기존의 Host Key 를 삭제하여 다시 접속가능해진다.

```
# ssh-keygen -R 192.168.10.5
# Host 192.168.10.5 found: line 3 type ECDSA
/root/.ssh/known_hosts updated.
Original contents retained as /root/.ssh/known_hosts.old
#
```
