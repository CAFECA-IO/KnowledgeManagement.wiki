## Install MariaDB

### Environment
Ubuntu 20.04 LTS 代號 focal

### 安裝版本
MariaDB v10.6

#### 1. 新增第三方PPA儲存庫
```=shell
sudo apt-get install software-properties-common -y
sudo apt-key adv --fetch-keys 'https://mariadb.org/mariadb_release_signing_key.asc'
sudo add-apt-repository 'deb [arch=amd64,arm64,ppc64el] https://ftp.ubuntu-tw.org/mirror/mariadb/repo/10.6/ubuntu focal main'
```

#### 2. 安裝MariaDB資料庫
```=shell
sudo apt-get update
sudo apt-get install mariadb-server mariadb-client -y 
```
安裝完服務就已經啟動了，可以使用下列語法檢查
```=shell
sudo systemctl status mariadb
```
讓開機自動啟動MariaDB
```=shell
sudo systemctl enable mariadb
```
#### 3. 初始設定MariaDB資料庫的安全性
```=shell
sudo mysql_secure_installation
```
初始化MariaDB會需要回答幾個問題，如下：
1. Enter current password for root (enter for none):
   輸入root密碼，預設MariaDB沒有密碼，直接按enter就好了。
2. Switch to unix_socket authentication [Y/n]
   切換到unix_socket身份驗證，這是一種在10.4.3版新增的身份驗證方式，沒有強制使用，輸入n。
3. Change the root password? [Y/n]
   修改資料庫root帳號密碼，輸入y。
4. New password:
   輸入要設定的root帳號密碼
5. Re-enter new password:
   再輸入一次輸入要設定的root帳號密碼
6. Remove anonymous users? [Y/n]
   移除匿名帳號，輸入y。
7. Disallow root login remotely? [Y/n]
   不允許遠端使用root帳號登入，這邊我是輸入n，不過考量安全性應該要輸入y。
8. Remove test database and access to it? [Y/n]
   移除測試資料庫與帳號，輸入y。
9. Reload privilege tables now? [Y/n]
   重新載入權限設定，輸入y。
   
   
#### 4. 登入MariaDB
```
sudo mysql -u <資料庫使用者名稱> -p
```
##### 使用 root 登入MariaDB
```
sudo mysql -u root -p
```
[optional] 修改 root 密碼
```
ALTER USER 'root'@'localhost' IDENTIFIED BY 'new password';
```

#### 5. 建立一個新的資料庫
```=shell
DROP DATABASE IF EXISTS <資料庫名稱>;
CREATE DATABASE <資料庫名稱>;
```
ex:
```=shell
DROP DATABASE IF EXISTS tidebitstaging;
CREATE DATABASE tidebitstaging;
```
#### 6. 建立USER
```=shell
CREATE USER <資料庫使用者名稱>@<host> IDENTIFIED BY '<密碼>';
CREATE USER IF NOT EXISTS <資料庫使用者名稱>@<host> IDENTIFIED BY '<密碼>';
CREATE USER OR REPLACE <資料庫使用者名稱>@<host> IDENTIFIED BY '<密碼>';
```
##### USER Host 設置
如果未提供host，則假定為“%”。

- 主機名匹配不區分大小寫。 主機名可以匹配域名或 IP 地址。 使用“localhost”作為主機名以僅允許本地客戶端連接。
- 可以使用網絡掩碼來匹配使用“base_ip/netmask”作為主機名的 IP 地址範圍。 如果以下條件為真，則 IP 地址為 ip_addr 的用戶將被允許連接：
ex:
```=shell
CREATE USER 'maria'@'247.150.130.0/255.255.255.0';
```
##### 查看 USER
```=shell
SELECT User FROM mysql.user;
SELECT User, Host FROM mysql.user WHERE Host <> 'localhost';
```
#### 7. [設定USER 權限](https://mariadb.com/kb/en/grant/#syntax)

##### 全部權限
```=shell
GRANT ALL PRIVILEGES ON <資料庫名稱>.* TO <資料庫使用者名稱>@<host> IDENTIFIED BY '<密碼>';
FLUSH PRIVILEGES;
\q
```
##### 設置 user 有某一 Database 全部 Data 及 Structure 權限
```
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, INDEX, ALTER, CREATE TEMPORARY TABLES, CREATE VIEW, EVENT, TRIGGER, SHOW VIEW, CREATE ROUTINE, ALTER ROUTINE, EXECUTE ON <資料庫名稱>.* TO <資料庫使用者名稱>@<host> IDENTIFIED BY '<密碼>';
FLUSH PRIVILEGES;
```
##### 權限級別
權限可以全局設置，針對整個數據庫、針對table或routine，或者針對table中的各個column。某些權限只能設置在某些級別。
* 使用 *.* 為 priv_level 授予全局權限 priv_type。全局權限包括管理數據庫和管理用戶帳戶的權限，以及所有表、函數和過程的權限。全局權限存儲在 mysql.user 表中。
* 數據庫權限 priv_type 使用 db_name.* 授予 priv_level，或者僅使用 * 來使用默認數據庫。數據庫權限包括創建表和函數的權限，以及數據庫中所有表、函數和過程的權限。數據庫權限存儲在 mysql.db 表中。
* 表權限 priv_type 使用 db_name.tbl_name 授予 priv_level，或僅使用 tbl_name 指定默認數據庫中的表。 TABLE 關鍵字是可選的。表權限包括選擇和更改表中數據的能力。可以為各個列授予某些表權限。
* 通過為 priv_level 指定一個表並在特權類型之後提供一個列列表來授予列權限 priv_type。它們允許您準確控制用戶可以選擇和更改表中的哪些列。
* 函數權限 priv_type 使用 FUNCTION db_name.routine_name 授予 priv_level，或者僅使用 FUNCTIONroutine_name 來指定默認數據庫中的函數。
* 過程權限 priv_type 使用 PROCEDURE db_name.routine_name 授予 priv_level，或者僅使用 PROCEDUREroutine_name 來指定默認數據庫中的過程。過程權限 priv_type 使用 PROCEDURE db_name.routine_name 授予 priv_level，或者僅使用 PROCEDUREroutine_name 來指定默認數據庫中的過程。

##### 看 USER 有哪些權限
```=shell
SHOW GRANTS;
SHOW GRANTS FOR CURRENT_USER;
SHOW GRANTS FOR '<username>'@'<host>';
```
##### revoke USER 權限
```shell=
REVOKE ALL PRIVILEGES, GRANT OPTION FROM '<username>'@'<host>';
FLUSH PRIVILEGES;
\q
```

##### 刪除USER
step 1: revoke privileges
```
REVOKE ALL PRIVILEGES, GRANT OPTION FROM '<username>'@'<host>';
```
step 2: 刪除USER
```
DROP USER '<username>'@'<host>';
```
#### 6. [MariaDB on aws ubuntu for Remote Client Access](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ConnectToMariaDBInstance.html)
The connection information for a DB instance includes its endpoint, port, and a valid database user, such as the master user. For example, suppose that an endpoint value is ec2-54-180-120-237.ap-northeast-2.compute.amazonaws.com.

then create user with this host:
```=shell
// CREATE USER
CREATE USER 'tidebitstaging'@'ec2-54-180-120-237.ap-northeast-2.compute.amazonaws.com' IDENTIFIED BY 'tidebitstaging';
// GRANT PRIVILEGES
GRANT ALL PRIVILEGES ON tidebitstaging.* TO 'tidebitstaging'@'ec2-54-180-120-237.ap-northeast-2.compute.amazonaws.com' IDENTIFIED BY 'tidebitstaging';
// FLUSH PRIVILEGES
FLUSH PRIVILEGES;
```
on Node.js
```=javascript
const mariadb = require('mariadb');
const pool = mariadb.createPool({
     host: 'ec2-54-180-120-237.ap-northeast-2.compute.amazonaws.com', 
     user:'tidebitstaging', 
     password: 'tidebitstaging',
     database: "tidebitstaging",
     connectionLimit: 5
});
async function main() {
   let conn;

   try {
      conn = await fetchConn();

      // Use Connection
      var rows = await get_contacts(conn);
      for (i = 0, len = rows.length; i < len; i++) {
         console.log("Total connections: ", pool.totalConnections());
         console.log("Active connections: ", pool.activeConnections());
         console.log("Idle connections: ", pool.idleConnections());

         console.log(`${rows[i].first_name} ${rows[i].last_name} <${rows[i].email}>`);
      }
   } catch (err) {
      // Manage Errors
      console.log(err);
   } finally {
      // Close Connection
      if (conn) conn.end();
   }
}

// Fetch Connection
async function fetchConn() {
   let conn = await pool.getConnection();
   console.log("Total connections: ", pool.totalConnections());
   console.log("Active connections: ", pool.activeConnections());
   console.log("Idle connections: ", pool.idleConnections());
   return conn;
}

//Get list of contacts
async function get_contacts(conn) {
   return await conn.query("SELECT first_name, last_name, email FROM test.contacts");
}
main();
```

#### 7. 移除MariaDB資料庫
Step 1：備份資料庫資料。
```=shell
mkdir ~/DB-backup
```
備份全部資料
```=shell
sudo mysqldump --all-databases -u root -p > /home/$USER/DB-backup/backup.sql
```
備份部份資料
```=shell
sudo mysqldump -u <資料庫使用者名稱> -p <資料庫名稱> > /home/$USER/DB-backup/backup.sql
```
Step 2：查看MariaDB資料庫版本和執行狀態：
```=shell
sudo systemctl status mariadb
```
Step 3：停止MariaDB服務。
```=shell
sudo systemctl stop mariadb
```
Step 4：執行『purge』指令從系統移除MariaDB相關套件，移除過程中會再跟你確認是否需要移除所有資料庫的資料，選擇『Yes』進行移除。
```=shell
sudo apt-get purge "mariadb*" -y
```
Step 5：執行『autoremove』指令來移除MariaDB殘留的相關配置檔案：
```=shell
sudo apt-get autoremove -ysudo apt-get autoremove -y
```
Step 6：再次查看MariaDB狀態，應該可以看到『service could not be found』找不到服務訊息。
```=shell
sudo systemctl status mariadb
```


#### 常用指令
```=shell
$ sudo systemctl enable mariadb         // 開機自動啟動服務
$ sudo systemctl start mariadb          // 啟動服務
$ sudo systemctl stop mariadb           // 停止服務
$ sudo systemctl restart mariadb        // 重新啟動服務
$ sudo systemctl status mariadb         // 查看服務狀態
```
#### Reference
* [維基百科 - MariaDB](https://zh.wikipedia.org/wiki/MariaDB)
* [MariaDB官方網站](https://mariadb.org/)
* [MariaDB unix_socket 說明](https://mariadb.com/kb/en/authentication-plugin-unix-socket/)
* [Debian/Ubuntu 環境安裝 MariaDB 資料庫伺服器](https://www.kjnotes.com/devtools/109)
* [Connection Pools with MariaDB Connector/Node.js (Promise API)](https://mariadb.com/docs/clients/mariadb-connectors/connector-nodejs/promise/connection-pools/)

#### reading list
* [MariaDB 使用方式](https://blog.gtwang.org/linux/centos-7-install-mariadb-mysql-server-tutorial/)
* [Anonymous Accounts](https://mariadb.com/kb/en/create-user/#anonymous-accounts)