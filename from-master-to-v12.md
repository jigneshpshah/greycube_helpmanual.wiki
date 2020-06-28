`bench version`

save the info, if anything goes wrong.

`bench switch-to-branch version-11 frappe erpnext`

if switch fails for erpnext , go to the [link](https://github.com/jigneshpshah/greycube_helpmanual/wiki/Upgrade-and-stay-on-V11)

after successful switch

`bench update`

now see
`bench version`

you should be on latest version 11 , can take `bench backup` if required

to move to branch 12

`bench switch-to-branch version-12 frappe erpnext --upgrade`

`sudo service nginx reload`

`sudo supervisorctl reload`

`bench update --patch`




