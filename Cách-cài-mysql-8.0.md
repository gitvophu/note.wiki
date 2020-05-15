### 1. Gỡ cài đặt mysql hiện tại (nếu chưa cài thì bỏ qua bước này)
- Nếu hiện tại đã cài đặt mysql thì hãy gỡ nó trước

`sudo apt-get remove --purge mysql*  `  
`sudo apt-get purge mysql*  `  
`sudo apt-get autoremove  `  
`sudo apt-get autoclean  `  
`sudo apt-get remove dbconfig-mysql  `  
`sudo apt-get dist-upgrade  `  
`sudo apt-get install mysql-serverYou will get this type of  `  

### 2. Cài đặt  

`$ wget -c https://repo.mysql.com//mysql-apt-config_0.8.13-1_all.deb  `

`sudo dpkg -i mysql-apt-config_0.8.13-1_all.deb  `

`sudo apt update  `

`sudo apt-get install mysql-server  `

### 3. Cách reset password root 

 Chạy lệnh sau và nhập lại mật khẩu mới.

`mysql_secure_installation`  

### 4. Cách tạo user và gán quyền  

Chạy lệnh :

`CREATE USER 'newuser'@'localhost' IDENTIFIED BY 'password';`  

`GRANT ALL PRIVILEGES ON * . * TO 'newuser'@'localhost';`  