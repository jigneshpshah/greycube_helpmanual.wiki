

[A] Remove certbot-auto and install certbot
#### One time setup
<pre>
$ sudo apt update
$ sudo apt install snapd
$ sudo snap install core; sudo snap refresh core
$ sudo apt-get remove certbot
$ sudo snap install --classic certbot
$ sudo ln -s /snap/bin/certbot /usr/bin/certbot
</pre>

Ref:https://certbot.eff.org/lets-encrypt/ubuntubionic-nginx

B] Get certificate
<pre>
$ sudo service nginx stop

(1)frappe@vmi494576:~/frappe-bench$ sudo certbot certonly --standalone
It will ask questions..domain name.ex
Please enter in your domain name(s) (comma and/or space separated)  (Enter 'c'
to cancel): abc.xyz.com

it would give output..like below..note the certificate path generated and ensure same is in site_config.json
   /etc/letsencrypt/live/abc.xyz.com/fullchain.pem
   Your key file has been saved at:
   /etc/letsencrypt/live/abc.xyz.com/privkey.pem
ensure same is in site_config.json
(2)frappe@vmi494576:~/frappe-bench/sites/abc.xyz.com$ nano site_config.json
(3)frappe@vmi494576:~/frappe-bench$ bench setup nginx
(4)frappe@vmi494576:~/frappe-bench$ sudo service nginx restart
(5)frappe@vmi494576:~/frappe-bench$ sudo service nginx reload

</pre>
Ref:https://discuss.erpnext.com/t/certbot-auto-replaced-with-certbot/67692