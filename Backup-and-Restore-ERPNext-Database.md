After downloading .sql backup file from the source server

I did the below steps on target server

1. Uploaded the sitename_backup.sql file to frappe-bench folder
2. Created a new site ( with different name from the source, as i want to change the sitename/ URL )
3. Installed ERPNext

4. run setup wizard logout

4.1 Check if the global default for the instance are set correctly.

4.2 Install custom app . Optional ( if there are any custom app installed on source db , install the app on the target site)

5) do bench force restore.

 `bench --site sitename --force restore sitename_backup.sql`

6) `bench --site sitename migrate`

7) bench site set admin password (optional)

`bench --site [sitename] set-admin-password [password]`

Assumption :
Both frappe and erpnext versions should be exactly same in both servers.
OR
target server should be ahead of source server.

Refer Link : https://discuss.erpnext.com/t/restore-from-backup-skip-setup-wizard-keep-customization-verify-db-records/43588/3?u=jignesh_shah