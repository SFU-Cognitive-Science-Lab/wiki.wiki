This is meant just to be a log of problems that come up and how we can solve them.

= Gah! The eye tracker won't connect! =

Try these steps ''in this order''

1. Unplug the eye tracker, and entirely shut down the machine. Reboot, log back in, and allow the loading processes to finish before booting up ClearView or MATLAB or whatever calibration software you're using. If that doesn't work...

2. Restart the machine with everything plugged in. This may allow the computer to automatically assign the IP when it loads back up. If that doesn't work...

2.5 Try to get Windows to repair the network connection (right click on the network icon and click repair) and try to get Tobii to repair their connection (accessible by the Tobii eyetracker browser). Spoiler alert: there's a 99.8% that won't work...

3. Open up the network connections (by right-clicking on the icon indicating the network status in the bottom right corner. Make sure you're looking at the eye tracker and not the internet connection). Right click on the network for the eye tracker and select '''properties'''>'''general'''>'''internet protocol (TCP/IP)'''>'''properties'''. Select the option to choose the IP address automatically. Save & exit the dialog box, plug in the eye tracker and reboot the machine. Note: This is the option that is supposed to be selected. This SHOULD work. I've run across cases where it hasn't and I'm not sure that I have an explanation, so if that doesn't work... 

4. Go into the same dialog box as step 3; network>properties>general>TCP/IP>properties, deselect the option to choose the IP address automatically and manually assign an IP address instead. You can find the IP address to assign in the dialog box. Make sure it's the eye tracker IP and not the internet's. Reboot the computer with everything plugged in. If that doesn't work...

5. There may be a glitch in the matrix. Consider reconfiguring the IP address of the eyetracker. Note that this strategy may change the IP address of the internet connection, too, so it may throw off people SSH:ing into the machine. If you're confident that you're not going to mess up your colleagues, click start>run and enter ipconfig/release. This will disconnect the computer from its networks. Then, in the same dialog box type ipconfig/renew. This will essentially reset your network settings. If that doesn't work go back to step 4.