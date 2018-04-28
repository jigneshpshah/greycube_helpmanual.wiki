
_**usr: root**_

sudo apt-get update

sudo apt-get install python-minimal

sudo apt-get install build-essential python-setuptools

sudo adduser frappe

sudo usermod -aG sudo frappe

su - frappe

_**usr: frappe**_

wget https://raw.githubusercontent.com/frappe/bench/master/playbooks/install.py

sudo python install.py --production