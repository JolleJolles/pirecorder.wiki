`pirecorder` comes with a special `Convert()` class that facilitates the converting of recorded media. This article explains in detail the different functionalities of this class. Concise documentation is also available directly from python (`print(pirecorder.Convert.__doc__)`). 

The key functionality of the `Convert` class is to easily convert a whole directory of media files while optimally using the multiple cores of the computer. When pirecorder is installed, the converter class can also run simply directly from the command line using the `convert` command, which is explained further at the bottom of this article. As dependencies for conversion either `ffmpeg` or `opencv` are used, depending on the options selected. Therefore  make sure these are installed. You can follow my installation guides for ffmpeg [here](https://github.com/JolleJolles/pirecorder/wiki/Installing-ffmpeg-on-Raspberry-Pi-with-h264-support) and opencv [here](https://github.com/JolleJolles/pirecorder/wiki/Install-OpenCV-for-Python-on-Mac,-Ubuntu,-Raspberry-Pi).

**Convert a directory of videos**

To run Convert, simply import `pirecorder` and provide the directory where the media files are located (`indir`), and where you want to store them (`outdir`). This conversion is very fast. By default it will look for files with filetype is ",h264", which can be changed with the `type` parameter. As an example, to convert all videos in a folder called `videos` and store them in a nested folder called `converted` run:

```
import pirecorder
pirecorded.Convert(indir = "videos", outdir = "videos/converted")
```

If the outdir does not exist it will be automatically created. By default, videos that are converted will not be overwritten (`overwrite` parameter `False`). Therefore, if some or all videos in the `indir` are already converted it will skip those automatically. 

**Continuously monitor a folder for new files**

With `Convert` it is also possible to continuously monitor a folder for new files with a set delay to wait between subsequent checks. This makes it great to integrate with an automated media recording worklfow. Simply add `sleeptime=XX` where `XX` is the time in seconds between subsequent checks.

**Convert images to video**

Using the `Convert` class it is also easy to convert a directory of images to video. For this you need to set `type` parameter to the image format you use and set the `imgfps` parameter to set the desired framerate of the video. 

`pirecorded.Convert(indir = "media/vidimages", outdir = "media", type = ".png", imgfps = 10)`

To then for example change the framerate to 30fps, simple run:

`pirecorded.Convert(indir = "media/vidimages", outdir = "media", type = ".png", imgfps = 30, overwrite = True)`

To convert a folder of image folders, you can use the `listfiles` function from my [pythutils package](https://github.com/JolleJolles/pythutils) (automatically installed with `pirecorder) as follows:

```
imagedirs = listfiles("/Users/jollejolles/thismacfiles/vidtests", "dir", keepdir = True)
for imagedir in imagedirs:
    Convert(indir=imagedir, outdir="converted", type=".png", interrupt = False)
```

Note the addition of `interrupt = False`, which is needed to run the `Convert` class in a loop.

**Set number of cores**

The `Convert` class can convert files separately for each processing core of the used computer. In that way it can further speed-up the conversion of large number of files. By default it will presume a minimum of 4 cores are available. To change this, use the `pools` parameter, e.g. `pools=6`.

Interrupting a pooling process is not possible by default, but is enabled for the converting class. When running the convert functionality from python you can stop the converting by pressing `ctrl+c`, and when running it in a jupyter notebook simply press the stop button in the menu bar.

**Delete originals**

By default the original videos are not deleted. If you want this to be done automatically, such as when you incorporate the `pirecorder.Convert` class in your own automation functions, then add `delete=True`. Be careful to test your desired functionality first to not loose any unwanted data.

**Display frame number**

To display the frame number on the top-left corner of each frame, simply add `withframe=True`. The conversion will now be a bit slower as it will go through each frame to draw the frame number.

**Resize the video**

By default the generated media will have the same dimensions as the originals. However, these dimensions can both be increased and decreased, such as when wanting to reduce the file size. To change the dimensions use the `resizeval` parameter, which defaults to 1 to keep the same size. For example, to create a video with half the dimensions of the originals use `resizeval=0.5`.

    imgfps : int, default = 25
        Framerate for conversion of images to video
    sleeptime : 2, default = None
        Time in seconds between subsequent checks of file folder. No only check
        once use default
    """

    def __init__(self, indir="", outdir="", type=".h264", withframe=False,
                 overwrite=False, delete=False, pools=4, resizeval=1, fps=None,
                 imgfps=25, internal=False, sleeptime=None, interrupt=True):


**Use directly from the command line**

When pirecorder is installed it is possible to use the pirecorder convert functionality directly from the command line using the `convert` command. This makes it even easier to help you convert your media. You can use the same parameters as when running the `Convert` command in python, e.g.:

`convert --indir VIDEOS --outdir CONVERTED --type ".h264" --withframe True --pools 4 --resizeval 0.5 --sleeptime 5 --delete False`