1. Open the Raspberry Pi Imager -- [(Get it for your OS here)](https://www.raspberrypi.com/software/)<br>
   ![](https://birdnetwiki.pmcgui.xyz/images/5/55/Imager1.png)
1. Scoll to the bottom of "Choose OS" to "Use custom"<br>
   ![](https://birdnetwiki.pmcgui.xyz/images/f/f0/Imager2.png)
1. Select your UNZIPPED RaspiOS-ARM64 image<br>
   ![](https://birdnetwiki.pmcgui.xyz/images/thumb/0/04/Imager3.png/800px-Imager3.png)
1. Choose the appropriate storage device to flash the image (your SD card)<br>
   ![](https://birdnetwiki.pmcgui.xyz/images/thumb/9/9e/Imager4.png/800px-Imager4.png)
1. Press Ctrl+Shift+X to open the Advanced Configuration menu<br>
   Check the "Enable SSH" and "Use password authentication" options and fill in a password to use to protect the installation<br>
   ![](https://birdnetwiki.pmcgui.xyz/images/a/a2/Imager6.png)
1. Scroll down a bit an check the box to "Configure wifi"<br>
   Put the name of your WiFi network as "SSID" with its password below.<br>
   **BE SURE TO SET YOUR WIFI COUNTRY!!**<br>
   You can also try setting the locale here, but it seems to not _stick_, so to speak.<br> 
   Be sure to "Save"<br>
   ![](https://birdnetwiki.pmcgui.xyz/images/c/c9/Imager7.png)
1. Finally, select "WRITE" and ensure the system you mean to perform this operation. <br>
   Enter your administrative password when prompted.<br>
   ![](https://birdnetwiki.pmcgui.xyz/images/9/9d/Imager8.png)
   ![](https://birdnetwiki.pmcgui.xyz/images/e/e2/Imager9.png)
1. Continue<br>
   ![](https://birdnetwiki.pmcgui.xyz/images/9/9f/Imager10.png)

1. Next, you will need a terminal emulator with SSH support to connect to the Raspberry Pi via SSH using the password set in step #5.<br>
   MacOS and Linux users already have built-in terminals, but Windows users will need to install a terminal emulator.<br> 
   PuTTY is the most highly recommended and well documented for Windows.<br>
   [(Download here)](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)<br>
1. Using the terminal emulator, first try to connect to the Raspberry Pi using its self-assigned hostname, 'raspberrypi.local'.<br> 
   PuTTY users will need to be sure they are connecting to port 22 and using the 'pi' user to connect.<br>
   The first time you connect, you need to exchange public keys with the Pi. Just type 'yes' to do so.<br> 
   Then enter the SSH password to log in.<br>
   If you have trouble connecting to the Pi through its hostname, find out what IP address it was<br>
   issued from the router and use that IP address as the "host" for the SSH connection.
   ![](https://birdnetwiki.pmcgui.xyz/images/3/33/Terminal1.png)
1. Once connected, issue `sudo raspi-config`<br>
   ![](https://birdnetwiki.pmcgui.xyz/images/7/71/Terminal2.png)
1. Select option #3, "Interface Options"<br>
   ![](https://birdnetwiki.pmcgui.xyz/images/2/20/Raspi-config2.png)
1. Again, select the third option "VNC"<br>
   ![](https://birdnetwiki.pmcgui.xyz/images/5/5e/Raspi-config1.png)
1. Select \<Yes\> to enable the VNC server<br>
   ![](https://birdnetwiki.pmcgui.xyz/images/0/0d/Raspi-config3.png)
1. Ok<br>
   ![](https://birdnetwiki.pmcgui.xyz/images/b/b3/Raspi-config4.png)
1. \<Finish\><br>
   ![](https://birdnetwiki.pmcgui.xyz/images/e/e3/Raspi-config5.png)
1. Finally, exit the terminal emulator by typing 'exit' or pressing Ctrl+D<br>
   ![](https://birdnetwiki.pmcgui.xyz/images/a/a3/Terminal3.png)

1. Using VNC client software<br> -- RealVNC Viewer highly recommended [(Find your download here)](https://www.realvnc.com/en/connect/download/viewer/) --<br>
   connect to the host "raspberrypi.local" or, if that does not work, use the IP address that worked for SSH connection in step #10.<br>
   ![](https://birdnetwiki.pmcgui.xyz/images/thumb/5/59/Realvnc1.png/797px-Realvnc1.png)
1. Enter the same credentials you set in step #5 and used in step #10<br>
   ![](https://birdnetwiki.pmcgui.xyz/images/5/55/Realvnc2.png)
1. Next, you will see the Raspberry Pi desktop, but you'll notice there is no Startup Configuration Wizard greeting us as usual.<br>
   Start the Configuration Wizard manually by opening a terminal _on the Raspberry Pi_ and issuing `sudo piwiz`.<br>
   Ignore the verbose output you will see in the terminal as you walk through the Configuration Wizard.<br>
   ![](https://birdnetwiki.pmcgui.xyz/images/d/d9/Realvnc3.png)
1. "Next"<br>
   ![](https://birdnetwiki.pmcgui.xyz/images/thumb/8/85/Piwiz1.png/800px-Piwiz1.png)
1. Set your Country, Language, Timezone, and any appropriate kayboard options.<br>
   ![](https://birdnetwiki.pmcgui.xyz/images/thumb/5/5c/Piwiz2.png/800px-Piwiz2.png)
1. Skip this page by keeping both boxes empty and selecting "Next"<br>
   ![](https://birdnetwiki.pmcgui.xyz/images/thumb/b/b7/Piwiz3.png/800px-Piwiz3.png)
1. "Next"<br>
   ![](https://birdnetwiki.pmcgui.xyz/images/thumb/5/5d/Piwiz4.png/800px-Piwiz4.png)
1. "Skip"<br>
   ![](https://birdnetwiki.pmcgui.xyz/images/thumb/f/f6/Piwiz5.png/800px-Piwiz5.png)
1. **DO** allow the Configuration Wizard to perform software updates,<br>
   i.e., select "Next"<br>
   ![](https://birdnetwiki.pmcgui.xyz/images/thumb/8/88/Piwiz6.png/800px-Piwiz6.png)
1. Updates will take a while.<br>
   ![](https://birdnetwiki.pmcgui.xyz/images/thumb/5/5a/Piwiz7.png/800px-Piwiz7.png)
1. Finally, "Restart" once updates are complete<br>
   ![](https://birdnetwiki.pmcgui.xyz/images/thumb/6/64/Piwiz8.png/800px-Piwiz8.png)
1. RealVNC will spin its wheels for a minute or two waiting for the reboot.<br>
   ![](https://birdnetwiki.pmcgui.xyz/images/thumb/5/56/Realvnc4.png/800px-Realvnc4.png)
1. After the reboot, open a new terminal _on the Raspberry Pi_ and copy and paste the installation one-liner therein.<br>
```
curl -s https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi/main/Birders_Guide_Installer.sh | bash
```
   ![](https://birdnetwiki.pmcgui.xyz/images/thumb/8/8c/Birdnetinstall1.png/800px-Birdnetinstall1.png)
1. Let the installer run its course<br>
   ![](https://birdnetwiki.pmcgui.xyz/images/thumb/b/b6/Birdnetinstall2.png/800px-Birdnetinstall2.png)
   ![](https://birdnetwiki.pmcgui.xyz/images/thumb/0/08/Birdnetinstall4.png/800px-Birdnetinstall4.png)
1. Fill out the configuration file when it opens.<br>
   **Be sure to SAVE** and then close the Mousepad window (the text editor)<br>
   ![](https://birdnetwiki.pmcgui.xyz/images/thumb/c/c8/Birdnetinstall5.png/800px-Birdnetinstall5.png)
1. Allow the installation to finish<br>
   ![](https://birdnetwiki.pmcgui.xyz/images/thumb/e/e4/Birdnetinstall6.png/800px-Birdnetinstall6.png)
1. When BirdNET-Pi is finished installing, you can press "Enter" to close the installer.<br>
   All services will begin automatically on the next boot.<br>
   ![](https://birdnetwiki.pmcgui.xyz/images/thumb/1/14/Birdnetinstall7.png/800px-Birdnetinstall7.png)


