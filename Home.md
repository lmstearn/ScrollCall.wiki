Welcome to the ScrollCall wiki!

This is a basic Gui test program that demonstrates how controls and images are scrolled and sized.

## Features:
* System scroll bars
* Optional groupbox
* Button to open images
* Radio options for choice of scroll function
* Checkbox to stretch rather than scroll the image
* Label "_Paint Mult_" with UpDown and Buddy to increase the wait times of **WM_SIZE** during sizing
* Right click for system snapshot of view in default or monitor attached to desktop.
* Double-click to print the visible part of the client window to the Device Context, and back to the client window. (experimental).
* ScrollCall temporarily turns on SPI_SETDRAGFULLWINDOWS for the testing of the visual effects of dragging, turned off when quitting.

## Notes:
For zero values of _Paint Mult_, we know there is just about one **WM_PAINT** processed for every **WM_SIZE**. For non zero values of Paint Mult, the debug program log outputs the frequency of each, noting that as _Paint Mult_ increases, and the **WM_SIZE** hits decrease. For the sake of convenience, (a cool term for glossing over somewhat dubious programming practice), the _Paint Mult_ variable has a dual purpose of both limiting _capCallFrmResize_ reset and the **WM_SIZE** timer period.

If the default gui of ScrollCall was to be created with CS_HREDRAW and CS_VREDRAW styles, the frequency of window invalidation will increase as _Paint Mult_ increases.

ScrollCall will check for a multi-monitor setup, but is tested with the primary monitor only. The painting of the images is directed to the
primary monitor, so that if any part of ScrollCall is moved off-screen, a tooltip warns that part of the form will not be painted.

If [AeroSnap](https://superuser.com/a/860636/369805) is enabled, a window snapped horizontally or vertically is a SIZE_RESTORED window, but behaves as if it is maximized in the set orientation.

The purpose of including the groupbox is not only to demonstrate fit for purpose, but to show that it hides artifacts around the controls created during the sizing. The groupbox frame is not visible, as to make it so, the controls must be resized and repositioned, so left as an exercise for the reader.

Another exercise is to implement raster operations as per BitBlt and StretchBlt, and a horizontal bitmap flip is easily coded with [SetLayout](https://docs.microsoft.com/en-us/windows/win32/api/wingdi/nf-wingdi-setlayout) on the DC (Device Context).
Further, [PlgBlt](https://docs.microsoft.com/en-us/windows/win32/api/wingdi/nf-wingdi-plgblt) can flip a device dependent bitmap on either axis.
For rotations, use [ScaleTransform](https://docs.microsoft.com/en-us/windows/win32/api/gdiplusgraphics/nf-gdiplusgraphics-graphics-scaletransform)
Further development also directs to the processing of controls in other arrangements, which can significantly increase overheads in code generation.

## Wish:
* Want an END_SCROLL event.

## Issues to be logged: 
* Double digits in the buddy control can arrange vertically in the sizing.
* A 1-2 pixel seam occurs (rarely) on the RHS of controls after sizing an image, and then scrolling the image vertically. Attributable to some kind of round-off error, perhaps.
* Changes in SetScrollInfo may cause controls/DC invalidation, depending on class redraw styles. (Fixed)
* For larger values of _Paint Mult_, sizing an image larger horizontally causes flicker on the right of the form, in accordance with the slower rate of painting. To ameliorate, the obvious hack is to, after each paint, copy the RHS strip of the image of approximate width of projected sizing, and tack it on the right of the image.
* During a horizontal drag-in and drag-out of the screenshot in a window that is wider than the original, the screenshot bounces to larger width on the dragout, leaving a white space margin to the right of the controls. 

## Related links:

* https://www.codeproject.com/Articles/6029/Controlling-scrolling-with-the-API
* https://github.com/stefankueng/BowPad/blob/main/ext/coolsb/coolscroll.cpp
* https://stuff.mit.edu/afs/sipb/project/wine/src/wine-0.9.37/dlls/comctl32/tests/updown.c
* https://www.codeproject.com/Articles/1042516/Custom-Controls-in-Win-API-Scrolling
* https://docs.microsoft.com/en-us/windows/win32/wic/-wic-api windows imaging
* https://www.autohotkey.com/boards/viewtopic.php?t=77668
* Bitmap Headers: https://docs.microsoft.com/en-us/windows/win32/gdi/bitmap-header-types
* https://www.codeproject.com/Articles/2078/Guide-to-WIN32-Paint-for-Intermediates
