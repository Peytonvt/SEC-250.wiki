
***
Basic SSL Lab
In this lab we went over installing and using OpenSSL in order to encrpyt our HTTP data within our webserver

***
# Config / Steps:
## OpenSSL:
* First observe HTTP data, should be visible since data is not encrypted
* Then install OpenSSL
* Head to `C:\Program Files\OpenSSL-Win64\bin
* Gen RSA private key and encrypt it with 256-bit AES:
* Using `openssl genrsa -aes256 -out private.key 2048`
  -`-out private.key  => Gives the name of the output file that will contain the key`
  -`-2048 => size of your private key`
* Get public key from private key
  -`openssl rsa -in private.key -out private.key`
* Create a certificate
  -`openssl req -new -x509 -nodes -sha1 -key private.key -out certificate.crt -days 36500`
* Copy key and certificates
  -Copy your certificate.crt to
  `"C:\xampp\apache\conf\ssl.crt" folder`
  -Copy your private.key to
  `"C:\xampp\apache\conf\ssl.key" folder`
* Edit config `php.ini`
  - delete ';' in the beginning of extension=openssl:
* Head to `httpd-ssl.conf`
  -Add these lines and/or adjust the path and filenames:
  -`SSLCertificateFile "conf/ssl.crt/certificate.crt"`
  -`SSLCertificateKeyFile "conf/ssl.key/private.key"`
* Now HTTP data is gone
## Progress:
Overall this lab went very smoothly.































































































































