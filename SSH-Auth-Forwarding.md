SSH Auth Forwarding :

```
localhost$ ssh -A ec2-user@[bastion IP] # bastion 접속
ec2-user@[bastionIP]$ ssh hadoop@[hadoop IP] # 다른 instance 접속
```

AWS 사용 시 bastion 인스턴스를 생성하여 SSH gateway 로 사용하는 경우 유용하다. SSH Auth Forwarding 을 사용하면 각 instance 에 공개키를 저장하지 않고 SSH 접속이 가능하다. 또한 bastion 의 접근 권한과 로그만 관리하면 되는 장점이 있다.
