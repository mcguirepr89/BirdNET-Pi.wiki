# Please note that this fork is deprecated and has been archived. Please use the [Nachtzuster fork](https://github.com/Nachtzuster/BirdNET-Pi?tab=readme-ov-file#installation) instead.

1. Open the Raspberry Pi Imager and click "CHOOSE OS" to select the operating system BirdNET-Pi will use<br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/1.png" /><br>
1. Click "**Raspberry Pi OS (other)** Other Raspberry Pi OS based images"<br> 
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/2.png" /><br>
1. Scroll down the list and select "**Raspberry Pi OS Lite (64-bit)**"<br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/3.png" /><br>
1. Next, click "CHOOSE STORAGE" to select the SD card the BirdNET-Pi will use<br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/4.png" /><br>
1. Choose the SD card onto which we will write the RaspiOS-Lite (64-bit) operating system<br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/5.png" /><br>
1. Now, click the gear icon in the bottom right to open the "**Advanced options**" menu<br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/6.png" /><br>
1. Set the hostname you would like this BirdNET-Pi to use to be reached. For example,<br>
   to have multiple BirdNET-Pis on the same network, you might want to give them each a different<br>
   hostname. In this example, the installation will be reachable at "http://birdnetpi1.local",<br>
   since that is the hostname that is set during this step. Keeping this unset (using the default<br>
   `raspberrypi` hostname), the installation will default to being reachable at "http://birdnetpi.local".<br>
   You should also "Enable SSH" and select to "Use password authentication"
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/7.png" /><br>
1. When you scroll down, you will set the option to "Set username and password." This example creates<br>
   a new user called `birder`. You will also configure the system's connection to your WiFi by<br>
   entering the network's name (**SSID**) and the password used to connect to that WiFi.<br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/8.png" /><br>
1. Adjust the locale settings for your **Time zone** and **Keyboard layout**<br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/9.png" /><br>
1. Finally, you can save the settings and click "WRITE" to write the image to the SD card<br>
   Select "YES" and enter to allow your host system (the computer you're on now) to write the SD card.<br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/10.png" /><br>
1. Wait while the image is written to the card and the checksums verified<br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/11.png" /><br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/12.png" /><br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/13.png" /><br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/14.png" /><br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/15.png" /><br>
1. When the SD card is ready, you'll be notified that is ok to remove it from your computer<br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/16.png" /><br>
1. At this point, you will put the SD card into the Raspberry Pi and will allow it a few minutes to<br>
   boot up. After a few minutes, you can move on to the next step.<br>
1. Using a terminal emulator of your choosing (macOS and Linux users can use the terminals that<br>
   come with the OS -- Windows users can use PowerShell or PuTTY).
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/17.png" /><br>
1. Use the username and hostname from step **8** to SSH into the Raspberry Pi<br>
   In this example, we created the `birder` user on the `birdnetpi1.local` host, so the command would be<br>
   `ssh birder@birdnetpi1.local`<br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/18.png" /><br>
1. When warned that you are connecting to a new machine, type `yes` to proceed<br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/19.png" /><br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/20.png" /><br>
1. You will be prompted for the password that you set in step **8**<br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/21.png" /><br>
1. After entering the password for your user, you will be able to begin the installation!<br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/22.png" /><br>
1. Copy and paste the command below into the terminal and press "Enter"<br>
   Note: Ctrl+Shift+V will often paste in Terminals -- in PuTTY, right-click to paste<br>
   ```
   c̶u̶r̶l̶ -̶s̶ h̶t̶t̶p̶s̶:̶//r̶a̶w̶.g̶i̶t̶h̶u̶b̶u̶s̶e̶r̶c̶o̶n̶t̶e̶n̶t̶.c̶o̶m̶/m̶c̶g̶u̶i̶r̶e̶p̶r̶8̶9̶/B̶i̶r̶d̶N̶E̶T̶-̶P̶i̶/m̶a̶i̶n̶/n̶e̶w̶i̶n̶s̶t̶a̶l̶l̶e̶r̶.s̶h̶ | b̶a̶s̶h̶
   ```
   NEW INSTALLATION COMMAND:
   ```
   curl -s https://raw.githubusercontent.com/Nachtzuster/BirdNET-Pi/main/newinstaller.sh | bash
   ```
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/23.png" /><br>
1. Then, the installation will run and may take a little while, so just be patient.<br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/24.gif" /><br>
1. When the installation is finished, the system will automatically reboot. When it is booted back up,<br>
   you will be able to reach your BirdNET-Pi using the hostname you set in step **8**. In this<br>
   installation example, it is http://birdnetpi1.local. The default (if you did not set a specific hostname<br>
   in step **8**) will be http://birdnetpi.local. It can also be reached at the Pi's IP address.<br><br>
   Note: Don't worry that things look weird at first, the system is just hungry for data.<br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/25.png" /><br>
1. To finalize your installation, you'll want to double-check the Latitude and Longitude that were<br>
   auto-discovered during installation to be sure that they represent the location you will be using.<br>
   To do this, click "Tools" in the top right corner.
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/26.png" /><br>
1. You will be prompted for a username and password to reach the "Tools" page. The default username<br>
   is **birdnet** and, by default, there is no password, so leave that empty.<br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/27.png" /><br>
1. On the "Tools" page, click the "Settings" button on the far left.<br>
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/28.png" /><br>
1. Adjust your Latitude and Longitude if you need to. Click "Update Settings" when those values are<br>
   accurate. You can also request a BirdWeather ID from here, and can check out the "Advanced Settings"<br>
   in case there are other settings you are interested in adjusting.
   <img src="https://raw.githubusercontent.com/mcguirepr89/BirdNET-Pi-assets/main/29.png" /><br>



HAPPY BIRDING!!!