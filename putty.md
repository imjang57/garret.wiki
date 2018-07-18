# PuTTY

PuTTY is a free implementation of SSH and Telnet for Windows and Unix platforms, along with an `xterm` terminal emulator.

- web site : https://www.chiark.greenend.org.uk/~sgtatham/putty/

## putty CLI

CLI 로 putty 실행하면서 로그인하는 방법 :

```
putty.exe <username>@<hostname> -P <port> -pw <password>
putty.exe <hostname> -P <port> -l <username> -pw <password>
```

CLI 로 putty 실행하면서 저장되어 있는 Session 을 사용하는 방법 :

```
putty.exe -load <saved session name> -l <username> -pw <password>
```

## putty output log file

1. Run `PuTTY`
2. Go to `Configuration` > `Session` > `Logging` > `Session logging`
3. check `Printable output` and specify `Log file name` (ex : `C:\Users\imjang\workspace\putty-log\putty-&Y-&M-&D-&T-&H-&P.log`)
