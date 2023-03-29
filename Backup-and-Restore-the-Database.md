# Backing up the database

Detection data is stored in an SQLite database called '`birds.db` in the '`scripts`' directory. At any time, you can download a copy (create a backup) of the database using the "Tools" > "File Manager" tool.

To download the database to your laptop, PC, smartphone, or tablet:
1. Go to "Tools"
![image](https://user-images.githubusercontent.com/60325264/162437167-96ee082f-a91e-4efa-8679-b84cf9fce5df.png)
1. "File Manager"
![image](https://user-images.githubusercontent.com/60325264/162437663-57cfe774-4be6-48d0-8f1a-be1354aa4aa6.png)
1. Click the '`scripts`' directory
![image](https://user-images.githubusercontent.com/60325264/162437781-95307dcd-ea1b-43d5-a896-032ac4df5349.png)
1. Select the database
![image](https://user-images.githubusercontent.com/60325264/162437405-90b00951-16b8-4638-9e99-1afbcb84d554.png)
1. And finally, choose to download the database using the buttons to the right
![image](https://user-images.githubusercontent.com/60325264/162438895-356b64ae-201d-4610-ace0-1b51d708ab1c.png)

Note: here are some other files and directories you may want to backup.
```
~/BirdNET-Pi/birdnet.conf
~/BirdNET-Pi/apprise.txt
~/BirdNET-Pi/scripts/birds.db
~/BirdSongs/Extracted/By_Date
~/BirdSongs/Extracted/Charts
```

# Restoring the database

Unfortunately, there is a bug in the "File Manager" that does not properly upload files. The current solution is to either use the command line (Linux and macOS users) or WinSCP (Windows users).**Update: I found the bug and will have this fixed soon!**

### Linux and macOS users
To restore a database from a backed-up `birds.db` database:
```
scp /$HOME/Downloads/birds.db pi@birdnetpi.local:/home/pi/BirdNET-Pi/scripts/birds.db
```

### Windows Users 
(Sorry, no screenshots yet -- I don't have access to a Windows machine. If you do, and are willing to provide screenshots, please let me know and I will be grateful to add them here for other users.
- Download [WinSCP](https://winscp.net).
- Connect to the BirdNET-Pi
- Move the backed-up `birds.db` file so that it replaces the `birds.db` file on the BirdNET-Pi in `/home/pi/BirdNET-Pi/scripts/birds.db`. 