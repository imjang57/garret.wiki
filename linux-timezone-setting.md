Linux 에서 아래와 같이 UTC Timezone 시간으로 출력되는 경우가 있다.

```
$ date
Tue Nov 20 08:52:40 UTC 2018
```

아래와 같이 `/etc/localtime` 이 UTC 로 설정되어 있기 때문이다.

```
$ cat /etc/localtime
TZif2UTCTZif2UTC
UTC0
$ ls -al /etc/localtime
lrwxrwxrwx. 1 root root 25 Sep 30 20:02 /etc/localtime -> ../usr/share/zoneinfo/UTC
```

다음처럼 `/etc/localtime` 을 `Asia/Seoul` 로 변경하면 된다.

```
$ sudo ln -sf /usr/share/zoneinfo/Asia/Seoul /etc/localtime
$ ls -al /etc/localtime
lrwxrwxrwx. 1 root root 30 Nov 20 18:08 /etc/localtime -> /usr/share/zoneinfo/Asia/Seoul
$ date
Tue Nov 20 18:08:25 KST 2018
```
