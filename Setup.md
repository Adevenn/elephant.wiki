In this page, i will explain how to set up _my_netia_.

The whole app is divided in 3 parts. _Database_, _Server App_ and _Client app_.

I personnaly use a raspberry to host my server and database. I don't recommand this.
The best way is to seperate database and server and secure your network as much as possible (look at network segmentation e.g.).

I suggest to add a CRON task on each server to start the app when the server boot.

## Database:

Install PostgreSQL on your database server. https://www.postgresql.org/download/
\
(Don't forget to setup users, port, security, etc...)

Once your server is ready, import config file from https://github.com/Adevenn/my_netia_server
\
https://www.postgresql.org/docs/9.1/backup-dump.html
\
(Modify the config file if necessary)


Once done, your database is ready to store your datas !


## Server:

Copy paste the my_netia_server_OS.exe file from https://github.com/Adevenn/my_netia_server to your server
\
Start the server and add args needed [ipSever, portServer, ipDatabase, portDatabase]

## Client:

