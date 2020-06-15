**Update your raspberry pi**

Let's first make sure that your raspberry pi is fully up to date. Open a terminal window and enter:

```
sudo apt-get update && sudo apt-get upgrade
```

**Test the camera**

If you haven't set up your rpi camera yet, connect it to your rpi and position it in the right orientation. Now open a video stream to further improve its positioning by entering `raspistill -t 0 -k` in a terminal window. When you are happy enter `ctrl+c` to close the video stream window. For this step to work you will need to have video access to the pi, which is possible either via hdmi connection or with VNC viewer connection.

**Setup python for working with the camera**

*PiRecorder* uses Python, which is pre-installed on any rpi. To check your python version simply enter `python --version' in a terminal window. There are two major versions of python: 2.7 and 3.x. It is recommended to use Python3 from now on, which, if not your native version (shown using above command) you can start with 'python3'. We need to update some python development tools for the raspberry pi camera to work properly. To do this simply open a terminal window and enter:

```
sudo apt-get install python-setuptools python-dev build-essential libpq-dev
```

**Create a virtual environment**

When you start working with Python, it is great practice to create isolated Python environments to work on your specific projects. The standard python environment is used by a large number of system scripts and therefore best to leave alone. I therefore strongly suggest to create a so-called virtual python environment. 

First we need to install the virtual environments. To do so type in:

```
pip3 install virtualenv virtualenvwrapper
nano ~/.bashrc
```

Now append the following lines to the bottom of the file:

```
#Virtualenvwrapper settings:
export VIRTUALENVWRAPPER_PYTHON=/usr/bin/python3
export WORKON_HOME=$HOME/.virtualenvs
export VIRTUALENVWRAPPER_VIRTUALENV=/usr/local/bin/virtualenv
source /usr/local/bin/virtualenvwrapper.s
export VIRTUALENVWRAPPER_ENV_BIN_DIR=bin
```

Reload the file
```
source ~/.bashrc
```

Now you can create separate virtual environments with the command:
```
mkvirtualenv NAME
```

where NAME is the name you want to give to your virtual environment. Each virtual environment will have their own install python packages, which can be checked with `pip freeze`.