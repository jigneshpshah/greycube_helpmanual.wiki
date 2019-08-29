put this as the  first server block in nginx.conf file

/home/frappe/frappe-bench/config

================================================

server

{

 	listen 80;

 	if ( $host ~ ^www\.(?<domain>.+)$ ) {

     return 301 $scheme://$domain$request_uri;

 }

====================================================
