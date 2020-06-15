**Overview**

This wiki provides a general guide for setting-up your rpi and installing and working with `pirecorder`. Here you will find an overview of the installation steps as well as the workflow for how best to use pirecorder. It should also enable you to start recording with your rpi in no time even if you ahve very limited knowledge of the Raspberry Pi (rpi) and/or Python. It is presumed you have a rpi that is powered on, connected to the internet, and that you have terminal access. Future guides will help go through these steps as well.
**Table of contents**
- [Setting up your raspberry pi](https://github.com/JolleJolles/pirecorder/wiki/Setting-up-your-Raspberry-Pi)
- [Installing OpenCV](https://github.com/JolleJolles/pirecorder/wiki/Install-OpenCV-for-Python-on-Mac,-Ubuntu,-Raspberry-Pi)
- [Calibrate the camera](https://github.com/JolleJolles/pirecorder/wiki/4.-Calibrate-the-camera)
- [Configuring recording settings](https://github.com/JolleJolles/pirecorder/wiki/Configuring-recording-settings)
- [Running recordings](https://github.com/JolleJolles/pirecorder/wiki/Running-recordings)
- [Scheduling recordings](https://github.com/JolleJolles/pirecorder/wiki/Scheduling-recordings)
- [Converting recorded media](https://github.com/JolleJolles/pirecorder/wiki/Converting-mediafiles)
- [Installing ffmpeg on Raspberry Pi](https://github.com/JolleJolles/pirecorder/wiki/Installing-ffmpeg-on-Raspberry-Pi-with-h264-support)and [on Mac OSX](https://github.com/JolleJolles/pirecorder/wiki/Installing-ffmpeg-on-Mac-OS-X) (needed for the converter functionality of `pirecorder`)

**Helper notebooks**

A Jupyter notebook with all the commands that are used in the starting, configuring, and running pirecorder sections below can be found [here](https://github.com/JolleJolles/pirecorder/tree/master/notebooks/run-pirecorder.ipynb). If you do not have Jupyter installed yet, this is a great program to run python interactively in your browser. Simply open a terminal window and enter: `python -m pip install jupyter`, and then type `jupyter notebook` in Terminal to start a Jupyter instance.