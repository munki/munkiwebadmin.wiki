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
`sudo apt-get update`
`sudo apt-get upgrade`
`sudo reboot`
## Install Required Software
The following command will install two optional packages, 'vim' and 'openssh-server'. While they are optional, it is assumed you will need a command line text editor (although Ubuntu does ship with nano) and presumably a secure way to access the system remotely.
`sudo apt-get install \`
    `build-essential \`
    `git \`
    `libapache2-mod-wsgi \`
    `libmysqlclient-dev \`
    `mysql-server \`
    `openssh-server \`
    `phpmyadmin \`
    `python-dev \`
    `python-setuptools \`
    `vim \`
    `apache2-utils`
