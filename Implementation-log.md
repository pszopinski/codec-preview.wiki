**March 25, 2017**

**Author: Kamil Kurp**

We decided on using Qt framework as the graphical user interface of our application. We made it our objective that we display the default camera output and the encoded camera output side by side. The first major problem that ocurred was displaying the camera output in multiple places. Qt framework doesn’t allow the camera resource to be used by more than one video player. We needed help from an outside library.

---

**March 30, 2017**

**Author: Kamil Kurp**

OpenCV is a library that focuses on computer vision, although it can be used for many different purposes, one of them is getting camera output frame by frame. After many tries I finally compiled OpenCV for my Windows environment. I set up the Qt widget so that it refreshes at 60 FPS rate. Conversion between OpenCV image container and Qt image container was needed. The final result was side by side view of the default camera output. I also compiled and added to the project a library called libavcodec (part of FFMPEG project) with intention on using it for encoding.

---

**April 1, 2017**

**Author: Kamil Kurp**

I used the libavcodec library to encode a camera stream and save it to a mp4 file. The recording starts on application launch and ends on pushing a buton. Since the library is very low level, and proper library documentation is either lacking or hard to find, I opted to search for a better solution when it comes to encoding and decoding video streams. I also added system specific linker settings for the project so it can be launched on Linux based systems out of the box too.

---

**April 2, 2017**

**Author: Kamil Kurp**

I split the code into multiple classes (previously everything was in a single class). I added classes for image conversion and video encoding.

---

**April 7, 2017**

**Author: Piotr Puszkarski**

I found out how to get video from file. I created prototype of reading from file.

---

**April 8, 2017**

**Author: Kamil Kurp**

I added menu options for picking a video file to play and to get camera input, so the user can decide on either option and so it doesn’t start playing video on application launch. The encoded video is no longer saved to a file, the encoding method is to be changed. I added a new class that uses OpenCV camera capture capabilities to play videos using Qt components, it has the ability to make a separate thread for each player and to stop and resume playback. A new problem surfaced with the application crashing on swapping between file and camera inputs. I also changed the naming convention for variables and methods to be more consistent.

---

**April 10, 2017**

**Author: Kamil Kurp**

We decided to use the FFMPEG command line tool to encode a video stream. The way its going to work is we run a thread with a FFMPEG command that encodes the stream and sends it over  network to localhost. We receive the stream in the application and display it. It seems to be the most effective way to use FFMPEG to display encoded video without using its low level API. All that needs to be done now is we need FFMPEG commands for each codec, taking in consideration the options inputed by the user. I made a testing directory for receiving a video stream over TCP socket using Qt’s built-in network tools.

---

**April 10, 2017**

**Author: Kamil Kurp**

Added a class that creates a new thread for a FFMPEG command and executes it. Now the application runs the command by itself and receives it using a TCP socket server. A serious problem came to light: the encoded view’s playback seems to be very slow, and even slower the bigger the windows is for some reason. Its either the ineffective way the frames are received or the way I play the video frame by frame that causes this issue. Reading frame by frame may not be needed after all, since a higher level way of doing it may give the same results.

---

**April 13, 2017**

**Author: Kamil Kurp**

I decided on using VLC for video playback from now on. There is a library that provides an easy to use interface between Qt and VLC called vlc-qt. I compiled the library for Windows and redone the project from the ground up. I removed the OpenCV dependency completely (since we’re not reading frame by frame anymore). Video player, command line thread, and image conversion classes were not needed either. The VLC player is used for both raw and encoded views. The encoded view can be read from an UDP stream directly now. The command line thread is ran using a Qt inner mechanism.

---

**April 24, 2017**

**Author: Kamil Kurp**

Added camera input playback. The camera view cannot be displayed and encoded at once when using VLC. Possible workaround could be sending a UDP stream to multiple output ports and then reading by the application separately.

---

**April 25, 2017**

**Author: Kamil Kurp**

Fixed a problem with playing videos multiple times without restarting the application. Fixed a problem with application crashing every time before exiting. Now the encoded view is reading UDP at all times, might need to fix this sometime in the future.

---

**April 27, 2017**

**Author: Kamil Kurp**

The stream is now sent to two ports at once, this is done because you can’t seem to be able to display video and use the ffprobe command on it (its already consumed). I needed a separate stream to be able to analizę the outputed frames with ffprobe. I was able to display types of recently shown frames underneath the video in a small text box. The ffprobe command is ran as a Qt proces and the standard output is processed to extract frame types.

---

**May 2, 2017**

**Author: Piotr Puszkarski**

I created prototype of codec classes structure. Additionally i added tabs for switching codecs but switching's got bug and there's no always showing enconding video after changing a codec.

---

**May 6, 2017**

**Author: Paweł Szopiński**

I made camera reading code platform-dependent. It now uses `dshow` on Windows and `v4l2` on Linux.

---

**May 10, 2017**

**Author: Piotr Puszkarski**

I created ffmpeg commands for encoding in every codec. 

---

**May 10, 2017**

**Author: Paweł Szopiński**

It is now possible to see the raw camera data and the encoded stream at once. To achieve that, we run a ffmpeg command that streams the raw camera data to a UDP stream, and the encoded video to another UDP stream. We then access those streams to display them side by side.

This approach has some issues on my Linux machine. It seems that the local UDP socket is unreliable and loses some packets. In effect, the video has many artefacts. This problem did not occur on Windows, our target platform, and thus will be addressed at a later date.

Apart from that, the code now uses `QCameraInfo` class for obtaining information about the default camera device. Also, the code now uses new signal syntax, which was introduced in Qt5.

I began to work on a new *broadcast* branch. I plan to separate various parts of the application and use a single `broadcast(...)` function to configure playback.

---

**May 10, 2017**

**Author: Paweł Szopiński**

Plan for the foreseeable future is as follows:

* Merge Piotr's branch (ffmpeg commands for various codecs) to *master*.
* Decouple video playback, video encoding, codecs and input methods in the *broadcast* branch.
* Beautify the code with clang-format, using the following definition.

  ```
  BasedOnStyle: LLVM
  IndentWidth: 4
  BreakStringLiterals: false
  ```

* Create CodecTab class and its subclasses, containing widgets appropriate to given codec. A CodecTab shall have `getCodec()`, `getFormat()`, `getCodecParameters()` methods, among others. These will be used to create a command string that will be then passed the `broadcast` function to configure playback.

We have decided to try to implement these items until the tenth of May.

---

**May 11, 2017**

**Author: Kamil Kurp**

Merged branches for adding codecs and for broadcast to the master branch, removed all of the now useless branches. Added global variables for streaming adresses and ports. Cleaned up the code in a minor way. Objectives for the near future are to: make the raw video streamed to the network as it is already with the encoded video; make the broadcast method more universal; format the code to be more concise; make codec tab classes be inherited from QWidget.

---

**May 12, 2017**

**Author: Paweł Szopiński**

I did some work on the *broadcast* branch. I created two static member functions for generating appropriate `ffmpeg` and `ffprobe` commands. `openFile` function now uses `broadcast` in a crude way, but it works.

I had also created [codec-preview-media](https://github.com/gorge-raccoon/codec-preview-media) repository to which I uploaded six public domain videos. There are MJPEG-encoded, have a frame rate of 25 and each is available in three resolutions: 1920x1080, 1280x720 and 640x360. The total size of the videos exceeds 500 megabytes.

---

**May 12, 2017**

**Author: Kamil Kurp**

Added widgets for each codec tab. Revamped the codec classes.

---

**May 13, 2017**

**Author: Paweł Szopiński**

I made the `broadcast` function into a slot. Input file information is being held in the main window object, and encoder data is being held in codec tabs. The `broadcast` function accesses those. This is a more event-driven and Qt-like approach.

---

**May 13, 2017**

**Author: Kamil Kurp**

Minor improvements to the code: codec tabs are now kept inside a vector collection. Made variable names more precise.

---

**May 15, 2017**

**Author: Kamil Kurp**

Made the codec tabs inherited from the widget class and also made them have separate GUI forms. Modifying the GUI forms changes the apprearance of the tabs in the main GUI. In each of those tabs there are to be controls for changing parameters both universal between codecs and specific to the currently picked codec. Fixed MJPEG encoding and fluent swapping between files, and between files and camera.

---

**May 16, 2017**

**Author: Kamil Kurp**

Impoved debug messages, added parameter fields for each ffmpeg parameters inside codec classes. Streaming is now performed as multicast. Fixed probe command. New problem: skipping of frame types.

---

**May 23, 2017**

**Author: Kamil Kurp**

Fixed the frame types skipping problem by removing the preset parameter.

---

**June 2, 2017**

**Author: Kamil Kurp**

It turns out the encoder option that determined a codec to use was missing. The bug caused the video to be not encoded in any way and on top of that it caused massive video delay. I fixed the bug and temporarily reverted to localhost streaming from multicast so as not to pollute the network everytime the application is ran.

---

**June 6, 2017**

**Author: Kamil Kurp**

Fixed frame types which haven't been working properly recently. Added a parameter for frame resolution.

---

**June 8, 2017**

**Author: Piotr Puszkarski**

I created prototype of comparing many codecs. Now It is possible to compare two codecs.

---

**June 10, 2017**

**Author: Piotr Puszkarski**

I fixed displaying four players(video didn't displayed). Selecting codecs works properly now(can check max 3). 

---

**June 15, 2017**

**Author: Kamil Kurp**

Added more parameters: frame rate, codec name, bit rate, aspect ratio.

---

**June 17-18, 2017**

**Author: Piotr Puszkarski**

Working with Kamil Kurp on adding dynamic parameters for codecs.

---

**June 17, 2017**

**Author: Kamil Kurp**

Added parameter for CRF, added a parameter map instead of a string list, it has parameter name for key, and parameter value for value. Created a separate widget for video info.

---

**June 17, 2017**

**Author: Kamil Kurp**

Added parameter for CRF, added a parameter map instead of a string list, it has parameter name for key, and parameter value for value. Created a separate widget for video info.

---

**June 18, 2017**

**Author: Kamil Kurp**

Refactored the code in a major way, I split code into separate classes (separate widgets). I created classes for video info, codec tabs, video playback and main window. Those widgets contain each other to make a logical whole. I also created a widget thats included in every tab that contains common parameters for all tabs.

---

**June 21, 2017**

**Author: Kamil Kurp**

Provided support for high resolution displays, large widgets are no longer needed for compromise. Also added parameters for bitrate, minrate, maxrate, buffer size and qscale. Split parameters into specific for codecs and common parameters.

---

**June 28, 2017**

**Author: Kamil Kurp**

Now the camera handle is properly extracted with ffmpeg, so it is no longer hardcoded and works on any Windows system.
I thinned out some debug messages to make it less clumped up. Fixed formatting and changed comments to be in the same format. Commented on less understandable code. Added uniform order of fields and methods in headers.

