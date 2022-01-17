For Ubuntu 18.04.2 LTS and ERPNext v12

* $ wkhtmltopdf --version

It should be wkhtmltopdf 0.12.5 (with patched qt)

Also, 
test it
* $ wkhtmltopdf 'https://www.google.com' google.pdf


If it is wkhtmltopdf 0.12.3 (with patched qt)
last post of https://github.com/wkhtmltopdf/wkhtmltopdf/issues/3001

* $ wget https://downloads.wkhtmltopdf.org/0.12/0.12.5/wkhtmltox_0.12.5-1.stretch_amd64.deb
* $ sudo apt-get remove --purge wkhtmltopdf
* $ sudo dpkg -i wkhtmltox_0.12.5-1.bionic_amd64.deb
* $ sudo apt -f install

Getlibssl1.1 
* $ wget http://security.ubuntu.com/ubuntu/pool/main/o/openssl/libssl1.1_1.1.1-1ubuntu2.1~18.04.13_amd64.deb
* $ sudo dpkg -i libssl1.1_1.1.1-1ubuntu2.1~18.04.13_amd64.deb

