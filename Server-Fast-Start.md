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
