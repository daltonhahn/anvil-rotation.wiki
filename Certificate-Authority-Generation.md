* `openssl genrsa -out ca.key -aes256 4096`
* `openssl req -out ca.csr -key ca.key -new`
* `openssl x509 -req -in ca.csr -signkey ca.key -out ca.crt`


***

