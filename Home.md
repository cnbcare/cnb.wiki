Welcome to the cnb wiki!

# Installation certificat Open SSL
apt-get install openssl

Se mettre sur le répertoire work/ssl
* openssl genrsa -des3 -out server.enc.key 1024
* openssl req -new -key server.enc.key -out server.csr
* openssl rsa -in server.enc.key -out server.key
* openssl x509 -req -days 365 -in server.csr -signkey server.key -out server.crt
* openssl pkcs12 -export -in server.crt -inkey server.key -out hostname.p12 
* openssl pkcs12 -in hostname.p12 -nodes -out key.pem

