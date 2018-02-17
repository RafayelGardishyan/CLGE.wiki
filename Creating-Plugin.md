## Creating plugins for CLGE
[[plugin template]](https://github.com/RafayelGardishyan/CLGE/blob/master/SamplePlugin.zip)

[RJCB: Minimal example would be helpful]

To make a plugin for CLGE you need to:
1. Download the plugin template [RJCB: How? Example]
2. Unzip it
3. Make changes in ``plugin.py`` or make your own files (don't forget to add your changes to ``__init__.py``, and if you use external packages, add them to ``packages.json``) 
4. Make sure you didn't change setup.py and you have ``from . import setup`` in your ``__init__.py``
5. Compress your plugin into an archive (only ``.zip`` format) [RJCB: distribution of plugins is a different topic than creating plugins, suggest to either remove or create a different page for it]
6. Distribute (You can also do a pull request to the CLGE repo) [RJCB: distribution of plugins is a different topic than creating plugins, suggest to either remove or create a different page for it]

## Rules: 
There's only one rule:
* It is not allowed to distribute viruses. [RJCB: remove, breaking the law is known to be illegal]