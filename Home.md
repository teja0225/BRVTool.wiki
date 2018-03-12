# Welcome to the BRVTool!
###  BRVTool is a tool, in which one can backup, restore and validate their databases online via this tool. 
### Options provided:
**BackUp**

* Database: Provide the credentials required to connect your database and select a database to backup, a directory will be created with your backup SQL file and cs.txt which is a checksum text file created out of the content in the database. The same checksum file will be used during validation. So make sure you don't delete the file.

* Table: Select you table and hit backup button

* All databases: Check backup all databases and hit backup button

**Restore**

* Database: Provide credentials of the MySQL server and select database in which you want to restore your SQL file.

* Table: Provide credentials of the MySQL server and select database in which you want to restore your SQL file.

**Validate**

* Database: Provide the credentials to connect to the MySQL server and select database you want to validate. Later upload the checksum text file generated during backup. Using this checksum file, your data will be validated.

* Table: Provide the credentials to connect to the MySQL server and select database you want to validate. Later upload the checksum text file generated during backup. Using this checksum file, your data will be validated.

* File: If you have not yet restored your SQL yet, but still want to check if your file is consistent, then provide MySQL server credentials, SQL file to check and checksum text file to validate with. 

This tool uses a checksum file created during backup to validate a restored file, hence validation cannot be performed without checksum file. I.e. backup and validation must happen in the same tool.


