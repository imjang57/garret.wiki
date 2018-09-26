# Linux Capabilities

Unix/Linux System 에서는 `root` 가 모든 권한을 가진다. 흔히 이 특별한 사용자인 `root` 를 superuser 라고 하며, `UID` 값이 `0` 인 특수한 사용자이다. 그리고 다른 일반 User 가 `sudo` 명령을 사용하여 `root` 의 권한을 갖도록 할 수도 있다.

Linux Kernel 2.2 버전부터는 슈퍼유저가 사용할 수 있는 여러 권한들을 세분화하여 독립적으로 권한을 부여할 수 있게 되었는데, 이렇게 세분화된 권한을들 `capabilities` 라고 한다.

몇 가지 `capabilities` 의 예는 다음과 같다 :

- `CAP_SYS_MODULE` : kernel module load/remove
- `CAP_CHOWN` : 파일의 `UIDs` 와 `GIDs` 를 변경
- `CAP_KILL` : Bypass permission checks for sending signals (see kill(2))
- `CAP_SYS_BOOT` : Reboot
- `CAP_NET_BIND_SERVICE` : Allow binding privileged ports (0-1024)
- `CAP_NET_ADMIN` : Perform various network-related operations (interface configuration, administration of IP firewall and masquerading, modify routing tables, enabling multicasting, etc)

`capabilities` 는 매우 많은 항목이 있으니 더 자세한 내용은 manpage (`man 7 capabilities` 또는 https://linux.die.net/man/7/capabilities) 내용을 참고하자.

`capabilities` 설정을 위해서는 `setcap`, `getcap` 과 같은 command 가 필요하다. 이들은 `libcap2` 모듈을 설치하면 사용할 수 있다. 참고로, `capabilities` 기능은 커널에서 지원해야만 사용가능하며, 각 `capabilities` 마다 지원하는 커널 버전이 다를 수 있다.

PAM 을 사용하면 `pam_cap.so` PAM module 을 사용하여 사용자 별로 다른 세부 권한을 부여할 수도 있다.

Linux Container 사용 시 `capabilities` 를 cgroup 별로 지정할 수 있다. Docker 사용 시 `docker run` 명령에서 `--cap-add` 옵션을 사용하여 지정할 수도 있다. `--cap-add="MKNOD" --cap-add="NET_ADMIN"` 와 같이 사용되며, `--cap-add="ALL"` 과 같이 전달하면 모든 `capabilities` 를 사용한다.
