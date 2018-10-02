New site steps

1) Domain Name Server > Simple DNS Zone > Create A Record pointing to IP

for FB feature , Add in FB App subdomain of immovy

![Add in FB App subdomain of immovy](https://github.com/jigneshpshah/greycube_helpmanual/blob/master/projects/assets/Algeria%20Real%20Estate/FBAppDomain.jpeg)


2) Keep ready MySql and Administrator password ready

**subdomain needs to be replaced with the desired name**


3) `bench new-site subdomain.immovy.com`

4) `bench --site subdomain.immovy.com install-app erpnext`

5) Set Limits.These restrictions are set in the `site_config.json` file inside the site's folder.

https://frappe.io/docs/user/en/bench/guides/settings-limits

`bench --site [sitename] set-limits --limit [limit] [value] --limit [limit-2] [value-2]`
`bench --site site1.local set-limit users 5`

6) `bench setup nginx`
7) `sudo service nginx reload`

***

### **After running wizard**


***

8) Setup Mailgun for detault sending email
https://github.com/jigneshpshah/greycube_helpmanual/wiki/Mailgun-Setup-for-sending-Email-from-ERPNext

9) Create User under Agency Owner, Agency Staff Role

10) Clear all Notifications & create Letterhead


11)Website Custom theme "Immovy" , add javascript in js section 

`$(document).ready(function(){`
   `if( $("#page-login").height() > 0){`
        `$('body').addClass('body_login');`
   `}`
`});`

12) Delete topbar options, disable singup (under More Information section) from website settings

13) **Translation File verify (uploaded via app)**

14) Attach Brand logo and set Banner from Image 
`<img src='/files/Immovy_logo_png8ef303.jpg' style='max-width: 150px;'>`
, Set homepage = login , 
![Immovy Logo](https://github.com/jigneshpshah/greycube_helpmanual/blob/master/projects/assets/Algeria%20Real%20Estate/Immovy_logo_png8ef303.jpg)

15) attach background image in Theme
![Desk Background](https://github.com/jigneshpshah/greycube_helpmanual/blob/master/projects/assets/Algeria%20Real%20Estate/desk_bg_immovy.jpg)

** Install Theme**

16) `bench --site subdomain.immovy.com install-app real_estate`

17) `bench --site subdomain.immovy.com install-app origintheme`

18) Email Alerts Notification Setup copy from 
https://demo.immovy.com/desk#List/Email%20Alert/List

19) Real Estate Settings , Set Company Name, Phone, Email, Website and Visit Rate

20) Custom Print Formats from demo instance

21) Verify Company abbreviation is set, required for Property Naming series

21) Cheklist
* ERPNext Installed
* Limit Set
* Wizard Run
* Real_Estate Installed
* Theme Installed
* Mail Setup Done
* Email Alerts
* Print Format
* Verify Company Abbrevation
* Update Google Sheet
