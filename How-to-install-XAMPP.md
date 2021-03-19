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