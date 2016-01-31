# CmFive Quickstart
## Docker
The easiest way to get up and running is to use the docker image. Just fire up kitematic and search for cmfive.

The image is built using [this github repository](https://github.com/syntithenai/docker-cmfive) which provides a cmfive install script as part of it's Dockerfile and extensive help on working with the image.

## Manual Installation instructions
1. create a mysql database, eg. cmfive
2. Cmfive must be installed at the root of a domain. 
	2.1. Create a vhost entry for apache, eg.
<VirtualHost *:80>
    DocumentRoot "C:\Users\admin\git\cmfive"
    ServerName cmfive.local
    ErrorLog "logs/cmfive.localhost-error.log"
    CustomLog "logs/cmfive.localhost-access.log" combined
    <Directory "C:\Users\admin\git\cmfive">
      Options FollowSymLinks
      AllowOverride All
      Order allow,deny
      Allow from all
    </Directory>
</VirtualHost>
	2.2 Create a host entry in C:/Windows/System32/drivers/etc/hosts
        127.0.0.1    cmfive.local
3. go to http://cmfive.local/install 
