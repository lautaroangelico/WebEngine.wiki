# How to add SQLSRV drivers to XAMPP 8.2.12<br>

<br>

1. Download and Install XAMPP 8.2.12 / PHP 8.2.12<br>
[https://www.apachefriends.org/download.html](https://www.apachefriends.org/download.html)

<br>

2. Download the Microsoft Drivers for PHP for SQL Server<br>
[https://learn.microsoft.com/en-us/sql/connect/php/download-drivers-php-sql-server?view=sql-server-ver16](https://learn.microsoft.com/en-us/sql/connect/php/download-drivers-php-sql-server?view=sql-server-ver16)

<br>

3. Extract the following drivers to `C:\xampp\php\ext`
    - php_pdo_sqlsrv_82_ts_x64.dll
    - php_sqlsrv_82_ts_x64.dll

<br>

4. Open the file `C:\xampp\php\php.ini` with notepad and find `extension=pdo_sqlite`, add the following below:
    - extension=php_pdo_sqlsrv_82_ts_x64
    - extension=php_sqlsrv_82_ts_x64

<br>

5. Restart Apache

***

### Important !!!
> XAMPP is a development environment, and it is not recommended to use for a live website.<br>
> We highly recommend that you host your website in a VPS server separate from your game server for better performance and security.