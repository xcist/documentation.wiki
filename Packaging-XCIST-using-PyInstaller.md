# Introduction

We would like it to be as easy as possible for users to install XCIST.  For this reason, we have been investigating the use of [PyInstaller](https://www.pyinstaller.org), which "freezes (Pachages) Python applications into standalone executables" under all common operating systems.

For the most part PyInstaller seems to work well.  However, we have identified a couple of issues and limitations for its use on XCIST.

# Limitations
## Use of ctypes

PyInstaller attempts to automatically trace dependent files in a Python application and package them up into a convenient executable.  However, there are some [limitations when PyInstaller searches for dependencies in a Python application which uses ctypes](https://pyinstaller.readthedocs.io/en/stable/feature-notes.html), which XCIST does.
- Included compiled libraries must be referenced by bare filenames (e.g. no leading paths).
- Included libraries must be represented by literal strings, not variables.

This can be handled by code such as this, which loads the compiled CatSim library for either Windows or Linux:
```
if os.name == "nt":
    c = cdll.LoadLibrary("libcatsim64.dll")
else:
    c = cdll.LoadLibrary("libcatsim.so")
```

## Single file vs. single folder

By default, PyInstaller generates a **single folder** which contains an executable along with its dependencies.  PyInstallaer also has an option for generating a **single file** executable which contains compressed copies of its dependencies actually within that file.  In early experiments (i.e. attempting to build an executable of the GetMu function), we can successfully using PyInstaller to generate the **single folder** output format.  Unfortunately the **single file** format results in an executable that freezes and does not complete execution.  We have not yet determined what causes this issue.

## Unknown hardware / OS dependency

In packaging convenient executables for users, there will need to be separate executables for Windows, Linux, and Mac.

We have successfully run GetMu and the compiled CatSim library, and packaged it using PyInstaller as described above, on a couple of models of Dell laptops including a Dell Precision 5530.  However, we get errors when running on an HP Z840.  The operating system is identical between the two cases:  Windows 10 Pro, 64-bit, version 1809.  We have not yet identified the cause of this difference.
