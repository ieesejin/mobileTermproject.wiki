![](https://lh3.googleusercontent.com/EFLfCMMjMj-LKY2uFBULS41a9V3vH5HtoeUo_m-BbVuz7i5_kQoE30bf4ipMsrvhBg=s180-rw)
<br>
1. Introduction
<br><br>This application was developed for the Gachon University Software Department mobile programming term project.

2. About 'Black Carpet - Screensaver
<br><br>'Black Carpet' is a screen saver application targeted primarily at people who listen to songs on YouTube or the Internet, or turn on mobile game auto-hunting. A simple operation can make the screen dark or invisible, which can help with display burn-in and battery conservation. Unlock options can be done by double-tapping and dragging the screen. Dragging the screen will lower the opacity and allow you to see the running application. 'Black Carpet' looks like a dark screen, but it runs in the background, so applications running do not turn off.

![](https://lh3.googleusercontent.com/Vmj2km5kc8bxXTcjy6AzTsGGbxg5Br2G5-F1w6ofDRuizltCOB-ZSHxCuZiFlQmOtnli=w720-h310-rw)
![](https://lh3.googleusercontent.com/smfTPop0bESOjBMHO_jDWvuWOnD3sMAPfKaP7pGV0DW3WWSVmB8u-1RgEIN3TfP0x7-c=w720-h310-rw)
![](https://lh3.googleusercontent.com/Hwapoe_tSgb_d2PbX8RkiWSnPf6Wj4fHiLWJlKqdm4vy7_G5svXa5w-CQoxiwDdnWmwi=w720-h310-rw)
![](https://lh3.googleusercontent.com/0KWgdiqIHuzissaLkGIJc9hA3tWNUJCrfnPnVaPzMFLZtCHk945F4nJCKESJy8PqwNE=w720-h310-rw)

3. Technology
* Splash<br>
We made a loading screen using the splash activity so that the screen would jump naturally when user launched the app.
When user launch the app at the first time, the splash
* View pager<br>
View pager + fragment
Slide screen sideways and show three guidelines for using fragment about this app.
We tried to make view pager custom but the screen did not slide clearly, so we referenced open source.

GitHub (Circleindicator)
https://github.com/ongakuer/CircleIndicator

* Notification<br>
It is a function to display a notification on the status bar of the smartphone.<br>
Since the notification does not provide a separate click event, the service is loaded in the PendingIntent to execute the service and the service is executed when the notification is pressed.

* Overlay<br>
The ability to run Android services in the background at the top of the screen.<br>
Since opening an overlay in Android system security is a sensitive part of security, Permission is required to use an overlay.<br> It uses the background service but implements the overlay function using the window manager to be located at the top of the screen.


