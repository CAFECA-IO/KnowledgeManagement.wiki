### Step 1 — [Install MariaDB](https://github.com/CAFECA-IO/KnowledgeManagement/wiki/%E5%AE%89%E8%A3%9DMariaDB%E8%B3%87%E6%96%99%E5%BA%AB)

!!! IMPORTANT install sql-like db before phpadmin

### Step 2 — Installing Apache and Updating the Firewall

```shell=
sudo apt update
sudo apt install apache2
```

### Step 3 — Installing PHP
```shell=
sudo apt update
sudo apt install php libapache2-mod-php php-mysql
```

### Step 4 — Installing phpMyAdmin
運行以下命令將這些軟件包安裝到您的系統上。但請注意，安裝過程需要您做出一些選擇以正確配置 phpMyAdmin。
```shell=
sudo apt update
sudo apt install phpmyadmin 
```
* For the server selection, choose apache2, Hit SPACE, TAB, and then ENTER to select Apache.
* Select Yes when asked whether to use dbconfig-common to set up the database
* You will then be asked to choose and confirm a MySQL application password for phpMyAdmin

#### Error handle
[if phpmyadmin "Not Found" after install on Apache, Ubuntu](https://stackoverflow.com/questions/26891721/phpmyadmin-not-found-after-install-on-apache-ubuntu)
add this line into /etc/apache2/apache2.conf
```
Include /etc/phpmyadmin/apache.conf
```
```
sudo vi /etc/apache2/apache2.conf
```
After doing this: 
```
sudo systemctl restart apache2
```

Boom! There you go~
