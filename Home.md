Welcome to the Wiki for BirdNET-Pi! I hope for this to be a resource for Raspberry Pi enthusiasts, bird enthusiasts, conservationists, tinkerers, amazing-back-yard-havers, citizen scientists, and anyone else curious about birds, AI/machine-learning, Linux, Single-board computing, the natural world, or the various cool ideas BirdNET inspires (_including this one_)!

## Links
- **[Installation Guide](https://github.com/mcguirepr89/BirdNET-Pi/wiki/Installation-Guide)**
  - **[Rasberry Pi 0W2 and 3B[+] Installation Guide](https://github.com/mcguirepr89/BirdNET-Pi/wiki/RPi0W2%20Installation%20Guide)**
- **[Adjusting your sound card](https://github.com/mcguirepr89/BirdNET-Pi/wiki/Adjusting-your-sound-card)**
- **[Microphones and USB soundcards for BirdNET-Pi](https://github.com/mcguirepr89/BirdNET-Pi/wiki/Microphones-and-USB-audio-sound-cards-for-BirdNET-Pi)**
- **[Sharing Guide](https://github.com/mcguirepr89/BirdNET-Pi/wiki/Sharing-Your-BirdNET-Pi)**
- **[How to use BirdNET-Pi in the field without home router access](https://github.com/mcguirepr89/BirdNET-Pi/wiki/How-to-use-BirdNET-Pi-in-the-field-without-home-router-access)**
- **[Backup and Restore the Database](https://github.com/mcguirepr89/BirdNET-Pi/wiki/Backup-and-Restore-the-Database)**
- **[DIY Stereo Recording System](https://github.com/DD4WH/SASS/wiki/Stereo--(Mono)-recording-low-noise-low-cost-system)**
- **[How to set Sensitivity & Specificity of your BirdNET-Pi](https://github.com/mcguirepr89/BirdNET-Pi/wiki/BirdNET-Pi:-some-theory-on-classification-&-some-practical-hints)**

## What is BirdNET-Pi?
One-liner: _BirdNET-Pi is a small computer that hangs out in your backyard and listens to the birds._

### BirdNET
To quote [BirdNET](https://birdnet.cornell.edu):
>BirdNET is a research platform that aims at recognizing birds by sound at scale. . . . BirdNET is a citizen science platform as well as an analysis software for extremely large collections of audio. BirdNET aims to provide innovative tools for conservationists, biologists, and birders alike.

Definitely [check out the project](https://birdnet.cornell.edu)!

### BirdNET-Pi
>BirdNET-Pi aims to integrate BirdNET analysis, field data collection (audio recording), birdsong audio selection extraction (picking out the goodies), and web-service of the data (showing off the goodies) into one easy-to-install, easy-to-configure, easy-to-share Linux-based system.

## Features
* 24/7 recording and BirdNET-Lite analysis
* [BirdWeather](https://app.birdweather.com) integration (you will need to be issued a BirdWeather ID -- for now, request that from [@timsterc here](https://github.com/mcguirepr89/BirdNET-Pi/discussions/82))
* [Caddy](https://caddyserver.com) web interface access to all data and logs
* [GoTTY](https://github.com/yudai/gotty) Web Terminal
* [Tiny File Manager](https://tinyfilemanager.github.io/)
* FTP server included
* Automatic extraction of detected data (creating audio clips of detected bird sounds)
* Automatic disk space management, where old audio files are periodically purged
* Spectrograms available for all extractions
* SQLite integration
* [IceCast2](https://icecast.org/) Live audio stream
* [Adminer database maintenance](https://www.adminer.org/)
* Integrated [phpSysInfo](https://github.com/phpsysinfo/phpsysinfo)
* [Apprise Notifications](https://github.com/caronc/apprise) supporting 70+ different notification platforms
* Localization supported