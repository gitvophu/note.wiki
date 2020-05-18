### 1. Gỡ cài đặt mysql hiện tại (nếu chưa cài thì bỏ qua bước này)
- Nếu hiện tại đã cài đặt mysql thì hãy gỡ nó trước

`$ sudo apt-get remove --purge mysql-server mysql-client mysql-common -y  `

`$ sudo apt-get autoremove -y  `

`$ sudo apt-get autoclean    `

`$ rm -rf /etc/mysql  `

### 2. Cài đặt  

`$ wget -c https://repo.mysql.com//mysql-apt-config_0.8.13-1_all.deb  `

`sudo dpkg -i mysql-apt-config_0.8.13-1_all.deb  `

`sudo apt update  `

`sudo apt-get install mysql-server  `

### 3. Cách reset password root 

 Chạy lệnh sau và nhập lại mật khẩu mới.

`mysql_secure_installation`  

### 4. Cách tạo user và gán quyền  
Lưu ý : 
- Khi mới chạy `mysql_secure_installation` xong, thì login mysql bằng lệnh `sudo mysql -uroot -p`
- Khi setup `mysql_secure_installation` xong. Cần phải tạo user khác để login thì mới được. tài khoản root có thể ko cho kết nối trực tiếp



Chạy lệnh :
Tạo user  
`CREATE USER 'phuvo'@'localhost' IDENTIFIED BY 'Phu6969@@';`  

Sử dụng native password  
`ALTER USER 'phuvo'@'localhost' IDENTIFIED WITH mysql_native_password BY 'Phu6969@@';`  

Gán quyền  
`GRANT ALL PRIVILEGES ON * . * TO 'newuser'@'localhost';`  

Cập nhật lại quyền mới  
`FLUSH PRIVILEGES;`  


