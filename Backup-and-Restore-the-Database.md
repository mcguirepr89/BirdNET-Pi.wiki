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
1. WinSCP will open with a login prompt. Enter the hostname of your pi, its username and password. and click Login.  
![Screenshot 2023-04-11 111747](https://user-images.githubusercontent.com/81889558/231604507-93980026-5127-4c68-80ae-f7d7872f0828.png)

2. If it's your first time connecting to the host it'll present a warning. Click yes.  
![Screenshot 2023-04-11 111829](https://user-images.githubusercontent.com/81889558/231605199-e1044410-b5a5-4e78-ac6e-c3c1753ef149.png)

3. The left side is your PC's directory and the right is your Pi's. On the Pi side, open the BirdNET-Pi directory  
![Screenshot 2023-04-11 111918](https://user-images.githubusercontent.com/81889558/231605952-6aef76fc-4888-4c87-831e-dc80276b8c60.png)

4. Open the scripts directory and find birds.db   
![Screenshot 2023-04-11 112039](https://user-images.githubusercontent.com/81889558/231606074-614616c9-6d74-4ba5-aa80-57f1443cfee3.png)

5. Click and drag or copy/paste birds.db from your PC's directory to your Pi side.

![image](https://user-images.githubusercontent.com/81889558/231610562-029894d3-b165-4776-a38b-d316fae0a9d6.png)  

![image](https://user-images.githubusercontent.com/81889558/231610773-cafc0ecb-aa6a-4325-9efc-d1b43836efc9.png)
