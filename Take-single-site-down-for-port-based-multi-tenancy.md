In Port based multi tenancy the site which is set in use can be taken down.

1) Add File maintenance_on.html at location

`/home/frappe/frappe-bench/sites/site1.local/maintenance_on.html`

the path can be different , based on this path the condition is set to check if file exist

2) Go to
 
`/home/frappe/frappe-bench/config`
open nginx.conf

go to 

`location / {`<br/>
		`try_files /demo.flexone.com/public/$uri @webserver;`<br/>
	`}`<br/>

add if condition to check if the file is available as below raise error 503

`location / {` <br/>
	`if (-f /home/frappe/frappe-bench/sites/site1.local/maintenance_on.html) {`<br/>
            `return 503;`<br/>
        `}`<br/>
<br/>
		`try_files /demo.flexone.com/public/$uri @webserver;`<br/>
	`}`<br/>

3) handle error 503 error by adding the below code

`error_page 503 /maintenance_on.html;`<br/>
	`location = /maintenance_on.html {` <br/>
		`root /home/frappe/frappe-bench/sites/site1.local;`<br/>
	`}`


4) run command

`sudo service nginx restart`

5) Check the current site 
e.g.
 http://142.93.27.142:82/login#login
it will be down, while all other sites will be up

http://142.93.27.142/login#login
