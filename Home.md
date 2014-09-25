### Introduction

MunkiWebAdmin is a Django web application that incorporates the functionality of the MunkiReport project and also provides the ability to browse catalogs, and browse and edit manifests of an existing Munki repo.

#### Components and Credits

MunkiWebAdmin was developed using the [Django web framework](https://www.djangoproject.com).

It also makes use of the following projects:

- [jQuery](http://jquery.com)
- [DataTables](http://datatables.net)
- [Twitter Bootstrap](http://twitter.github.com/bootstrap/)

The demonstration setup for OS X also makes use of [django-wsgiserver](https://bitbucket.org/cleemesser/django-wsgiserver), which itself makes use of the web server component of [CherryPy](http://www.cherrypy.org).

Report functionality ported from Per Olofsson's [MunkiReport](http://code.google.com/p/munkireport/).

Inventory code contributed back to Arjen van Bochoven's [MunkiReport-PHP](https://github.com/munkireport/munkireport-php).

#### Getting the code

If you have experience with setting up Django applications, the Django project is available here:
      
``git clone https://github.com/munki/munkiwebadmin.git``

You can also browse the code repo here:

  https://github.com/munki/munkiwebadmin

For a more step by step approach to setting up MunkiWebAdmin, see one of the setup guides below.

#### Setup Guides

- [[Sample setup on OS X|MunkiWebAdmin-OSX-Setup]]
- [[MunkiWebAdmin Linux Setup|MunkiWebAdmin Linux Setup]]
- [[MunkiWebAdmin Ubuntu Setup|MunkiWebAdmin Ubuntu Setup]]

#### User-contributed guides and documentation

- [Brian Mickelson's notes on deploying MunkiWebAdmin os OS X Server (10.8)](http://fluffyquickness.com/2013/01/mwa-10-8-server/)

#### Support and Discussion

Please direct discussion of MunkiWebAdmin to the munki-web-admin Google Group: http://groups.google.com/group/munki-web-admin

====

#### Screenshots

**Machine report:**

![Macine report](http://wiki.munki.googlecode.com/git/images/mwa_report.jpg)

**Manifest editor:**

![Manifest editor](http://wiki.munki.googlecode.com/git/images/mwa_manifest.jpg)

**Machine application inventory:**

![Machine app inventory](http://wiki.munki.googlecode.com/git/images/mwa_inventory.jpg)