## Fast start

* create directory (f.e. `goatak`) and unzip latest archive for your cpu architecture there
* `cd cert; ./make_ca.sh; make_server_cert.sh <your server fqdn or ip>`
* run `goatak_server`

Now you can enroll certificate for user `user` with password `11111`

To add new user or change user password use apache `htpasswd` utility


