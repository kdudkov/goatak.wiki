## Локальный запуск сервера с docker compose

1. Создаём новую папку
``sh
mkdir goatak; cd goatak
``

2. Создаём в ней пустой файл users.yml: 
```sh
echo -n > users.yml
```

3. Создайм файл docker-compose.yml:
```yml
services:
  goatak:
    image: ghcr.io/kdudkov/goatak_server:latest
    restart: always
    environment:
      - SRV_HOST
    ports:
      - 8080:8080
      - 8443:8443
      - 8088:8088
      - 8089:8089
      - 8446:8446
      - 8999:8999
    volumes:
      - ./cert:/app/cert/files
      - ./data:/app/data
      - type: bind
        source: ./users.yml
        target: /app/users.yml
```

4. Определяем локальный ip вашего компьютера `SRV_HOST=$(ipconfig getifaddr en0)` в случае OSX

5. Запускаем: `SRV_HOST=<your_ip_or_domain> docker compose up`

