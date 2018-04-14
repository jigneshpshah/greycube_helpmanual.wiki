New site steps

1) Hostgator > Simple DNS Zone > Create A Record pointing to IP

2) `bench new-site subdomain.flexsofts.com`
3) `bench --site subdomain.flexsofts.com install-app erpnext`

4) Set Limits.These restrictions are set in the `site_config.json` file inside the site's folder.
https://frappe.io/docs/user/en/bench/guides/settings-limits

5) `bench setup nginx`
6) `sudo service nginx reload`

***

### **After running wizard**


***
7) `bench --site subdomain.flexsofts.com install-app flexone`

8) Setup Mailgun for detault sending email
https://github.com/jigneshpshah/greycube_helpmanual/wiki/Mailgun-Setup-for-sending-Email-from-ERPNext
