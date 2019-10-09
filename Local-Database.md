## Local Setup
We will be using MySQL 5.7 for this project because its available for both Windows and MacOS. Here is the download link:
[MySQL 5.7.27](https://dev.mysql.com/downloads/mysql/5.7.html#downloads)

### Windows
1. Navigate to **Go to Download Page**
<a href="https://imgur.com/w9SQf3X"><img src="https://i.imgur.com/w9SQf3X.png" title="source: imgur.com" /></a>

2. Download the web-community MSI Installer (16.4 Mb)
### Mac
1. Download the DMG Archive
<a href="https://imgur.com/2tAuVaM"><img src="https://i.imgur.com/2tAuVaM.png" title="source: imgur.com" /></a>

### Installer
Run the installer and follow the instructions below.

<a href="https://imgur.com/4WzDcX9"><img src="https://i.imgur.com/4WzDcX9.png" title="source: imgur.com" /></a>

Choose **MySQL Server 5.7.27** only. Note, you have to filter through previous releases to see versions other than 8.0.
<a href="https://imgur.com/sy6Nadc"><img src="https://i.imgur.com/sy6Nadc.png" title="source: imgur.com" /></a>
<a href="https://imgur.com/3OJxZLl"><img src="https://i.imgur.com/3OJxZLl.png" title="source: imgur.com" /></a>
<a href="https://imgur.com/YmcKNvN"><img src="https://i.imgur.com/YmcKNvN.png" title="source: imgur.com" /></a>

Click Next and set a MySQL root password. Set the same password in `main/resources/application.properties` in Spring with user=root. 

<a href="https://imgur.com/fCw17vd"><img src="https://i.imgur.com/fCw17vd.png" title="source: imgur.com" /></a>
<a href="https://imgur.com/5oxBqaq"><img src="https://i.imgur.com/5oxBqaq.png" title="source: imgur.com" /></a>
<a href="https://imgur.com/aeZUJbr"><img src="https://i.imgur.com/aeZUJbr.png" title="source: imgur.com" /></a>

You can now access it in MySQL workbench.
