# Changing ALSA settings

BirdNET-Pi uses PulseAudio for most things, but you can adjust the ALSA settings using the available alsa-utils.

This can be helpful when you want to find the best levels for your recordings and live stream.

1. Open "Tools"
   ![image](https://user-images.githubusercontent.com/60325264/162584609-064ce191-18e8-4426-829e-cf860d7bcec1.png)
1. "Web Terminal" (Use your Raspberry Pi credentials if you are prompted to login). 
   ![image](https://user-images.githubusercontent.com/60325264/162584630-18423990-7250-4d77-b46b-fa9d5f1878dc.png)
1. Type `alsamixer -m` to enter the ALSA sound mixer in "mouse" mode to allow clicking
   ![image](https://user-images.githubusercontent.com/60325264/162584656-37cd83ac-3d9b-469e-8b04-cab328996536.png)
   ![image](https://user-images.githubusercontent.com/60325264/162584666-c14af0ba-feb7-430f-93c5-fb0d778b2c65.png)
1. On this page, _click_ the words in the top right corner "`F6: Select sound card`," which will open a selection window where you can _click_ your USB sound card. Press Enter when it is selected.
   ![image](https://user-images.githubusercontent.com/60325264/162584840-aaffe223-fcde-485f-af9f-52b6e583b24d.png)
1. Options for your sound card will appear. In the top left, click the words "`F4: Capture`" to go to the USB sound card's input level settings.
   ![image](https://user-images.githubusercontent.com/60325264/162584786-a361e1b8-8863-42cc-b643-b70b0e27b9f8.png)
1. Use your mouse or the keyboard arrow keys to change the input level for the microphone.
   ![image](https://user-images.githubusercontent.com/60325264/162584891-7498df61-1b54-4db8-9979-df362897355f.png)
1. Press `esc` when you are finished to close the `alsamixer`, and then type `exit` to close the "Web Terminal"