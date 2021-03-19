[Install link](https://vitux.com/how-to-install-xampp-on-your-ubuntu-18-04-lts-system/)
```
chmod 755 xampp-linux-x64-8.0.3-0-installer.run
ls -l xampp-linux-x64-8.0.3-0-installer.run
sudo ./xampp-linux-x64-8.0.3-0-installer.run
sudo /opt/lampp/lampp start
```
if needed, then use 
```
sudo apt install net-tools
```
Check installation is complete or not. 
```
http://localhost
http://localhost/phpmyadmin
```

if you ever need to open:

```
mamun@hpro:~$ cd /opt/lampp
mamun@hpro:/opt/lampp$ sudo ./manager-linux-x64.run
```



If database Stop, 
```
service mysql stop
sudo /opt/lampp/lampp start
```




**Open Mysql from terminal:**

```
mamun@hpro:~$ mysql
ERROR 2002 (HY000): Can't connect to local MySQL server through socket '/var/run/mysqld/mysqld.sock' (2)
mamun@hpro:~$ sudo mysql
[sudo] password for mamun: 
ERROR 2002 (HY000): Can't connect to local MySQL server through socket '/var/run/mysqld/mysqld.sock' (2)
mamun@hpro:~$ service mysql start
mamun@hpro:~$ sudo mysql
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 8
Server version: 8.0.23-0ubuntu0.20.04.1 (Ubuntu)

Copyright (c) 2000, 2021, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> 

```
