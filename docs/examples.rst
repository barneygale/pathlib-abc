Examples
========

ZipPath
-------

This example implements :class:`pathlib_abc.ReadablePath` for files and
directories in an open ZIP archive.

.. literalinclude:: examples/zippath.py
   :language: python

Save the implementation as ``zippath.py``. The following session creates an
archive in memory, then lists its members, reads a file, and finds text files
in nested directories.

.. code-block:: pycon

   >>> from io import BytesIO
   >>> from zipfile import ZipFile
   >>> from pathlib_abc import vfspath
   >>> from zippath import ZipPath
   >>> data = BytesIO()
   >>> with ZipFile(data, 'w') as archive:
   ...     archive.writestr('docs/guide.txt', 'Read me!')
   ...     archive.writestr('docs/guides/intro.txt', 'A guide.')
   ...
   >>> with ZipFile(data) as archive:
   ...     root = ZipPath(zip_file=archive)
   ...     print(sorted(path.name for path in (root / 'docs').iterdir()))
   ...     print((root / 'docs' / 'guide.txt').read_text(encoding='utf-8'))
   ...     print(sorted(vfspath(path) for path in root.glob('**/*.txt')))
   ...
   ['guide.txt', 'guides']
   Read me!
   ['docs/guide.txt', 'docs/guides/intro.txt']
