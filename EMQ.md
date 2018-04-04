# EMQ

EMQ (Erlang MQTT Broker) is a distributed, massively scalable, highly extensible MQTT message broker written in Erlang/OTP.

- Web site : http://emqtt.io
- Github : https://github.com/emqtt/emqttd

# Installation

[Install via Docker Image][EMQ docker expose port](http://emqtt.io/docs/v2/install.html#install-via-docker-image) :

```bash
docker run -tid --name emq235 -p 1883:1883 -p 8083:8083 -p 8883:8883 -p 8084:8084 -p 18083:18083 emqttd-docker-v2.3.5
```

[EMQ default port](http://emqtt.io/docs/v2/config.html#mqtt-listeners) :

- 1883 : MQTT Port
- 8883 : MQTT/SSL Port
- 8083 : MQTT/WebSocket Port
- 8084 : MQTT/WebSocket/SSL
- 8080 : HTTP Management API (admin / public)

EMQ docker expose port :

- 1883 : MQTT Port
- 8883 : MQTT/SSL Port
- 8083 : MQTT/WebSocket Port
- 8084 : MQTT/WebSocket/SSL
- 18083 : HTTP Management API
