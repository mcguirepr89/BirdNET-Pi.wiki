# BirdNET-Pi on a Raspberry Pi 0W2

Before you get started you should have realistic expectations about how responsive BirdNET-Pi will be on this modest hardware. You are welcome to take a look at [my example BirdNET-Pi0W2 installation](https://pi0w2.birdnetpi.com) to get an idea of how things should run for you.

### What needs to change
1. The RAM on the Pi0W2 is too small for our needs, so we're going to increase the swap size
1. Things run a bit slower, so we're going to increase the default recording length from 15 seconds to 30 seconds
1. The `power_save` settings for the WiFi card are always on, so we need to turn them off on boot to keep the installation reachable

(optional)
1. If you want a smoother interface, you can disable any services you don't use, e.g., Live Audio Stream, Web Terminal, BirdNET Log (the "View Log" page), Streamlit Statistics (the "Species Stats" page), Chart Viewer (this creates the charts you see on the "Overview" and "Daily Charts" pages), Spectrogram Viewer (the "Spectrogram" page), or Pushed Notifications. You can easily disable these services as needed in "Tools" > "Services". Be sure to select "Disable" and not "Stop" to ensure the service is not started again on reboot.


### How to install on the Raspberry Pi 0 W 2
1. Follow the standard [installation guide](https://github.com/mcguirepr89/BirdNET-Pi/wiki/Installation-Guide)

1. Once the installation is complete, go to the web interface's "Tools" > "Services" page and click "Stop Core Services" to temporarily discontinue the system's services. (The default username to access the "Tools" page is `birdnet` and by default there is no password, so leave that empty.)

1. Next, go to "Tools" > "Settings" > "Advanced Settings" to adjust the "Recording Length" up to 30 seconds. Don't forget to "Update Settings."

1. Finally, go to "Tools" > "Web Terminal" and type or paste the following, which will adjust the default swap size for the installation to mitigate the RPi0W2's RAM constraints and put a line in `rc.local` disabling the WiFi PowerSave mode on each boot to keep the installation reachable:
   ```
   sudo sed -i 's/CONF_SWAPSIZE=100/CONF_SWAPSIZE=2048/g' /etc/dphys-swapfile &&
   sudo sed -i 's/#CONF_MAXSWAP=2048/CONF_MAXSWAP=4096/g' /etc/dphys-swapfile &&
   sudo -i sed '/^exit 0/i sudo iw wlan0 set power_save off' /etc/rc.local &&
   sudo reboot
   ```

That is it! When the system comes back up you will have a fully functioning (albeit a little slower) BirdNET-Pi.

### Notes
While all of the features work, some things are not worth using, namely the Species Stats page and very large collections. Viewing "Recordings" > "By Species" > "House Sparrow" after 6 months of recording, for example, would be a strain. Viewing "Recordings" > "By Date" > date of interest > "House Sparrow", on the other hand, will be fine.