## Updates for the new RaspiOS image released 04/07/2022 coming soon.
1. Open the Raspberry Pi Imager -- [(Get it for your OS here)](https://www.raspberrypi.com/software/)<br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/1.png" />
1. Scroll to the bottom of "Choose OS" to "Use custom"<br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/2.png" />
1. Select your RaspiOS-ARM64 image<br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/3.png" />
1. Press Ctrl+Shift+X to open the Advanced Configuration menu<br>
   Check the "Enable SSH" and "Use password authentication" options and fill in a password to use to protect the installation<br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/4.png" />
1. Scroll down a bit an check the box to "Configure wifi"<br>
   Put the name of your WiFi network as "SSID" with its password below.<br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/5.png" /><br>
   **BE SURE TO SET YOUR WIFI COUNTRY!!**
1. Set your locale settings: Time Zone and Keyboard layout<br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/6.png" /><br>
   **BE SURE TO SAVE**
1. Choose the appropriate storage device to flash the image (your SD card)<br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/7.png" />
1. Finally, select "WRITE" and ensure the system you mean to perform this operation. <br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/8.png" /><br>
   Enter your administrative password when prompted.<br>
1. Raspberry Pi Imager will write the image to the SD card with your settings.<br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/9.png" /><br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/10.png" /><br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/11.png" />
1. When the Raspberry Pi Imager is finished writing to the SD card, go ahead and insert the SD card into the Raspberry Pi and boot up. Allow 3-5 minutes before proceeding to the next step.
1. Next, you will need a terminal emulator with SSH support to connect to the Raspberry Pi via SSH using the password set in step #5.<br>
   MacOS and Linux users already have built-in terminals, but Windows users will need to install a terminal emulator.<br> 
   PuTTY is the most highly recommended and well documented for Windows.<br>
   [(Download here)](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)<br>
1. Using the terminal emulator, first try to connect to the Raspberry Pi using its self-assigned hostname, 'raspberrypi.local'.<br> 
   PuTTY users will need to be sure they are connecting to port 22 and using the 'pi' user to connect.<br> (Please excuse the misspelled demo hostname!)
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/12.png" /><br>
   The first time you connect, you need to exchange public keys with the Pi. Just type 'yes' to do so.<br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/13.png" /><br>
   Then enter the SSH password to log in.<br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/14.png" /><br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/15.png" /><br>
   If you have trouble connecting to the Pi through its hostname, find out what IP address it was<br>
   issued from the router and use that IP address as the "host" for the SSH connection.
1. Once connected to the Raspberry Pi, paste the installation one-liner into the terminal and press "Enter"<br>
   (Please excuse the out-dated installation one-liner in the photo. Use the installation one-liner from this guide, NOT from the photo below.)<br>
   ```
   curl -s https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi/main/newinstaller.sh | bash
   ```
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/16.png" /><br>
1. Let the installation run (it may take a little while)
1. When the installation is complete, the Raspberry Pi (now a BirdNET-Pi) will reboot. After it reboots, the last thing to do is ensure that the Latitude and Longitude are correct for the installation.<br>
   Go to http://birdnetpi.local<br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/17.png" /><br>
   Then click the "System" > "Tools" link among those found on the left side of the web page.<br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/18.png" /><br>
   Then select "Settings" and you should see some of the most basic settings for the system.
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/19.png" /><br>
   If the network-guessed Latitude and Longitude you see therein look good, your installation is complete!<br>
   If they need to be adjusted, change them to meet your needs and then click "Update Settings"
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/20.png" />

That's it!! The installation is now complete and your system should be working. Use the "System" > "Tools" > "Settings" and "Advanced Settings" anytime you need to adjust the settings for your system.

Happy birding!

