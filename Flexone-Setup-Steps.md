New site steps

1) Hostgator > Simple DNS Zone > Create A Record pointing to IP

2) Keep ready MySql and Administrator password ready

**subdomain needs to be replaced with the desired name**

#### ping google.com to check if the server has contact with the outside world

3) `bench new-site subdomain.flexsofts.com`

4) `bench --site subdomain.flexsofts.com install-app erpnext`

5) Set Limits.These restrictions are set in the `site_config.json` file inside the site's folder.

[https://frappe.io/docs/user/en/bench/guides/settings-limits](https://frappe.io/docs/user/en/bench/guides/settings-limits)

`bench --site [sitename] set-limits --limit [limit] [value] --limit [limit-2] [value-2]`
`bench --site site1.local set-limit users 5`

6) `bench setup nginx`
7) `sudo service nginx reload`

***

### **After running wizard**


***
8) `bench --site subdomain.flexsofts.com install-app flexone`

9) Setup Mailgun for detault sending email
https://github.com/jigneshpshah/greycube_helpmanual/wiki/Mailgun-Setup-for-sending-Email-from-ERPNext

10) Check Weekly Email Digest set with company name and check dashboard for no error.

10) Cheklist
* ERPNext Installed
* Limit Set
* Wizard Run
* Flexone Installed
* Mail Setup Done
* Disable Marketplace
* Update Google Sheet
