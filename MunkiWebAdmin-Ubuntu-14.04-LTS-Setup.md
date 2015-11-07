## Introduction
This is an update to the Ubuntu Setup Guide based on Ubuntu 14.04 LTS and munki 2

## Assumptions
This documentation was written using a fresh installation of Ubuntu Server 14.04 with no additional packages or services installed or configured. Proxmox was used to host the Ubuntu Server and a variation of os x clients was used to test

## Installing Required Tools On The Server
The major components for this project are
	•	Apache - web server and webdav server
	•	MySQL - database server for Munki Web Admin, although you can use any Python-supported backend
	•	phpMyAdmin - optional, but provides a more feature-rich interface for the database
	•	Git - easiest way to install Munki Web Admin and keep it up to date
	•	SSH Server - optional, a secure method of accessing your server remotely

## Update Your Operating System
    sudo apt-get update
    sudo apt-get upgrade
    sudo reboot
### Install Required Software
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

## Enable mod_rewrite, mod_dav, mod_ssl and virtualenv
    
sudo a2enmod rewrite ssl dav_fs
    sudo a2ensite default-ssl
    sudo apachectl restart
    sudo easy_install virtualenv

## Create a Database for Munki Web Admin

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

## Munki Web Admin Installation

    cd /usr/local
    sudo virtualenv munkiwebadmin_env
    sudo chown -R `whoami` munkiwebadmin_env
    cd munkiwebadmin_env
    source bin/activate
    pip install django==1.5.12
    pip install django-wsgiserver==0.8.0beta
    pip install MySQL-python
    git clone https://github.com/munki/munkiwebadmin.git munkiwebadmin
    cd munkiwebadmin
    cp settings_template.py settings.py

Edit settings.py:

* Set ADMINS to an administrative name and email
* Set TIME_ZONE to the appropriate timezone
* Under INSTALLED_APPS uncomment django_wsgiserver
* Set MUNKI_REPO_DIR to the local filesystem path to your munki repo. (In this case, `/var/www`)
* Under DATABASES, make the following changes:
* ENGINE: django.db.backends.mysql
* NAME: munkiwebadmin
* USER: munkiwebadmin
* PASSWORD: _did you copy the password from the previous step?_
* Make other edits as you feel comfortable

Next, we need to initialize the database:

    python manage.py syncdb

This command will also prompt you to create a default admin user. Do this, and don't forget the username or password!

Stage the static files (Type yes when prompted):

    python manage.py collectstatic

Next we need to generate a .wsgi file to help Apache bootstrap munki web admin. The following script was slightly modified from its original, which can be found [here](http://www.sensibledevelopment.com/2011/01/a-generic-wsgi-file-for-deploying-django-with-virtualenv-and-mod_wsgi/).

**/usr/local/munkiwebadmin_env/munkiwebadmin.wsgi:**

    import os
    import site
    import sys
    
    # Remember original sys.path.
    prev_sys_path = list(sys.path)
    
    # we add currently directory to path and change to it
    pwd = os.path.dirname(os.path.abspath(__file__))
    os.chdir(pwd)
    sys.path = [pwd] + sys.path
    sys.path = [os.path.join(pwd, 'munkiwebadmin')] + sys.path
    
    # find the site-packages within the local virtualenv
    for python_dir in os.listdir('lib'):
        site_packages_dir = os.path.join('lib', python_dir, 'site-packages')
        if os.path.exists(site_packages_dir):
            site.addsitedir(os.path.abspath(site_packages_dir))
    
    # Reorder sys.path so new directories at the front.
    new_sys_path = []
    for item in list(sys.path):
        if item not in prev_sys_path:
            new_sys_path.append(item)
            sys.path.remove(item)
    sys.path[:0] = new_sys_path
    
    # now start django
    from django.core.handlers.wsgi import WSGIHandler
    os.environ['DJANGO_SETTINGS_MODULE'] = 'settings'
    application = WSGIHandler()

## Apache Configurations

## Redirect All HTTP Traffic to HTTPS

Edit the default site's config file...

**/etc/apache2/sites-enabled/000-default.conf**

    <VirtualHost *:80>
            RewriteEngine On
            RewriteCond %{SERVER_PORT} !^443$
            RewriteRule ^/(.*) https://%{HTTP_HOST}/$1 [NC,R,L]
    </VirtualHost>

## Configure The Munki Repo & WebDAV

Parts of the Munki repo need to be publicly accessible via your web server, so let's use `/var/www` since Apache is already looking there. The following commands will clean out the existing /var/www directory and create the scaffolding needed by the Munki admin tools.

**WARNING:** _If you have anything in /var/www, make sure it's backed up first!_

    sudo rm -r /var/www/*
    sudo mkdir /var/www/pkgsinfo \
        /var/www/catalogs \
        /var/www/manifests \
        /var/www/pkgs \
        /var/www/icons
    sudo chown -R www-data /var/www/
    sudo chmod -R a+rX /var/www/

The munki admin tools only work on OS X systems. Therefore, we need a way to access the /var/www directory from an OS X client. We'll use WebDAV for this. Since Munki Web Admin and the WebDAV share will both be served by Apache, all of the files in your Munki repo will be owned by www-data. This isn't a necessity, but it certainly helps to keep things running smoothly when it comes to permissions and ownership issues.

**/etc/apache2/mods-enabled/dav_fs.conf**

    DAVLockDB ${APACHE_LOCK_DIR}/DAVLock
    Alias /munki_repo /var/www/
    <Location /munki_repo>
            DAV On
            SSLRequireSSL
            Options None
            AuthType Basic
            AuthName "Munki Repo"
            AuthUserFile /etc/apache2/htpasswd
            <LimitExcept GET OPTIONS>
                    Order allow,deny
                    Allow from all
                    Require valid-user
            </LimitExcept>
    </Location>

Add a local 'admin' user. If you have multiple Munki administrators, you should probably [setup LDAP authentication](http://blogger.ziesemer.com/2010/12/ldap-authentication-apache-http-server.html) for your WebDAV share by editing the above example instead.

    sudo htpasswd -c /etc/apache2/htpasswd admin

_Technically, WebDAV is completely configured at this point. However, I would not recommend testing it until we generate a custom SSL certificate._

## Custom SSL Settings

You might get lucky and your snakeoil certificates are already setup with the proper Common Name value, but many times that's not the case. Therefore, we'll need to generate a new certificate:

    sudo openssl req \
        -x509 \
        -nodes \
        -days 3652 \
        -newkey rsa:2048 \
        -keyout /etc/ssl/private/munkiwebadmin.key \
        -out /etc/ssl/certs/munkiwebadmin.crt

**IMPORTANT:** _When specifying the Common Name for the certificate, be absolutely sure to use the same FQDN or IP address that you'll be setting in your munki clients' SoftwareRepoURL key. Failing to do so will prevent munki (curl, really) from trusting your repo._

All that's left now is to edit `/etc/apache2/sites-enabled/default-ssl.conf`. It should look something like this:

**/etc/apache2/sites-enabled/default-ssl.conf**

    <IfModule mod_ssl.c>
    <VirtualHost _default_:443>
        ServerAdmin webmaster@localhost
        DocumentRoot /var/www
    
        # Base configuration
        Alias /catalogs/ /var/www/catalogs/
        Alias /manifests/ /var/www/manifests/
        Alias /pkgs/ /var/www/pkgs/
        Alias /icons/ /var/www/icons/
        <Directory />
            Options FollowSymLinks
            AllowOverride None
        </Directory>
    
        # Munki Web Admin
        Alias /static/ /usr/local/munkiwebadmin_env/munkiwebadmin/static/
        <Directory /usr/local/munkiwebadmin_env/munkiwebadmin/static>
            Order deny,allow
            Allow from all
    	   Require all granted
        </Directory>
        WSGIScriptAlias / /usr/local/munkiwebadmin_env/munkiwebadmin.wsgi
        <Directory /usr/local/munkiwebadmin_env>
            <Files munkiwebadmin.wsgi>
                Order allow,deny
                Allow from all
    		   Require all granted
            </Files>
        </Directory>
    
    
        # Munki Repo
        <Directory /var/www/>
            Options FollowSymLinks
            AllowOverride None
            Order allow,deny
            allow from all
    	    Require all granted
        </Directory>
    
        # Logging
        ErrorLog ${APACHE_LOG_DIR}/error.log
        LogLevel warn
        CustomLog ${APACHE_LOG_DIR}/ssl_access.log combined
        SSLEngine on
        SSLCertificateFile    /etc/ssl/certs/munkiwebadmin.crt
        SSLCertificateKeyFile /etc/ssl/private/munkiwebadmin.key
    </VirtualHost>
    </IfModule>

…and of course, `sudo apachectl restart` should bring it all together.

## Setting Up Munki Admin Tools