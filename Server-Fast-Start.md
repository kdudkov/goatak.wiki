# How to install GoATAK server

## Docker
You can run minimal server as easy as

`docker run -p 8088:8088 -p 8080:8080 -p 8999:8999 kdudkov/goatak_server:latest`

now you cat connect to your server using your server ip address, just set Streaming protocol `tcp` and port `8999` in `Advanced Options`

## TCP only fast start server
- download `server_*.zip` for your architecture from [releases](https://github.com/kdudkov/goatak/releases/) page
- unzip it to destination folder
- run `goatac_server`
- that's all!

now you cat connect to your server using your server ip address, just set Streaming protocol `tcp` and port `8999` in `Advanced Options`

## TLS setup
for secure installation you need:
- server cert for user certificate check and enrollment
- domain name and trusted https certificate (f.e. from letsencrypt) for it to enroll and check user certificates and admin access

### configuretion steps
To make certificates, you will need openssl library. On OSX you can install it using `brew install openssl`

- first, download `server_*.zip` for your architecture from [releases](https://github.com/kdudkov/goatak/releases/) page to some folder and unzip it
- `cd certs; ./make_ca.sh`. This step creates `cacert.pem`, `cacert.key` and `truststore.p12` files
- `make_server_cert.sh <your_domain_name>`. This creates `server.key` and `server.pem` for your server