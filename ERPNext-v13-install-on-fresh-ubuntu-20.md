apt-get update

apt install python3-minimal build-essential python3-setuptools

adduser frappe

usermod -aG sudo frappe

sudo su - frappe

wget https://raw.githubusercontent.com/frappe/bench/develop/install.py

export LC_ALL=C.UTF-8


sudo -H python3 install.py --production --user frappe --site xx --verbose --frappe-repo-url https://github.com/frappe/frappe --frappe-branch version-13 --erpnext-repo-url https://github.com/frappe/erpnext --erpnext-branch version-13 --mysql-root-password xx --admin-password xx --verbose

https://github.com/frappe/bench/issues/1240

***
on bench
mkdir original
mkdir modified

cd /home/ashish/Documents/Project/dash_bu
sftp frappe@ip
get  login.html
get  erpnext-logo.svg
get  footer_powered.html 

cp /home/frappe/frappe-bench/apps/frappe/frappe/www/login.html /home/frappe/frappe-bench/original
cp /home/frappe/frappe-bench/apps/erpnext/erpnext/public/images/erpnext-logo.svg /home/frappe/frappe-bench/original
cp /home/frappe/frappe-bench/apps/erpnext/erpnext/templates/includes/footer/footer_powered.html /home/frappe/frappe-bench/original

cp  /home/frappe/frappe-bench/modified/login.html /home/frappe/frappe-bench/apps/frappe/frappe/www/login.html
cp  /home/frappe/frappe-bench/modified/erpnext-logo.svg /home/frappe/frappe-bench/apps/erpnext/erpnext/public/images/erpnext-logo.svg
cp  /home/frappe/frappe-bench/modified/footer_powered.html /home/frappe/frappe-bench/apps/erpnext/erpnext/templates/includes/footer/footer_powered.html