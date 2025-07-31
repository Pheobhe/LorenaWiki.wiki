* cree el directorio que no encontraba
```
stop mysql destengo el sql
```
```
sudo mkdir -p /var/run/mysqld 
```
```
sudo chown mysql:mysql /var/run/mysqld
```
```
sudo mysqld_safe --skip-grant-tables &
```
```
mysql -u root
```
*doy priv
```
mysql> FLUSH PRIVILEGES; 
```

*aca cambio la pass
```
mysql> ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'lorena'; 
```