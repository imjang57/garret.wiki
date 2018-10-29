# Change active Resource Manager

Active Resource Manager 변경하는 방법

Check Resource Manager State :

```
> yarn rmadmin -getServiceState rm1
active
> yarn rmadmin -getServiceState rm2
standby
```

Change Active Resource Manager :

```
> yarn rmadmin -transitionToStandby --forcemanual rm1
> yarn rmadmin -transitionToActive --forcemanual rm2
```

Automatic failover 가 enabled 상태면 `--forcemanual` 옵션을 추가해야 한다. 그리고 split-brain scenario 가 발생할 수 있으니 조심하라는 메시지가 출력된다.

# Reference

* https://hadoop.apache.org/docs/current/hadoop-yarn/hadoop-yarn-site/ResourceManagerHA.html
