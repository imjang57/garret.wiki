
# MQTT

MQTT : Message Queue for Telemetry Transport

- MQTT is publish/subscribe model based lightweight message queue protocol
- Working on TCP/IP stack (Keep TCP connection via heart beat packet)
- Defined for remote telemetry
- Defined for working with low network bandwidth and low battery

MQTT 는 Protocol 이름이며 OASIS Standard 이다. 네트워크가 불안한 상황을 가정하고 만들어진 프로토콜이다. [MQTT 홈페이지](http://mqtt.org)에서 protocol specification 을 볼 수 있다. 현재 3.1.1 버전까지 나와있다.

# MQTT Protocol

- Fixed length (2 Bytes) header and simple protocol => low over head
- Actions : CONNECT, DISCONNECT, PUBLISH, SUbSCRIBE, UNSUBSCRIBE
- Support one to many, many to many message publish
- Support topic wildcard such as `#`, `+`
- Support QoS level (0 : at most once delivery, 1 : at least once delivery, 2 : exactly once delivery)
- Durable subscribe : QoS 1과 2를 사용할 경우 메시지를 Broker 가 일정 기간 관리한다. Subscriber 가 명시적으로 disconnect 또는 unsubscribe 를 하지 않고 갑자기 끊어지면, 브로커는 전송되지 않은 메시지들을 관리하고 있다가 다시 연결되었을 때 전송해준다.
- Last Will and Testament : Publisher 가 broker 에 connect 할 때 Will 이라는 정보를 추가할 수 있다. publisher 의 연결이 끊긴 경우 미리 설정한 Will 메시지를 전달한다.
- Retain : 마지막으로 Publish 된 메시지를 Broker 가 관리하고 있다가 새로운 subscriber 가 추가되면 메시지를 새 subscriber 에게 전송해준다.
- Security : Authentication with username and password. Support SSL.

# Implementations

MQTT Broker :

- [Eclipse Mosquitto](http://mosquitto.org) : C 언어로 작성된 가장 오래된 구현 중 하나이다. Broker 와 Client 모두 사용가능하다. 대부분의 MQTT 기능들을 지원한다.
- [EMQ](http://emqtt.io) : Erlang 으로 작성된 MQTT Broker 이다.
- [Eclipse Paho](https://www.eclipse.org/paho) : 다양한 언어로 MQTT Client 를 만들 수 있도록 라이브러리를 지원하는 프로젝트이다.

[IBM 의 MQTT 성능 테스트 자료](ftp://public.dhe.ibm.com/software/integration/support/supportpacs/individual/mp0d.pdf)를 보면 Linux Server (16-Core 2.93 GHz Intel Zeon with 32GB of RAM and 10Gbit LAN) 최소한 7,000 messages/second 의 Rate 는 MQTT Broker 가 대략 30% 사이의 CPU 를 사용하여 처리 가능한 것으로 보인다.

# References

- [MQTT Home](http://mqtt.org)
