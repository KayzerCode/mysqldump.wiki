Welcome to the mysqldump wiki!

I have customers and their websites. All of them have MySQL Databases.
It is very important to have fresh dump in case if hosted DB become corrupted or evern lost.

This script creates MySQL dump and send it to your email.

TODO:
1. Extract config data to external config file. It could be config.php
- DatabaseName
- DatabaseUser
- DatabasePass

- SmtpServer
- MailUser
- MailPass

- ?
2. Include config data from config file to scripts.
3. Check Mail Errors to be written lo error.log 