# Introduction

We would like it to be as easy as possible for users to install XCIST.  For this reason, we have been investigating the use of [PyInstaller](https://www.pyinstaller.org), which "freezes (Pachages) Python applications into standalone executables" under all common operating systems.

For the most part PyInstaller seems to work well.  However, we have identified a couple of issues and limitations for its use on XCIST.

# Use of ctypes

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

