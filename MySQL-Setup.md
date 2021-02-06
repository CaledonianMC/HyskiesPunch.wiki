# MySQL Database Setup
Here you can find information on how to set up this plugin with MySQL. If you've never used MySQL before, it's recommended to read this first. MySQL is required to store player data. Most hosting services provide users with a free database, so it's recommended to use that.

### General Setup
When you first install the plugin, two files will be generated. Open the config.yml file in the /plugins/HyskiesPunch folder. At the very top is a configuration section named "mysql". From there you will see "host, database, username, password, and port". Copy & Paste the information provided by your hosting service. Reboot the plugin, and run /hp status sql.

1. Install plugin & reboot server
2. Open config.yml in /plugins/HyskiesPunch
3. Copy & Paste login information
4. Reboot server & rejoin.
5. Run /hp status sql. If it says "Connected" then everything worked.

### Local Setup (XAMPP)
Install [XAMPP](https://www.apachefriends.org/index.html). After it's installed in loaded, start the Apache and MySQL modules. Once everything is running, click "admin" on the MySQL module. On the very left side, every database will be shown, and at the top you can create a new database using "new". Input "hyskiespunch", and choose "utf8mb4_general_ci", then click create. Below is the correct configuration.

![](https://i.imgur.com/3JnHlg3.png)