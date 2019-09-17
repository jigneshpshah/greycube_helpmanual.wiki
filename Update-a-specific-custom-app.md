1. Go to `app/<app_name>` folder
2. execute command `git pull` , 

if there are local changes to be ignored

`git reset --hard`

`git clean -f` ( to remove untracked local files)

`git pull`

[Refere](https://stackoverflow.com/questions/4157189/git-pull-while-ignoring-local-changes)  

3. Go to bench folder
4. `bench setup requirements`

### if json changes migrate is necessary else not

5. execute command for the site where app is installed
 `bench --site [sitename] migrate`
else for all instance
 `bench migrate`

### if only js,py changes
6. execute command `bench build`
7. if on production run `bench restart`

#### if .pyc doesn't changes 

`python3 -m py_comile {filepath}`

`python3 -m compileall {app_directory_path}`
