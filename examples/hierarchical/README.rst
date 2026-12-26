hierarchical: A hierarchical package (code under src/)
======================================================

This is a project that keeps its code under a ``src/`` subfolder:

* ``name`` is given explicitly in ``setup.py``

* module + submodule in ``src/hierarchical/`` -> ``packages`` is properly set to ``['hierarchical', 'hierarchical.submodule']``

* ``version``, ``keywords``, etc comes from ``src/hierarchical/__init__.py`` (``download_url`` mentions ``{version}``)

* an ``entry_points.ini`` file is used to specify some entry points

* a ``README.rst`` file partially used as ``long_description``

.. [[end long_description]]


This part will be ignored for setup.py ``long_description``, due to ``[[end long_description]]`` hidden token above (see the source of this README)

* project layout is::

    |-- LICENSE.txt
    |-- README.rst
    |-- entry_points.ini
    |-- requirements.txt
    |-- setup.py
    |-- src/
        |-- hierarchical/               # Python module under src/
            |-- __init__.py             # Definitions are taken from here
            |-- submodule/              # Submodule shows up in 'packages'
                |-- __init__.py


* ``setup.py`` contents::

    from setuptools import setup


    setup(
        name="hierarchical",
        setup_requires=["setupmeta"],
    )


* ``src/hierarchical/__init__.py`` contents::

    """
    A hierarchical package (code under src/, tests under tests/)

    keywords: hierarchical, package
    author: Someone someone@example.com
    """

    __version__ = "1.0.0"
    __url__ = "https://github.com/codrsquad"
    __download_url__ = "archive/{version}.tar.gz"


    def main():
        pass


* for the output of ``explain`` and other commands, see `expected.txt <expected.txt>`_
