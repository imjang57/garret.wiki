# putty

CLI 로 putty 실행하면서 로그인하는 방법 :

```
putty.exe <username>@<hostname> -P <port> -pw <password>
putty.exe <hostname> -P <port> -l <username> -pw <password>
```

CLI 로 putty 실행하면서 저장되어 있는 Session 을 사용하는 방법 :

```
putty.exe -load <saved session name> -l <username> -pw <password>
```
