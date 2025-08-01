* cree el directorio que no encontraba
*detengo el sql
```
sudo systemctl stop mysql 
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


```
sudo su mysql (SIEMPRE)

```

```
2023-05-18T15:57:26.218255Z 3 [Note] Access denied for user 'root'@'localhost' (using password: YES)
o
ERROR 2002 (HY000): Can't connect to local MySQL server through socket '/var/run/mysqld/mysqld.sock' (2)
```