After downloading the .zip file, un-zip it to a folder of your choice (e.g. I put it directly in C:). Please rename the top-level extracted folder to simply CatSim (it might be named CatSim-master, or CatSim-master (1), or the like). 

You can browse to that folder, browse to the EXE subdirectory, and double-click on catsim.exe. This should open a command window and run an example simulation. However, if an error occurs, the command window might automatically close.

Therefore, it's preferable to first open a command window, then run the executable.
1. Type "command" into Windows search, then pin "Command prompt" to your Start menu and/or Taskbar, as you prefer.
1. Click the "Command prompt" icon to open a command window.
1. Change directory to the path for the Windows executable (example below).
1. Type "catsim" (the filename of the executable).
1. There will be a pause for several seconds as the code initializes, then the simulation should run (example output below).
1. The warning message about "The MATPLOTLIBDATA environment variable..." is expected and can safely be ignored.
1. When the simulation is complete, a plot should open.
1. Close the plot, and press a key when prompted. After several seconds, you should get a command prompt.

Example:

>Note that your command prompt, to the left of the '>', will be different from mine, shown in this example.
>Also, the path to the executable (to the right of the '>' in the first line), depends on where you unzipped the executable code that you downloaded.

    C:\Users\200003237>cd C:\CatSim-master\EXE
    C:\CatSim-master\EXE>catsim
    c:\users\302017896\miniconda3\lib\site-packages\PyInstaller\loader\pyimod03_importers.py:493: MatplotlibDeprecationWarning:
    The MATPLOTLIBDATA environment variable was deprecated in Matplotlib 3.1 and will be removed in 3.3.
    Airscan
    Loading GEANT4/EDLP97 cross section database...compton..rayleigh..photo..scatter..form..done
    Scan sim time: 3.9 s
    Offset scan
    Scan sim time: 0.3 s
    Phantom scan
    in C> Preparing to allocate memory for material volume data...
    in C> Allocated memory for image volume for material  1
    in C> Copying data for material  1 into C memory...in C>  done.
    in C> Allocated memory for image volume for material  2
    in C> Copying data for material  2 into C memory...in C>  done.
    in C> Allocated a total of      2 MB.
    Simulated view 10/100, time: 1.7 s
    Simulated view 20/100, time: 3.0 s
    Simulated view 30/100, time: 4.4 s
    Simulated view 40/100, time: 5.7 s
    Simulated view 50/100, time: 7.0 s
    Simulated view 60/100, time: 8.4 s
    Simulated view 70/100, time: 9.7 s
    Simulated view 80/100, time: 11.0 s
    Simulated view 90/100, time: 12.4 s
    Simulated view 100/100, time: 13.7 s
    Scan sim time: 13.7 s
    Prep view
    Simulation is done
    
    Press any key to continue . . .
    
    C:\CatSim-master\EXE>

---

> **Once complete, you may ask: What happened? What were the inputs and outputs? How do I know it really worked?**
>
> You can find answers to those questions and more here: [Viewing XCIST image files using ImageJ](https://github.com/xcist/documentation/wiki/Viewing-XCIST-image-files-using-ImageJ).

