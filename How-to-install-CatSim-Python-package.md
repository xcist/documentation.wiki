_(Supported OS: Windows 7 and Windows 10 64-bit; Linux 64-bit, Mac OS 13.5)._
## Option 1: Install by "pip install" command (directly from PyPI server)
####  In your Python command line window or console, run<br>
`pip install gecatsim`

This will install from the PyPI server - https://pypi.org/project/gecatsim/ <br>
Note:
* If you are installing this while behind a company firewall, you might need to specify your company proxy information to the pip command using the "--proxy" option, e.g., pip --proxy <http://your-company-proxy-info> install gecatsim. Ask your IT for your proxy information.
<br><br>
* For linux users, if you are having weird issues with the pre-built library, try to do a local compilation by running `pip install gecatsim --no-binary=:all:`
`

## Option 2 (for developers): Get source code from GitHub.com
### Instructions for downloading source code from GitHub.com
#### 1. Set up [Git](https://docs.github.com/en/get-started/getting-started-with-git/set-up-git) (skip if you already have Git)
#### 2. Clone CatSim repository. In you Git command window:
```
git clone https://github.com/xcist/main.git
```
Or if you're unfamiliar with git, you might find the [GitHub Desktop](https://github.com/apps/desktop) helpful.<br>
#### 3. Install CatSim package. <br>
In a Python command window, navigate to the CatSim main directory and type:
```
pip install .
```
If you don't have administrator rights on the account, you can try:
```
pip install . --user
```
* For linux users, if you are having weird issues with the pre-built library, try to do a local compilation by running `pip install . --no-binary=:all:`


## More information: Structure of the XCIST GitHub organization

#### XCIST repositories

The XCIST GitHub organization includes the following repositories:

* [documentation](https://github.com/xcist/documentation) includes:
  * We are currently using the [Wiki](https://github.com/xcist/documentation/wiki) page of the documentation repository for the XCIST Wiki
  * [Images](https://github.com/xcist/documentation/tree/master/images) used in the Wiki
  

* [main](https://github.com/xcist/main) includes:
  * [README](https://github.com/xcist/main/blob/master/README.md) file with acknowledgements
  * [License](https://github.com/xcist/main/tree/master/licenses) files
  * all code and associated files, including: CatSim simulator Python code, configuration, dose estimation, examples,<br>
C source code and compiled libraries, data, and tests are located within subdirectories in [this Git submodule](https://github.com/xcist/main/tree/master/gecatsim)
   

The following repositories contain phantom files, which can be rather large. We recommend only downloading those that you need.
* [phantoms-NURBS](https://github.com/xcist/phantoms-NURBS)
* [phantoms-polygonal](https://github.com/xcist/phantoms-polygonal)
* [phantoms-voxelized](https://github.com/xcist/phantoms-voxelized)

Files associated with public applications, such as the AAPM Grand Challenge, are located in [this repository](https://github.com/xcist/example)
 

[Back to Main menu](https://github.com/xcist/documentation/wiki)

