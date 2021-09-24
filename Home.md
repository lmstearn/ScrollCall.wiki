Welcome to the ScrollCall wiki!

A basic Gui-centric program that demonstrates how controls and images are sized and scrolled.

![](https://www.codeproject.com/KB/miscctrl/5292776/segfault.JPG)

## Features:
* System scroll bars.
* Optional groupbox.
* Button to open images on the Device Context (DC).
* Radio options for choice of window scroll function.
* Checkbox to stretch rather than scroll the image.
* Label "_Paint Mult_" with UpDown and Buddy to increase the wait times of **WM_SIZE** during sizing, thus reduced **WM_PAINT** processing.
* Right click for system snapshot of view in default or monitor attached to desktop.
* Double-click to print the visible part of the (mostly empty) client window to the DC, and back to the client window (experimental).
* ScrollCall temporarily turns on SPI_SETDRAGFULLWINDOWS for the testing of the visual effects of dragging, turned off when quitting.
* Compatibility with AeroSnap sizing.

## [Notes](#notes):

As ScrollCall is designed to operate within the dimensions of the current (usually default) monitor, the system screenshot is compressed to fit on the screen with the controls. A tooltip notification also pops up when a windows is (partially) placed outside the monitor. Also, as ScrollCall does not save the system screenshot when it was taken, a size or maximize operation will show an updated image.

For zero values of _Paint Mult_, we know there is just about one **WM_PAINT** processed for every **WM_SIZE**. For non zero values of _Paint Mult_, the debug program log outputs the frequency of each event, noting that as _Paint Mult_ increases, the **WM_SIZE** hits decrease. For the sake of convenience, (a cool term for glossing over somewhat dubious programming practice), the _Paint Mult_ variable has a dual purpose of both limiting _capCallFrmResize_ timer reset count and the intervals for **WM_SIZE** processing.

If the default gui of ScrollCall was to be created with CS_HREDRAW and CS_VREDRAW styles, the frequency of window invalidation will increase as _Paint Mult_ increases.

ScrollCall will check for a multi-monitor setup, but is tested with the primary monitor only. The painting of the images is directed to the
primary monitor, so that if any part of ScrollCall is moved off-screen, a tooltip warns that part of the form will not be painted.

If [AeroSnap](https://superuser.com/a/860636/369805) is enabled, a window snapped horizontally or vertically is a SIZE_RESTORED window, but behaves as if it is maximized in the set orientation. As ScrollCall actually implements its own basic iteration of double click snap sizing for its window, some of the more finer points of native snap sizing go begging.

Because there is no inbuilt END_SCROLL event as there is with sizing, an exercise is to implement a listener for scroll time-out when _Paint Mult_ is not zero. For example, if there is no catch of **WM_HSCROLL** (or **WM_VSCROLL**) within _Paint Mult_ milliseconds, _and_ there has been no paint of the scrolled window in that period, implement and call a custom function **PaintScrolled(...)** to finalise.

The inclusion of the groupbox is not only to demonstrate fit for purpose, but to show that it hides artifacts around the controls created during the sizing. The groupbox frame is not visible, as to make it so, the controls within it must be resized and repositioned, so left as an exercise for the reader.

Another exercise is to implement raster operations as per BitBlt and StretchBlt, and a horizontal bitmap flip is easily coded with [SetLayout](https://docs.microsoft.com/en-us/windows/win32/api/wingdi/nf-wingdi-setlayout) on the DC (Device Context).
Further, [PlgBlt](https://docs.microsoft.com/en-us/windows/win32/api/wingdi/nf-wingdi-plgblt) can flip a device dependent bitmap on either axis.
For rotations, use [ScaleTransform](https://docs.microsoft.com/en-us/windows/win32/api/gdiplusgraphics/nf-gdiplusgraphics-graphics-scaletransform).

Future development may also be directed to the processing of controls in other arrangements, which can significantly increase overheads in code generation. Additionally, further complications for the code designer arise when considering the use of non-rectangular [regions](https://docs.microsoft.com/en-us/windows/win32/gdi/regions) that contain controls.


## Issue to be logged: 
* (Rare): During a horizontal drag-in and drag-out of the screenshot in a window that is wider than the original, the screenshot may bounce to larger width on the dragout, leaving a white space margin to the right of the controls.

## Credits:

* Microsoft for their solid documentation resource
* StackOverflow for Q & A
* [deathssoul](https://github.com/deathssoul) for his untiring help in testing.


## Related links:

**More ScrollCall information and discussion at [Codeproject](https://www.codeproject.com/Articles/5292776/ScrollCall)!**

* The poor, distant nephew of ScrollCall is [PicScroller](https://www.autohotkey.com/boards/viewtopic.php?f=6&t=86418), an AutohotKey script [View it](PicScroller/PicScroller.ahk)
![Alt attribute text Here](wiki/Images/segfault.jpg)
!['Example Rig Presets'](https://raw.githubusercontent.com/wiki/lmstearn/Images/segfault.jpg)
!['Example Rig Presets'](https://raw.githubusercontent.com/wiki/lmstearn/PicScroller/PicScroller.ahk)
* https://www.codeproject.com/Articles/6029/Controlling-scrolling-with-the-API
* https://github.com/stefankueng/BowPad/blob/main/ext/coolsb/coolscroll.cpp
* https://stuff.mit.edu/afs/sipb/project/wine/src/wine-0.9.37/dlls/comctl32/tests/updown.c
* https://www.codeproject.com/Articles/1042516/Custom-Controls-in-Win-API-Scrolling
* https://docs.microsoft.com/en-us/windows/win32/wic/-wic-api windows imaging
* https://www.autohotkey.com/boards/viewtopic.php?t=77668
* Bitmap Headers: https://docs.microsoft.com/en-us/windows/win32/gdi/bitmap-header-types
* https://www.codeproject.com/Articles/2078/Guide-to-WIN32-Paint-for-Intermediates
