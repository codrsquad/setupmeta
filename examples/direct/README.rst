direct: A package implemented by one direct (not under src/) module folder
==========================================================================

This is your typical small project, with:

* ``name`` is given explicitly in ``setup.py``

* one ``direct/__init__.py`` module (simple module folder) -> ``packages`` is properly set

* ``version``, ``keywords``, etc comes from ``direct/__init__.py`` (``download_url`` in ``direct/__init__.py`` mentions ``{version}``)

* an ``entry_points.ini`` file is used to specify some entry points

* a ``README.rst`` file partially used as ``long_description``


.. [[end long_description]]


This part will be ignored for setup.py ``long_description``, due to ``[[end long_description]]`` hidden token above (see the source of this README)

* project layout is::

    |-- LICENSE.txt
    |-- README.rst
    |-- MANIFEST.in
    |-- direct/                     # Python module as subfolder
    |   |-- __init__.py             # Definitions are taken from here
    |   |-- some_submodule/
    |       |-- __init__.py
    |-- entry_points.ini
    |-- requirements.txt
    |-- setup.py


* ``setup.py`` contents::

    from setuptools import setup


    setup(
        name="direct",
        setup_requires=["setupmeta"],
    )


* ``direct/__init__.py`` contents::

    """
    A package implemented by one direct (not under src/) module folder

    keywords: direct, package
    author: Someone someone@example.com
    """

    __version__ = "1.0.0"
    __url__ = "https://github.com/codrsquad/simple"
    __download_url__ = "https://github.com/codrsquad/simple/archive/{version}.tar.gz"


    def main():
        pass


* for the output of ``explain`` and other commands, see `expected.txt <expected.txt>`_
