Odoo modules must be built according to MVC architecture, its models, views and controllers must be stored in their respective folders: models, views, controllers.

All static files and web resources must be stored in folder named static, in which there will be specific folders for each type of resource.

Other types of resources also have their own folders, like the wizards, reports, translations, etc...

Below is the most common folder structure: 

```
├───controllers         # MVC controllers, included for web, that will be added.
├───data                # Files with required data for module.
├───demo				# Demo and unit test population data.
├───doc                 # reStructuredText for technical documentation.
├───i18n                # Translation files.
├───models              # MVC models that will be added to ERP.
├───report              # Report definitions, their views and source codes.
├───security            # Declaration of groups and access rights.
├───static              # Static files used in module.
│   ├───description     # Description shown on module configuration screen.
│   ├───lib             # Files from others used in module.
│   └───src             # Web design resource files.
│       ├───css         # Cascade Style Sheets.
│       ├───img         # Images used in web design.
│       ├───js          # Javascript files.
│       └───xml         # XML templates used in web design.
├───test                # Automated YAML Tests.
├───tests               # Test files written in Python.
├───views               # MVC views (forms,lists), menus and actions.
└────wizard             # Wizards to interactive sessions with the user.
```

Module structure also include next two files:

```
├───__openerp__.py		# Module manifest file.
└───__init__.py			# Module entry point.
```

## i18n

Stores Portable object files (.po) as used by php gettext 

## secutity

Folder named *security* usually have two files:

* **ir.model.access.csv**
* **[*module_name*]_security.xml**

> Read more in [http://toolkt.com/site/security-in-openerp/](http://toolkt.com/site/security-in-openerp/)

## static/description

Usually have at least two files:

* **index.html** contains module description shown on setup screen.
* **icon.png** 128x128x32 png image shown as module icon.
