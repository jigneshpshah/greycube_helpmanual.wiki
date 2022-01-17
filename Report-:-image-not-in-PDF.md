For Ubuntu 18.04.2 LTS and ERPNext v12

* $ wkhtmltopdf --version

It should be wkhtmltopdf 0.12.5 (with patched qt)

Also, 
test it
https://discuss.erpnext.com/t/pdf-problem-after-using-lets-encrypt-to-setup-https/41553/7


If it is wkhtmltopdf 0.12.3 (with patched qt)
last post of https://github.com/wkhtmltopdf/wkhtmltopdf/issues/3001

* $ wget https://downloads.wkhtmltopdf.org/0.12/0.12.5/wkhtmltox_0.12.5-1.stretch_amd64.deb
* $ sudo apt-get remove --purge wkhtmltopdf
* $ sudo dpkg -i wkhtmltox_0.12.5-1.bionic_amd64.deb
* $ sudo apt -f install

