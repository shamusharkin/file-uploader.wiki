Copy the image (MyEccMobile.ova) from clydes machine (COMPOZED-NL-16) to your own using scp:

scp localadmin@COMPOZED-NL-16:~/Downloads/MyEccMobile.ova .

open MyEccMobile.ova in virtualbox and click import.

Set up MS SQL Server using the screenshots below:


![Screen 1](https://github.allstate.com/raw/compozed-ars/b2b-portal-ars/master/images/VB_MSSQL/Screen%20Shot%202016-12-14%20at%203.18.13%20PM.png?token=AAAE7koSSN5xRCx5nApEHw9F5p_AHQruks5YYP5MwA%3D%3D)



![Screen Shot 1](https://github.allstate.com/compozed-ars/b2b-portal-ars/blob/master/images/VB_MSSQL/Screen%20Shot%202016-12-14%20at%203.23.15%20PM.png?raw=true)



![Screen Shot 2](https://github.allstate.com/compozed-ars/b2b-portal-ars/blob/master/images/VB_MSSQL/Screen%20Shot%202016-12-14%20at%203.24.14%20PM.png?raw=true)



![Screen Shot 3](https://github.allstate.com/compozed-ars/b2b-portal-ars/blob/master/images/VB_MSSQL/Screen%20Shot%202016-12-14%20at%203.26.24%20PM.png?raw=true)



![Screen shot 4](https://github.allstate.com/compozed-ars/b2b-portal-ars/blob/master/images/VB_MSSQL/Screen%20Shot%202016-12-14%20at%203.26.56%20PM.png?raw=true)



![](https://github.allstate.com/compozed-ars/b2b-portal-ars/blob/master/images/VB_MSSQL/Screen%20Shot%202016-12-14%20at%203.58.03%20PM.png?raw=true)



### You need to run the migrations to set up tables in the DB:
* ./node_modules/knex/bin/cli.js migrate:latest ./node_modules/knex/bin/cli.js seed:run

### Also seed the Partner table:
* ./node_modules/knex/bin/cli.js seed:run
