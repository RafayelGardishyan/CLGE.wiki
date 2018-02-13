## Creating plugins for CLGE
[[plugin template]](https://github.com/RafayelGardishyan/CLGE/blob/master/SamplePlugin.zip)

To make a plugin for CLGE the only dependencies are:
1. Download the plugin template
2. Unzip it
3. Make changes in ``plugin.py`` or make your own files (don't forget to add your changes to ``__init__.py``, and if you use external packages, add them to ``packages.json``)
4. Make sure you didn't change setup.py and you have ``from . import setup`` in your ``__init__.py``
5. Compress your plugin into an archive (only ``.zip`` format)
6. Distribute (You can also do a pull request to the plugins branch of CLGE repo)

## Rules:
There's only one rule:
* It is not allowed to distribute viruses.