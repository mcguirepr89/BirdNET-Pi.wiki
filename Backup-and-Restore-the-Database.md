# Soon to be out-dated -- DB switching to SQLite -- backups will simply require copying the `/home/pi/BirdNET-Pi/scripts/birds.db` file
The steps I outline here are the recommended backup and restoration methods.

## Using the "Database Maintenance" Tool (Adminer)
You can very easily create a backup of your database using the "System" > "Tools" > "Database Maintenance" tool. 
### Create the backup
1. To do so, open the "Database Maintenance" tool and connect to the database (i.e., login to Adminer to connect to the database)
    ![image](https://user-images.githubusercontent.com/60325264/153716076-67bc099a-5193-4c93-9745-52e2c618bfb3.png)
1. Once connected, click the "Export" link on the left side of the window, which will bring you to the page you see below.
    ![image](https://user-images.githubusercontent.com/60325264/153715972-6ac8cb7e-4ca6-41c1-96ab-8d0e425a6372.png)
1. Choose "`gzip`" as the **Output**, "`SQL`" as the **Format**, and leave everything else as is.
1. Finally, click **Export** and you will begin downloading a copy of your database.
### Restore the backup
1. To restore the backup, you will again use the "Database Maintenance" tool to connect to the database (login to Adminer)
    ![image](https://user-images.githubusercontent.com/60325264/153716219-27993497-c94f-47b3-95aa-5767abd7498e.png)
1. Once connected, click the "Import" link on the left side of the window, which will bring you to the page you see below
    ![image](https://user-images.githubusercontent.com/60325264/153716242-214af684-b15c-4e28-ba1d-06ae1a20bb36.png)
1. Click the "Choose Files" button to select the database backup you created (you will see the file name to the right of "Choose Files" after you have selected it).
    ![image](https://user-images.githubusercontent.com/60325264/153716281-1bb49555-7a62-467a-8e82-c5231727d6ed.png)
1. Finally, click **Execute** and you will see that the database has been restored.
    ![image](https://user-images.githubusercontent.com/60325264/153716334-a0c824b3-8dda-4f51-9980-bfdbc4236f93.png)
That's it! You restored the database!
## Using `mysqldump` and `mysql`
You can also create and restore backups in the command line, though it is not quite as easy as the method above.
### Create the backup
1. First, ensure you have your database password handy (preferably in the clipboard ready to paste).
1. With your database password handy, issue the command below, which will prompt you for the password:
    ```
    mysqldump -ubirder -p birds detections > /home/pi/BirdNET-Pi/scripts/detections.sql
    ```
    The command above created a backup of the `detections` table of the `birds` database and placed that file in the `scripts` directory.
1. Use the "System" > "Tools" > "File Manager" tool to navigate to the `scripts` directory and download a copy of the `detections.sql` file.
### Restore the backup
1. Using the "System" > "Tools" > "Database Maintenance" tool, upload the `detections.sql` backup file to the `scripts` directory.
1. In a terminal, change the permissions of the backup so that `pi` owns and can use the backup.
    ```
    sudo chown pi:pi /home/pi/BirdNET-Pi/scripts/detections.sql
    ```
1. Then restore the backup (the command below will prompt you for your _new_ installation's database password, so don't use the password from the old database).
    ```
    mysql -ubirder -p birds < /home/pi/BirdNET-Pi/scripts/detections.sql
    ```
That's it! You restored the database!