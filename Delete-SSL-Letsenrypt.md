
####  Delete SSL

######Step 0 : Go to cd /opt

1. Take Backup

`sudo cp -r /etc/letsencrypt/ /etc/letsencrypt.backup`


2. List certificates

`sudo ./certbot-auto certificates`


3. Delete Certificates , run below command and it will list the certificates , choose the option to be deleted


`sudo ./certbot-auto delete`


4. To verify the deleted certificate , check the folders 

<pre><code>
 sudo ls /etc/letsencrypt/live/ -all
 sudo ls /etc/letsencrypt/renewal/ -all
 sudo ls /etc/letsencrypt/archive/ -all
</pre></code>

5. drop the backup 

`sudo rm -r /etc/letsencrypt.backup/`
