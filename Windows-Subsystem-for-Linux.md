This wiki describes how to create a python development environment specifically aimed at Windows users who are otherwise currently unable to use the MIMO components of the python-control library.

Links to the pages referenced when creating this wiki are given in [resources](#5-resources) section at the end.

## 1. Enabling Windows Subsystem for Linux
Press the "Start" button on the lower left hand side of the taskbar and type "turn windows features on or off". Select the highlighted option as shown in the screenshot below.

[[/Images/wslActivate.PNG]]

Once selected press "Okay" and restart your machine.

## 2. Installing Ubuntu
Search for and open the "Windows Store". <br/>

[[/Images/store.PNG]]

Search the Windows Store for "Ubuntu".<br/>

[[/Images/searchUbuntu.PNG]]

Select the "Ubuntu" icon and press "Install" or "Get", dependent on the version of Windows you are using.<br/>

[[/Images/ubuntuInstall.PNG]]

Wait for the program to be downloaded. Once the download has completed search for "Ubuntu" and run the application.<br/>

[[/Images/runUbuntu.PNG]]

The first time you run the Ubuntu application it will first be installed onto your system, once completed you will be prompted to enter a Unix username and password. ** Please note that while entering a password no characters will be displayed in the command prompt, though your keystrokes are being captured.

## 3. Setting up your Linux environment

### 3.1 Installing an X server
The Linux subsystem does not natively support graphical windows. In order to view the user interfaces of programs we run within the subsystem we require an X server such as MobaXterm or Xming. I prefer MobaXterm, it has a free edition and in my opinion has the least hassles. The download link can be found [here ](https://mobaxterm.mobatek.net/download.html).<br/>
Download and install the X server of your choice.

Once installed search for and run the X server, if you chose MobaXterm a window will appear as shown below, keep this window open while you intend to use the subsystem, you may minimize the window.

[[/Images/mobaXterm2.PNG]]

To ensure that the X server starts automatically when running MobaXterm go to the settings tab and chose "Configuration"

[[/Images/mobaSettings.PNG]]

Ensure that the checkbox is selected as shown

[[/Images/mobaXauto.PNG]]

This will ensure that the X server is started automatically whenever you start MobaXterm.

Lastly update your .bashrc file with the following command:

* _echo "export DISPLAY=:0.0" >> ~/.bashrc && source ~/.bashrc_ 

### 3.2 Updating the subsystem
Now before we start installing everything else we will need, it is usually a good idea to update the subsystem. Run the following commands, enter "y" for yes after the second command to allow the system upgrade.

* _sudo apt-get update_<br/>
* _sudo apt-get upgrade_

### 3.3 Installing a web browser
A web browser is required to run Jupyter Notebook.<br/>
Use the following commands to install Chromium:

* _sudo apt install -y chromium-browser_

### 3.4 Installing Anaconda
Run the following command to download the Linux Anaconda installer

* _wget -c `https://repo.anaconda.com/archive/Anaconda3-5.2.0-Linux-x86_64.sh` -P ~/Downloads_

Once the download has finished run the installer with the following command

* _bash ./Downloads/Anaconda3-5.2.0-Linux-x86_64.sh_

Press enter when you receive the first prompt to proceed to the licence agreement.

[[/Images/anaIns2.PNG]]

Continue pressing enter to move through the licence agreement until you are asked to accept it, type in "yes" and press enter to continue with the installation.

[[/Images/anaIns3.PNG]]

Once you have accepted the agreement you will be asked to specify an install location, leaving this blank and pressing enter prompts the installer to the default location, which is recommended.

[[/Images/anaIns4.PNG]]

Finally you will be prompted to prepend the Anaconda installation path to your .bashrc file, this will allow you to run Anaconda without having to type in the install location, so type in "yes" and press enter.

[[/Images/anaIns5.PNG]]

Once the installation is complete restart your bash terminal and update Anaconda with the following command to ensure you have the latest version.

* _conda update conda_

### 3.5 Creating a conda environment
Run the following command to activate conda commands from within your bash shell.

* _conda init bash_

Restart your bash terminal again as indicated.

Create a conda environment using the following command:

* _conda create -n cbtenv_

In this case I have called my environment "cbtenv" due to the fact that we will be installing the python control package in this environment. Having a dedicated environment for this package may be a good idea as it will downgrade the versions of some commonly used python packages which may influence other projects.

Once created activate the environment:

* _conda activate cbtenv_

You will see that a name in parentheses will appear on the command line. Once activated this name should changed from "base" to "cbtenv".

Now install the necessary libraries to your environment as well as Jupyter notebook:

* _conda install numpy scipy sympy matplotlib_
* _sudo apt install jupyter-core_
* _conda install -c conda-forge nb_conda_

Nb_conda exposes your conda environments within Jupyter notebook.

### 3.6 Installing the python-control package

Now that we have an environment we can go ahead and install the python-control package.

* _conda install -c conda-forge slycot_
* _conda install -c conda-forge control_

### 3.7 Launch Jupyter Notebook

With the environment created Jupyter Notebook can be launched with the command

* _jupyter-notebook_

A Jupyter server will be launched and as stated it can be closed by pressing Ctrl+C twice.

[[Images/jupyterLaunch.PNG]]

In a moment or so the Chromium browser will launch

[[Images/jupyter.PNG]]

Creating a new notebook will provide you with two environments to choose from, the "base" Anaconda environment and your custom environment "cbtenv".

Running the MIMO example from the python-control [docs](https://python-control.readthedocs.io/en/0.8.0/generated/control.tf.html)

[[Images/mimo.PNG]]

## 4. Known issues

### 4.1 Bash terminal does not initiate

If the bash terminal does not initiate, ie the terminal stays blank when you run Ubuntu, follow the fix in the following [link](https://superuser.com/questions/1275505/wsl-bash-doesnt-start)

This is a temporary fix as it seems a solution has not yet been found, reversing this this procedure will apparently work if the issue occurs again.

### 4.2 Chromium browser: "Warning: Command failed: xdg-open: no method available for opening"

Run the following:
* xdg-settings set default-web-browser w3m.desktop

Additional info
*(https://stackoverflow.com/questions/24683221/xdg-open-no-method-available-even-after-installing-xdg-utils/24942866#24942866?newreg=61cb869f6ebc4344a7b1211d4d8ee57a)

## 5. Resources

* [Windows 10 Linux subsystem for Python developers](https://www.betteridiot.tech/blog/pop/betterblog/2018/9/windows-10-linux-subsystem-for-python-developers)

* [Using WSL and MobaXterm to Create a Linux Dev Environment on Windows](https://nickjanetakis.com/blog/using-wsl-and-mobaxterm-to-create-a-linux-dev-environment-on-windows)

* [Using Windows Subsystem for Linux for Data Science](https://medium.com/hugo-ferreiras-blog/using-windows-subsystem-for-linux-for-data-science-9a8e68d7610c)
