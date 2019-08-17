# To increase HTTP timeout , to solve Request Timeout Error

### Update bench config

`bench config http_timeout <integer>`

`bench setup supervisor`

`bench setup nginx`

### Restart services (as root)

`sudo supervisorctl reload`

`sudo service nginx reload`

***


# Gunicorn Workers
**ERPNext uses Gunicorn HTTP server in production mode.**

For optimal performance the number of Gunicorn workers needs to be set according to the number of CPU cores your serve has.

Recommended number is **2 * num_cores + 1.**

It is specified in **common_site_config.json** file in **frappe-bench/sites** folder.

after changing gunicorn workers, you need to run:

`bench setup supervisor`

`sudo supervisorctl reread`

`sudo supervisorctl update`

Note : 
If you have installed ERPNext using easy install script, then the script will have set the appropriate number of workers already.
If you have installed ERPNext manually, then you need to set it. Default value is 1.
Also if you resize your VPS, you need to adjust the number of workers accordingly.

***

# MariaDB settings
### innodb_buffer_pool_size
The biggest impact is of innodb_buffer_pool_size

Check the value by running select variables like "innodb_buffer%"
Default 256M is very low. 
Expert opinion is that it should be 70-80% of total memory

Check for mysql settings at etc/mysql/my.cnf

Change the value of the **innodb_buffer_pool_size**



