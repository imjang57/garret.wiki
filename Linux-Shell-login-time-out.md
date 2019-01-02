아래와 같은 메시지가 출력되면서 Shell 에서 로그아웃 되는 경우가 있다.

```
timed out waiting for input: auto-logout
```

Environment Variable TMOUT 에 Shell time out 값이 저장되어 있다. 아래 결과는 Shell time out 시간이 300초로 설정되어 있는 예제이다.

```
# echo $TMOUT
300
```

다음과 같이 실행하면 Shell timeout 이 비활성화 된다.

```
# export TMOUT=
# echo $TMOUT

# 
```