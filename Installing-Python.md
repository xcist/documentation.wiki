# Setting up from scratch.
Although there are many ways to set up a Python development environment, here is one way which we believe may be relatively low effort and error-proof.  We recommend using Python 3.  These instructions were written for Python 3.7, but may work for later versions as well.

## Install Python
Follow the instructions for [downloading and installing Python](https://www.python.org/downloads/).  We recommend using Python 3.7 or one of its 3.7.x maintenance releases.  

Click the box to "Add Python 3.7 to PATH."  Install with the default options rather than the custom installation.

## Install PyCharm
Follow the instructions for [downloading and installing PyCharm](https://www.jetbrains.com/pycharm/download/), getting the free Community Edition.  NOTE:  We will not use PyCharm for Anaconda for the time being.  It seems to have some issues running with corporate firewalls.

We suggest selecting all options:
* Create Desktop Shortcut
* Update context menu
* Create Associations -- yes unless you also have another Python environment on the same computer
* Update PATH variable

Reboot your computer after installing PyCharm.

## Run PyCharm

Double click on the PyCharm icon on your desktop.  If you are asked about importing settings, choose "Do not import settings" unless you know that you have previous settings that you want to use.  You will then be asked for your preferred color scheme.  

PyCharm may then fail to get the list of available plugins online.  We will fix that later. 

Click on "Start using PyCharm."  

When the "Welcome to PyCharm" dialog is shown, click on Configure -> Settings.

On the "Settings for New Projects" dialog, expand the Appearance & Behavior section, then the System Settings section, then click on HTTP Proxy.  

In the HTTP Proxy dialog, select "Manual proxy configuration."  Then enter these settings:
* HTTP (radio button)
* Host name: proxy.research.ge.com
* Port number: 8080
* No proxy for: localhost,127.0.0.1,.ge.com
* Proxy authentication:  leave unchecked

Click OK on the Settings dialog.

**Restart PyCharm.**  This is not documented, but it seems necessary for the proxy settings to take effect.

Back on the "Welcome to Pycharm" dialog, click on "Create New Project."

* You may periodically get dialogs about "Untrusted Server's Certificate."  Just click on "Accept."  (A solution to this is being sought." *

In the New Project dialog:

Create a new Location for your project by editing the provided path.

Expand the Project Interpreter section.  The dialog may be filled out with these defaults:
* Select the radio button for "New environment using" and choose "Virtualenv".
* Location should be filled in automatically.
* Base interpreter should also be filled in automatically for where you have installed python.exe.

Check the boxes to "Inherit global site-packages" and "Make available to all projects."

Click "Create."

PyCharm should start with your new project.

Under "Project" on the left panel, write-click on your project, choose New -> Python File.  Give the file a name.  (You don't need to add .py.  This is added automatically.

Click on Add Configuration...  near the top right.  In the pop-up dialog, click the + near the top left, then Python.

Give a Name to your configuration.  Set the Script Path to the Python file you created above.  The Python interpreter should already be filled in.  Click OK.

The green arrow ("play button") near the top left should now run your Python file.  Enter any Python code.

If you are trying to include a Python package that is not loaded, you will need to install it.  For example, you may need to install numpy:
* Under the File menu, select Settings.  In the Settings dialog, expand the "Project:<name>" section and click on Project Interpreter.
* You will see a list of Python packages which initially may include only pip and setuptools.
* Click the + on the right to add a package.  The Available Packages dialog displays.
* Find the package you need (e.g. numpy) in the list by scrolling or by typing its name in the search bar.
* Click the Install Package button.
* You can close the Available Packages dialog.
* There may be a short delay while the requested package is loaded.  It should soon appear on the list of packages.
* Click OK on the settings dialog.

---------------------------

## Install Anaconda (SAVE IN CASE WE SWITCH TO THIS).
Follow the instructions for [downloading and installing Anaconda](https://docs.anaconda.com/anaconda/install/).  Follow the instructions and download Anaconda for Python 3.7.  
* Make sure you choose your appropriate platform (e.g. Windows, Mac, etc.).
* Select installing for "Just Me."
* To simplify finding specific files later, install in a simple location such as C:\anaconda3 (for Windows) rather than the default longer path.  Note the instructions not to install in a path that includes spaces in the name. 
* Accept the installation defaults (not adding Anaconda to your PATH, but registering Anaconda as your default Python).

The installation of Anaconda may take 10-30 minutes depending on the speed of your computer.

# Original Text

At a minimum, you will need:

1. The Python language itself.

2. Several libraries:
- NumPy
- ... (others will be added as the project progresses)

3. (optional but recommended for developers) An integrated development environment (IDE). This is a fancy editor that makes code development more efficient.

**Some installation options**

There are a multitude of ways to install Python; advanced developers might have their own favorite tools that work fine with XCIST. Here are some options for newbies.

*A la carte installation:* From Python.org you can download Python itself, and then separately install the packages that you need. This might rersult in the most compact installation, but you might need to download several packages seperately.

Here's what worked for me (Paul FitzGerald). Thanks for advice from Brion Sarachan! I installed for Windows, but Linux installations of the same tools are also available from the links below.

*A more comprehensive installation* One alternative is to install Anaconda, which includes Python and a large number of common packages and tools. Compared to the *al la carte* option, Anaconda is easier to set up but takes a while (hands off) and results in a lot of stuff installed (i.e. GB on your disk). 
For a straightforward installation, [installing Anaconda](https://www.anaconda.com/distribution/) seems like a good choice.
I'm not sure of the differences between the 2.7 and 3.7 versions. I installed [Anaconda version 3.7 for Windows](https://repo.anaconda.com/archive/Anaconda3-2019.03-Windows-x86_64.exe). Here's [Anaconda version 3.7 for Linux](https://repo.anaconda.com/archive/Anaconda3-2019.03-Linux-x86_64.sh).

*Even more comprehensive installation (for developers)* Anaconda comes with several IDEs. Another IDE, PyCharm, is quite popular.
I installed a new [version of PyCharm that works specifically with Anaconda](https://www.jetbrains.com/pycharm/promo/anaconda/); here is the [version for Windows](https://www.jetbrains.com/pycharm/download/download-thanks.html?code=PCC&platform=windowsAnaconda) and here is the [version for Linux](https://www.jetbrains.com/pycharm/download/download-thanks.html?platform=linuxAnaconda&code=PCC).

Then, run Pycharm.

_**Note:**_ If you're behind a firewall, you might get an [error message like this](PyCharm-error-message-01.png). You might need to change your proxy setting - contact your system administrator for the correct settings. The place to change it (in PyCharm) is File -> Settings... -> Appearance & Behavior -> System Settings -> HTTP Proxy.
After changing the settings, you can test using the "Check Connection" button. You might then get an [error message like this](PyCharm-error-message-02.png). I clicked "Accept" and all was good.

I then went to Help -> Getting Started. There are videos and tutorials to help you get started with Python and PyCharm.

Please feel free to add to this page if you have different suggestions!
