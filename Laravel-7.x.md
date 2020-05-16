# I. Các lỗi thướng gặp 

## 1. Chạy migration bị lỗi 
**Mô tả**
> `SQLSTATE[HY000] [1045] Access denied for user 'phuvoblog'@'localhost' (using password: YES) (SQL: select * from information_schema.tables where table_schema = phuvoblog and table_name = migrations and table_type = 'BASE TABLE')`

>   `at vendor/laravel/framework/src/Illuminate/Database/Connection.php:671`
>     `667|         // If an exception occurs when attempting to run a query, we'll format the error`
>     `668|         // message to include the bindings with SQL, which will make this exception a`
>     `669|         // lot more helpful to the developer instead of just the database's errors.`
>     `670|         catch (Exception $e) {`
>   `> 671|             throw new QueryException(`
>     `672|                 $query, $this->prepareBindings($bindings), $e`
>     `673|             );`
>     `674|         }`
>     `675| `

>       `+46 vendor frames `
>   `47  artisan:37`

**Nguyên nhân :**
* Khả năng password có chứ dấu `#`, dấu này sẽ bị bỏ qua trong `.env`, cho nên passowrd sẽ bị sai
* Password nhập bị sai

## 2. Lỗi Class 'Illuminate\Database\MySqlConnection' not found

**Mô tả**  

> FatalThrowableError in ConnectionFactory.php line 217: Class 'Illuminate\Database\MySqlConnection' not found

**Khắc phục**  

* Xóa toàn bộ folder `vendor`
* Chạy lại `composer install` 

## 3. Lỗi The server requested authentication method unknown to the client

**Mô tả**  
Khi chạy `php artisan migrate`  
> SQLSTATE[HY000] [2054] The server requested authentication method unknown to the client (SQL: select * from information_schema.tables where table_schema = phuvoblog and table_name = migrations and table_type = 'BASE TABLE')

**Nguyên nhân**  
Phiên bản mysql 8 ko tương thích php

**Khắc phục**  
Chạy lệnh


`ALTER USER 'user'@"localhost" IDENTIFIED WITH mysql_native_password BY 'password';`



