## Download the CatSim Python code
_(not required if you only use the executable version)_

_(Supported OS: Windows 7 and Windows 10 64-bit; Linux 64-bit, Mac OS 13.5)._

You can download the software as Python code and associated data files via git. 

If you're familiar with git, use:
```
git clone https://github.com/xcist/main.git
```

If you're unfamiliar with git, you might find the [GitHub Desktop](Installing-GitHub-Desktop-for-Windows) helpful.

## Setup CatSim
Choose one of the following options to setup your CatSim project. This should be the setup that you plan to work in for running CatSim.

### Option 1a - VSCode (Visual Studio Code)
* Install VSCode: https://code.visualstudio.com/download
* Open VSCode, install Python Extensions
* Open your Python file in VSCode, from the bottom right, select your Python interpreter

### Option 1b - PyCharm
* From the CatSim directory, create a new PyCharm project. 
* When prompted that files exist in the directory, choose "Create from existing sources"

![pycharm-existing-directory.png](./images/pycharm-existing-directory.png)

#### Add python packages
* Install the following public python packages:
  * numpy
  * scipy
  * matplotlib

* Under the File menu, select Settings.  
* In the Settings dialog, expand the "Project:<name>" section and click on Project Interpreter.

![pycharm-setup-interpreter.png](./images/pycharm-setup-interpreter.png)

* You will see a list of Python packages which initially may include only pip and setuptools.
* Click the + on the right to add a package.  The Available Packages dialog displays.

![pycharm-install-packages.png](./images/pycharm-install-packages.png)

* Find the package you need (e.g. numpy) in the list by scrolling or by typing its name in the search bar.
* Click the Install Package button.
* Repeat for each package. You do not need to wait for the previous one to finish.
* You can close the Available Packages dialog.
* There may be a short delay while the requested packages and any of its dependencies are loaded.  It should soon appear on the list of packages.
* Click OK on the settings dialog.

When the packages have all been installed the list of packages will look like:

![pycharm-installed-catsim-dependencies.png](./images/pycharm-installed-catsim-dependencies.png)

### Option 2 - CatSim installation - Command line
See https://packaging.python.org/en/latest/tutorials/installing-packages/ for more details about installing packages from the command-line.

If you are behind a corporate firewall, you may need to add proxy variable arguments on the pip install command-line.

In a Python command window, navigate to the CatSim directory and type:
```
pip install . --use-feature=in-tree-build
```
If you don't have administrator rights on the account, you can try:
```
pip install . --user --use-feature=in-tree-build
```

### Option 3 - Install directly from PyPI server
CatSim is now hosted on the PyPI server at https://pypi.org/project/gecatsim/.
To install it on your computer, it is recommended to create a virtual environment and then run this command:
```
pip install gecatsim
```


## Test CatSim

Run one or more of the example programs to confirm that you have the python dependencies setup correctly.

### Option 1 - Pycharm

* Right click on the ```examples/Sim_Sample.py``` file and click Run 'Sim_Sample'.

Output will be written to the Run window. A plot window will be opened. Click to close it after review.

![catsim-sim-sample-result.png](./images/catsim-sim-sample-result.png)

### Option 2 - Command line

```commandline
cd examples
python Sim_Sample.py
```

Sample output (times may vary)
```
Airscan
Scan sim time: 1.3 s
Offset scan
Scan sim time: 0.3 s
Phantom scan
in C> Preparing to allocate memory for material volume data...
in C> Allocated memory for image volume for material  1
in C> Copying data for material  1 into C memory...in C>  done.
in C> Allocated memory for image volume for material  2
in C> Copying data for material  2 into C memory...in C>  done.
in C> Allocated a total of      8 MB.
Simulated view 5/50, time: 8.9 s
Simulated view 10/50, time: 18.0 s
Simulated view 15/50, time: 28.1 s
Simulated view 20/50, time: 37.8 s
Simulated view 25/50, time: 45.9 s
Simulated view 30/50, time: 54.1 s
Simulated view 35/50, time: 63.1 s
Simulated view 40/50, time: 72.8 s
Simulated view 45/50, time: 82.2 s
Simulated view 50/50, time: 90.3 s
Scan sim time: 90.3 s
Prep view
Simulation is done
```
A plot window will open up. Close it to finish the program.

## Updating CatSim

If you are using PyCharm, you can update the code and then rerun.

If you are using the command-line, rebuild catsim before rerunning. This will update your installed version of catsim-xcist.
```commandline
pip install . --use-feature=in-tree-build
```

If you are using the PyPI installation, you can run this command to upgrade:
```
pip install -U gecatsim
```

If you have changes to share back to GitHub, create a branch and the submit a GitHub pull request.
Please increment the version in setup.py and catsim/__init__.py.

### Data file search paths

CatSim will look in the following locations for data files, including config, phantoms, materials, etc.

* A file matching the name as written.
* A file matching the name as written with the default extension for the type of file.
* A list of extra search paths. The paths will be searched recursively.
  * A file that matches the name as written in the search path.
  * A file that matches the name as written in the search path with the default extension for the type of file.
  * A file that matches the name as written in a subdirectory with the file type key (e.g. cfg, phantom, etc.)
  * A file that matches the name as written in a subdirectory with the file type key and the default extension.
* The path to the catsim code directory. This path will be searched recursively.
  * A file that matches the name as written in the default path.
  * A file that matches the name as written in the default path with the default extension for the file type.

The extra search paths can be defined by creating a file called .catsim. This file can be placed in the directory where you are running main catsim file (e.g. examples).
The .catsim file can also be placed in the user's home directory.

If you write your own python script, you can also call the add_search_path function with code like:

```python
import gecatsim as xc
##--------- Initialize
my_path = xc.pyfiles.CommonTools.my_path
# add any additional search directories
my_path.add_search_path("my-experiments")
```
