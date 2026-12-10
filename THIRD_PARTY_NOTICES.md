# Third-Party Notices

MindVault uses third-party software and graphical resources distributed under their respective licenses.

## 1. Python

- Version: 3.12.10
- Distribution: conda-forge
- License: Python Software Foundation License
- Website: https://www.python.org/
- License file: `licenses/Python.txt`

## 2. PySide6 Essentials

- Version: 6.12.0
- Project: Qt for Python
- Licensing option intended for distribution: LGPL-3.0-only
- Website: https://doc.qt.io/qtforpython-6/
- Source repository: https://code.qt.io/cgit/pyside/pyside-setup.git/

License files:

- `licenses/LGPL-3.0.txt`
- `licenses/GPL-3.0.txt`

## 3. Shiboken6

- Version: 6.12.0
- Project: Qt for Python
- Licensing option intended for distribution: LGPL-3.0-only
- Website: https://doc.qt.io/qtforpython-6/
- Source repository: https://code.qt.io/cgit/pyside/pyside-setup.git/

License files:

- `licenses/LGPL-3.0.txt`
- `licenses/GPL-3.0.txt`

## 4. SQLite

- Version: 3.49.2
- License status: Public domain
- Website: https://www.sqlite.org/
- Copyright information: https://www.sqlite.org/copyright.html
- Information file: `licenses/SQLite.txt`

## 5. Lucide Icons

- Project: Lucide
- Licenses: ISC and MIT, as applicable
- Website: https://lucide.dev/
- Source repository: https://github.com/lucide-icons/lucide
- License file: `licenses/Lucide.txt`

The 23 SVG icons used in MindVault were compared against
the official Lucide repository, including version 0.468.0.

21 icons matched the upstream files exactly.
Two icons contain minor SVG geometry or formatting differences.

The applicable copyright notices and license texts are
preserved in licenses/Lucide.txt.

## 6. Qt Framework

- Version: 6.12.0
- Licensing option intended for distribution: LGPL-3.0
- Website: https://www.qt.io/
- Source repository: https://code.qt.io/cgit/qt/

Bundled Qt modules include:

- QtCore
- QtGui
- QtWidgets
- QtNetwork
- QtDBus
- QtSvg
- QtPrintSupport

The application also includes Qt platform, image format,
icon engine, style, network and TLS plugins.

License files:

- `licenses/LGPL-3.0.txt`
- `licenses/GPL-3.0.txt`

Additional licensing and attribution materials are available
in the `licenses/qt/` directory.

These materials were collected from the official Qt 6.12.0
and Qt for Python 6.12.0 source distributions.

The collection preserves upstream license texts, copyright
notices and third-party attribution metadata.

Not all components documented in these source distributions
are necessarily included in the MindVault macOS application.

Additional third-party components included in Qt are subject
to their respective licenses and copyright notices.

Official licensing information:

- https://doc.qt.io/qt-6/licensing.html
- https://doc.qt.io/qt-6/licenses-used-in-qt.html

## 7. OpenSSL

- Version: 3.5.0
- Distribution: conda-forge
- License: Apache License 2.0
- Website: https://www.openssl.org/
- License file: `licenses/OpenSSL.txt`

Bundled libraries:

- libssl.3.dylib
- libcrypto.3.dylib

## 8. bzip2

- Version: 1.0.8
- Distribution: conda-forge
- License: bzip2 license
- Website: https://sourceware.org/bzip2/
- License file: `licenses/bzip2.txt`

Bundled library:

- libbz2.dylib

## 9. liblzma (XZ Utils)

- Version: 5.8.1
- Distribution: conda-forge
- License: BSD Zero Clause License (0BSD)
- Website: https://tukaani.org/xz/

License files:

- `licenses/liblzma-COPYING.txt`
- `licenses/liblzma-0BSD.txt`

Bundled library:

- liblzma.5.dylib

This software includes code from XZ Utils.

## 10. zlib

- Version: 1.3.1
- Distribution: conda-forge
- License: Zlib License
- Website: https://zlib.net/
- License file: `licenses/zlib.txt`

Bundled library:

- libz.1.dylib

## 11. PyInstaller

- Version: 6.22.3
- License: GPL-2.0-or-later with Bootloader Exception,
  with certain files licensed under Apache License 2.0.
- Website: https://pyinstaller.org/
- Source repository: https://github.com/pyinstaller/pyinstaller
- License file: `licenses/PyInstaller.txt`

PyInstaller is used to package MindVault as a standalone
desktop application.

The PyInstaller bootloader exception permits the distribution
of applications under their own respective licenses.

## 12. Distribution Compliance

The third-party components remain subject to their respective licenses and copyright notices.

Before binary distribution, the final application package must be reviewed to identify all bundled dependencies, applicable license texts, copyright notices, corresponding source code requirements and library replacement requirements.

Third-party source archive information is documented in
`licenses/THIRD_PARTY_SOURCES.md`.

Additional Qt licensing information:

- https://doc.qt.io/qt-6/licensing.html
- https://doc.qt.io/qtforpython-6/licenses.html
- https://www.qt.io/development/open-source-lgpl-obligations

## 13. MindVault

The third-party licenses listed in this document do not constitute a license grant for the original proprietary components of MindVault.