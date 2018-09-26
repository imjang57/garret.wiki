# Dnsmasq

Dnsmasq web site : http://www.thekelleys.org.uk/dnsmasq/doc.html

Dnsmasq web site introduction :

> Dnsmasq provides network infrastructure for small networks: DNS, DHCP, router advertisement and network boot. It is designed to be lightweight and have a small footprint, suitable for resource constrained routers and firewalls. 

즉, 작은 규모의 네트웍 인프라에서 동작하는 Lightweight DNS, DHCP Server 이다. 개인적으로 개발 환경에서 DNS 서버로 사용하였다.

My simple requirements for DNS functionality :

- linux simple dns server
- `/etc/hosts` 기반으로 DNS 서비스 제공
- `/etc/hosts` 에서 이름을 찾지 못했다면, (미리 설정한) public dns 로 DNS Query 를 전달

## Simple Dnsmasq configuration

add hosts to `/etc/hosts` :

```
127.0.0.1 localhost
192.168.0.1 master
192.168.0.2 slave
```

Modify nameserver at `/etc/resolv.conf` :

```
nameserver 192.168.0.1
```

Run :

- Run in background : `dnsmasq`
- Run in foreground : `dnsmasq -k`
- Run with additional domain name : `dnsmasq --address=/my-test-host.com/192.168.0.10`

# Reference

- web site : http://www.thekelleys.org.uk/dnsmasq/doc.html
- web man page : http://www.thekelleys.org.uk/dnsmasq/docs/dnsmasq-man.html
