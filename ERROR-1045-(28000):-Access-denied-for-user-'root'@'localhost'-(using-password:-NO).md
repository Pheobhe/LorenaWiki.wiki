systemctl stop mysql destengo el sql
sudo mkdir -p /var/run/mysqld cree el directorio que no encontraba
sudo chown mysql:mysql /var/run/mysqld
sudo mysqld_safe --skip-grant-tables &
mysql -u root
mysql> FLUSH PRIVILEGES; doy priv
mysql> ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'lorena'; aca cambio la pass
