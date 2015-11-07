# Introduction
This is an update to the Ubuntu Setup Guide based on Ubuntu 14.04 LTS

# Assumptions
This documentation was written using a fresh installation of Ubuntu Server 14.04 with no additional packages or services installed or configured. Proxmox was used to host the Ubuntu Server and a variation of os x clients was used to test

# Installing Required Tools On The Server
The major components for this project are
	•	Apache - web server and webdav server
	•	MySQL - database server for Munki Web Admin, although you can use any Python-supported backend
	•	phpMyAdmin - optional, but provides a more feature-rich interface for the database
	•	Git - easiest way to install Munki Web Admin and keep it up to date
	•	SSH Server - optional, a secure method of accessing your server remotely

# Update Your Operating System
    sudo apt-get update
    sudo apt-get upgrade
    sudo reboot
## Install Required Software
The following command will install two optional packages, 'vim' and 'openssh-server'. While they are optional, it is assumed you will need a command line text editor (although Ubuntu does ship with nano) and presumably a secure way to access the system remotely.

    sudo apt-get install \
        build-essential \
        git \
        libapache2-mod-wsgi \
        libmysqlclient-dev \
        mysql-server \
        openssh-server \
        phpmyadmin \
        python-dev \
        python-setuptools \
        vim \
        apache2-utils`

* NOTE: You will be prompted for a root password for MySQL - DO NOT FORGET THIS PASSWORD!!
* NOTE: You want to choose apache2 when prompted to automatically configure a web server for phpMyAdmin.
* NOTE: Choose "Yes" when asked if you want to configure a database for phpMyAdmin.
* Next, type in your MySQL root password.
* Next, leave the password field blank to automatically generate a password for phpMyAdmin.

# Enable mod_rewrite, mod_dav, mod_ssl and virtualenv
    
sudo a2enmod rewrite ssl dav_fs
    sudo a2ensite default-ssl
    sudo apachectl restart
    sudo easy_install virtualenv

# Create a Database for Munki Web Admin

We need to create a user and an empty database for Munki Web Admin to use. You can do so from the command line, but it's easier in phpMyAdmin. Open a browser to *https://example.com/phpmyadmin * and login with root and the password that you set during the installation process.

* Click the `Users` tab (some versions use `Privileges` instead of `Users`)
* Click `Add a new user`
* Type `munkiwebadmin` for the username (this will also be the database name)
* Set `Host` to `Local` which should provide the value `localhost`
* Click `Generate` to generate a password. you should copy this password since you'll need it in the next step
* Select `Create a database with the same name and grant all privileges`
* Click `Create User` and close the dialog window

Next we need to set the default collation for the database:

* click `munkiwebadmin` from the database list on the left (you may need to use the reload button just above that list)
* click the `Operations` tab
* select `utf8_general_ci` under the Collation section
* click the `Go` button
