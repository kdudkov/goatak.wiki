# FreeTAK Community server

[Reddit post](https://www.reddit.com/r/ATAK/comments/15o6x3p/freetakserver_news_public_server_new_ip_and_data/)

```yml
---
server_address: 137.184.101.250:8087:tcp
web_port: 8080
me:
  callsign: TestCallsign
  uid: auto
  type: a-f-G-U-C
  team: Red
  role: Team Member
  lat: 0
  lon: 0
```

# URPC.info

create account at [urpc.info](https://urpc.info/)

```yaml
---
server_address: "tak.urpc.info:8089:ssl"
web_port: 8080
me:
  callsign: TestCallsign
  uid: auto
  type: a-f-G-U-C
  team: Blue
  role: Team Member
  lat: 0
  lon: 0
ssl:
  enroll_user: <your_email>
  enroll_password: <your_password>
```

# Argustak

Register [argustak](https://argustak.com/) account
download .p12 file for your device

```yml
---
server_address: argustak.com:8090:ssl
web_port: 8080
me:
  callsign: username
  uid: auto
  type: a-f-G-U-C
  team: Blue
  role: Team Member
  lat: 0
  lon: 0
ssl:
  cert: <your_p12_file.p12>
  password: <your cert password, default is argustak>
```