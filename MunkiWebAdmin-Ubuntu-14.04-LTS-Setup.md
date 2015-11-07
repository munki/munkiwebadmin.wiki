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

# Munki Web Admin Installation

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

### /usr/local/munkiwebadmin_env/munkiwebadmin.wsgi:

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

# Apache Configurations