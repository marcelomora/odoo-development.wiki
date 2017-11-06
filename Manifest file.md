The manifest file serves to both declare a python package as an Odoo module, and to specify a number of module metadata.

> Read more in [http://odoo-80.readthedocs.org/en/latest/reference/module.html](http://odoo-80.readthedocs.org/en/latest/reference/module.html)

It is a file called __openerp__.py and contains a single Python dictionary, each dictionary key specifying a module metadatum.

```
# -*- coding: utf-8 -*-
{
	'name' : 'module_name',
	'summary' : 'short_description',
	'version' : '1.0',
	'description' : "reStructuredText_description",
	'author' : 'author_name',
	'website' : 'author_website',
	'license' : 'AGPL-3',
	'category' : 'Uncategorized',
	'depends' : [ 'base' ],
	'data' : [
		'security/module_name.xml',
		'security/ir.model.access.csv'
	],
	'demo' : ['demo/demo.xml'],
	'auto_install' : False,
```

```
	<!-- undocumented -->

	'maintainer': 'OpenERP SA',
	'website': 'https://www.domain.com',
	'url': 'http://launchpad.net/openerp-costa-rica',
    'contributors': [ 'Nombre Mostrado <nombre@dominio.com>' ],

    'application': True,
    'installable': True,
    'active': False,
    'sequence': 10,
	"certificate": False,
	'complexity': 'easy',

	'css': [ 'static/src/css/style.css' ],
	'js': [ 'static/src/css/script.js' ],
	'images': [ 'images/src/img/image.png' ],

	'icon': 'static/src/img/icon.png',

	'qweb': [ 'static/src/xml/report.xml' ],
	'test': [ 'test/test_file.yml' ],
    'init_xml': [ 'data/account.account.type.csv' ],
    'external_dependencies' : { 'python' : ['ldap'] },
}
```

## Manifest fields

* **name** *(str, **required**)*: The human-readable name of the module.
* **version** *(str)*: This module’s version, should follow semantic versioning rules.
* **description** *(str)*: Extended description for the module, in reStructuredText.
* **author** *(str)*: Name of the module author.
* **website** *(str)*: Website URL for the module author.
* **license** *(str, **defaults:** AGPL-3)*: Distribution license for the module.
* **category** *(str, **default:** Uncategorized)*: Classification category within Odoo, rough business domain for the module. 
	- Red more in [about odoo categories](https://github.com/odoo/odoo/blob/master/openerp/addons/base/module/module_data.xml).
* **depends** *(list(str))*: Odoo modules which must be loaded before this one, either because this module uses features they create or because it alters resources they define.
	* When a module is installed, all of its dependencies are installed before it. Likewise during modules loading.
* **data** *(list(str))*: List of data files which must always be installed or updated with the module. A list of paths from the module root directory
* **demo** *(list(str))*: List of data files which are only installed or updated in demonstration mode.
* **auto_install** *(bool, **default:** False)*: If True, this module will automatically be installed if all of its dependencies are installed.
	* It is generally used for “link modules” implementing synergic integration between two otherwise independent modules.
	* For instance sale_crm depends on both sale and crm and is set to auto_install. When both sale and crm are installed, it automatically adds CRM campaigns tracking to sale orders without either sale or crm being aware of one another

## Module categories (*ir.module.category*)

> [https://github.com/odoo/odoo/blob/master/openerp/addons/base/module/module_data.xml](https://github.com/odoo/odoo/blob/master/openerp/addons/base/module/module_data.xml)

* **Technical Settings** (*module_category_hidden*)
* **Localization** (*module_category_localization*)
    * **Account Charts** (*module_category_localization_account_charts*)
* **Customer Relationship Management** (*module_category_customer_relationship_management*): Manage relations with prospects and customers using leads, opportunities, requests or issues.
* **Sales** (*module_category_sales_management*): Helps you handle your quotations, sale orders and invoicing.
* **Project** (*module_category_project_management*): Helps you manage your projects and tasks by tracking them, generating plannings, etc...
* **Knowledge** (*module_category_knowledge_management*): Lets you install addons geared towards sharing knowledge with and between your employees.
* **Warehouse** (*module_category_warehouse_management*): Helps you manage your inventory and main stock operations: delivery orders, receptions, etc.
* **Manufacturing** (*module_category_manufacturing*): Helps you manage your manufacturing processes and generate reports on those processes.
* **Invoicing &amp; Payments** (*module_category_account_voucher*): Allows you to create your invoices and track the payments. It is an easier version of the accounting module for managers who are not accountants.
* **Accounting &amp; Finance** (*module_category_accounting_and_finance*): Helps you handle your accounting needs, if you are not an accountant, we suggest you to install only the Invoicing.
* **Purchases** (*module_category_purchase_management*): Helps you manage your purchase-related processes such as requests for quotations, supplier invoices, etc...
* **Human Resources** (*module_category_human_resources*): Helps you manage your human resources by encoding your employees structure, generating work sheets, tracking attendance and more.
* **Extra Tools** (*module_category_tools*): Lets you install various interesting but non-essential tools like Survey, Lunch and Ideas box.
* **Marketing** (*module_category_marketing*): Helps you manage your marketing campaigns step by step.
* **Point of Sale** (*module_category_point_of_sale*): Helps you get the most out of your points of sales with fast sale encoding, simplified payment mode encoding, automatic picking lists generation and more.
* **Advanced Reporting** (*module_category_report_designer*): Lets you install various tools to simplify and enhance Odoo's report creation.
* **Specific Industry Applications** (*module_category_specific_industry_applications*)
* **Website** (*module_category_website*)
* **Theme** (*module_category_theme*)
* **Administration** (*module_category_administration*)
* **Usability** (*module_category_usability*)

## Application base groups (*res.groups*)

> [https://github.com/odoo/odoo/blob/master/openerp/addons/base/module/module_data.xml](https://github.com/odoo/odoo/blob/master/openerp/addons/base/module/module_data.xml)

| id | category_id |
| --- | --- |
| group_erp_manager | module_category_administration |
| group_system | module_category_administration |
| group_user | module_category_human_resources |
| group_multi_company | module_category_usability |
| group_multi_currency | module_category_usability |
| group_no_one | module_category_usability |
| group_sale_salesman | module_category_sales_management |
| group_sale_manager | module_category_sales_management |