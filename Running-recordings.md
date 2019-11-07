When you have [set up your raspberry pi](https://github.com/JolleJolles/pirecorder/wiki/Setting-up-your-Raspberry-Pi), [initiated pirecorder for the first time](https://github.com/JolleJolles/pirecorder/wiki/Using-PiRecorder-for-the-first-time), and [configured your recording parameters](https://github.com/JolleJolles/pirecorder/wiki/Configuring-your-recording-settings), you are ready to start recording. 

You can run your recordings in a number of different ways. The easiest is by simply entering the following command in the terminal:

```
pirec
```

Ofcourse pirecorder can also be run interactively with python or jupyter:

```
import pirecorder
PiRec = pirecorder.Recorder()
PiRec.record()
```

Note that this will start the pirecorder with the default (as set by the user) `animrec.conf` configuration file. If you wish to use a different configuration file, enter that as `configfile` in your Recorder class.

When recording video sequences (`rectype=vidseq`), after each video recording has ended the user is automatically asked to record another video and a sequence number is added to the video. This makes it very easy to run multiple video recordings after another, such as when filming trials of a behavioural experiment. To just run a single video recording enter `rectype=vid` instead.