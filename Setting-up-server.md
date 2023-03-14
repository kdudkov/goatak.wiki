## Fast start

* download [latest server release](https://github.com/kdudkov/goatak/releases/) and unzip it
* `mkdir data`
* `cd cert; ./make_ca.sh; make_server_cert.sh <your server fqdn or ip>`
* run `goatak_server`


Now you can enroll certificate for user `user` with password `11111`

To add new user or change user password use apache `htpasswd` utility


