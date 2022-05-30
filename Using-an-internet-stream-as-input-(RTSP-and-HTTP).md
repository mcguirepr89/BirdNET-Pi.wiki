The BirdNET-Pi can accept its audio input from **one** of two sources at a time: a USB microphone/sound card, or an internet stream using the rtsp:// or http[s]:// protocols. This article is meant to help provide an example of how to input the RTSP or HTTP stream for analysis. For now, BirdNET-Pi can accept and analyze 1 (one) internet stream at a time.

1. Go to "Tools" > "Settings" > "Advanced Settings"
   ![Screenshot from 2022-05-30 06-30-12](https://user-images.githubusercontent.com/60325264/170973832-694cb66e-b1fc-4c7a-b302-d7791c8bcf38.png)
   ![Screenshot from 2022-05-30 06-30-57](https://user-images.githubusercontent.com/60325264/170973969-de91b460-ef31-4597-8b93-c4d691479b46.png)
   ![Screenshot from 2022-05-30 06-31-56](https://user-images.githubusercontent.com/60325264/170974273-3a829d1e-5861-41e6-a1dd-e3ce94ffd96f.png)

1. Input the `rtsp://` or `http://`/`https://` URL as the "RTSP Stream" value and "Update Settings"
   ![Screenshot from 2022-05-30 06-55-02](https://user-images.githubusercontent.com/60325264/170977930-4a3fa7d6-d6db-4f95-8a08-9f241438128d.png)

1. Finally, restart the core services in "Tools" > "Services" > "Restart Core Services"


To verify that your installation is using the internet stream for its input, visit your "Spectrogram" page to verify that the audio stream you hear is coming from the internet stream.

Happy birding!