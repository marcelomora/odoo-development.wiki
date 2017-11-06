## The module ``__openerp__.py``

```python
    'uninstall_hook': 'uninstall_hook'
```

## The module ``__init__.py``

```python
from logging import getLogger
_logger = getLogger(__name__)


def uninstall_hook(cr, registry):
    """ Clear uneccesary SQL procedures and triggers """

    _logger.debug('Proccessing uninstallation hook')

    cr.execute("""
        DROP FUNCTION IF EXISTS MY_PROCEDURE() CASCADE;
    """)
```

## Calling hooks

Hooks will be called from ``openerp\modules\loading.py`` code file:

### Line 150

```python
new_install = package.state == 'to install'
if new_install:
    py_module = sys.modules['openerp.addons.%s' % (module_name,)]
    pre_init = package.info.get('pre_init_hook')
    if pre_init:
        getattr(py_module, pre_init)(cr)
```

### Line 188

```python
if new_install:
    post_init = package.info.get('post_init_hook')
    if post_init:
        getattr(py_module, post_init)(cr, registry)
```

### Line 421

```python
modules_to_remove = dict(cr.fetchall())
if modules_to_remove:
    pkgs = reversed([p for p in graph if p.name in modules_to_remove])
    for pkg in pkgs:
        uninstall_hook = pkg.info.get('uninstall_hook')
        if uninstall_hook:
            py_module = sys.modules['openerp.addons.%s' % (pkg.name,)]
            getattr(py_module, uninstall_hook)(cr, registry)
```