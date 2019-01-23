1. Go to `app/<app_name>` folder
2. execute command `git pull`
3. Go to bench folder
4. execute command `bench build`
5. execute command for the site where app is installed
 `bench --site [sitename] migrate`
else for all instance
 `bench migrate`
6. if on production run `bench restart`