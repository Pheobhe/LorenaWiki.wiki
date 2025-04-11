```
#PARA ESTABLECER LAS CONEXIONES DE MYSQL WORKBENCH USO LOS PARAMETROS DE VSC
```
Libreria: user=user pass=pass puerto 3312
Farmacia: user=user pass=pass puerto 3310
FarmaciaOld: user=user_old pass=pass_old puerto 3311
```
# Error en mysql:
```
Probé esto y funcionó:

sudo apt autoremove --purge mysql-server\* mariadb-server\*
sudo rm -rf /var/lib/mysql
sudo rm -rf /etc/mysql/
sudo mkdir -p /etc/mysql/conf.d
sudo apt install mysql-server
Nota: asegúrese de hacer una copia de seguridad de sus datos , porque estos comandos borrarán todos sus datos de MySQL .
```


# Para restablecer la contraseña:

```
* Detener mysql: sudo /etc/init.d/mysql stop o sudo service mysql stop
* Inicie MySQL en modo seguro: sudo mysqld_safe --skip-grant-tables &
* Inicie sesión en MySQL usando root: mysql -u root
* Seleccione la base de datos MySQL para usar: use mysql;
* Restablecer la contraseña: ALTER USER 'root'@'localhost' IDENTIFIED BY '1234';
* Vaciar los privilegios:FLUSH PRIVILEGES;
* Quit
* Reiniciar el servidor: sudo service mysql start
* Iniciar sesión con una nueva contraseña : mysql -u root -p
* ver bases de datos: dentro de mysql : sudo mysql --user=root mysql : show databases;
* *En mi caso al root, le puse P: 1234 y al userAlc: p 123456.
    ```
    mysql> CREATE USER ‘lorena’@’%’ IDENTIFIED BY ‘lorena’
    -> SHOW GRANTS FOR ‘lorena’@’%’
    -> GRANT ALL PRIVILEGES ON * . * TO 'lorena'@'%'
    -> FLUSH PRIVILEGES
    ```
```
```
[Link Instalacion en Ubuntu](https://muylinux.xyz/como-instalar-mysql-workbench-en-ubuntu-20-04/)
> 1. Recordar copiar la versión del paquete descargado
> 2. Recordar verificar la versión del SO
```
```
### ERROR 1045 (28000): Acceso denegado para el usuario 'root'@'localhost' (con contraseña: SÍ)
[Solucion](https://dev-to.translate.goog/navidmansuri5155/how-to-slow-error-1045-28000-access-denied-for-user-root-localhost-using-password-yes-33cp?_x_tr_sl=en&_x_tr_tl=es&_x_tr_hl=es&_x_tr_pto=sc)
```
### Instalar Xampp
```
> Ver version de Xampp "php -v"
> > [Tuto Xampp](https://todoxampp.com/descargar-e-instalar-xampp-para-linux-ubuntu/#descargar_xampp)
```
### Instalar Mysql Workbench
```
[Tuto Instalacion](https://www.youtube.com/watch?v=_RauQZZlBaA)
> sudo apt-get update
> sudo apt-get upgrade
> mysql --version (verificar version de msql e instalacion)
> sudo apt-get install mysql-server
> man mysql (comandos con los que podemos trabajar)
> mysql -u -root -p (para el passw) 
> Error: ERROR 1045 (28000): Access denied for user '-root'@'localhost' (using password: NO)
> Entro como super usuario usando: Sudo su

> apt update
> apt upgrade

> sudo mysql -u root -p (sin el guion del root)

## Nuevo user en mysql

[phpmyadmin](https://www.digitalocean.com/community/tutorials/crear-un-nuevo-usuario-y-otorgarle-permisos-en-mysql-es)

> CREATE USER ‘lorena’@’%’ IDENTIFIED BY ‘lorena’

> ver privilegios de ese user SHOW GRANTS FOR ‘lorena’@’%’

> asigno los permisos para esa bd en especifico : GRANT type_of_permission ON database_name.table_name TO ‘username’@’localhost’

> GRANT ALL PRIVILEGES ON * . * TO 'lorena'@'%'

> FLUSH PRIVILEGES


mysql -h localhost -u root -p

```
### Permisos cuando quiero acceder local
```
> Para mi usuario root@localhost mysql durante la instalación, se le asignó un complemento llamado auth_socket, que permite que el usuario 
> "root" de Unix inicie sesión como un usuario "root" de mysql sin contraseña, pero no permite iniciar sesión como otro usuario de Unix.  
> Entonces, para solucionarlo, debe desactivar este complemento y configurar la autenticación habitual:
> > > open Linux terminal
> > > enter "sudo mysql"
> > > Verá "mysql >", lo que significa que se ha conectado a mysql como usuario 'raíz' de Unix y puede escribir consultas SQL.
> > > ingrese la consulta SQL para cambiar la forma en que iniciará sesión:
> > > ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'root';
```
### Info de conexiones

![image](https://user-images.githubusercontent.com/88856308/225301533-e53dddc2-f56d-4ab2-aae1-5ccd38acb493.png)
```
 host: 10.25.1.9 port: 3310 username: 'salud' password:'jhtREAfsd4'
```
![image](https://user-images.githubusercontent.com/88856308/225301672-543433b2-8547-4a01-97b7-c6d70b7cb33b.png)
![image](https://user-images.githubusercontent.com/88856308/225301722-83eb8643-442f-45ed-bd2a-557b6cc8c68d.png)


```
para farmacia: 
  puerto: 3310
  DB_HOST=database
  DB_USER=root
  DB_PASS=una_pass
  DB_NAME=farmacia  
  puerto: 3311
  DB_OLD_HOST=database19a23
  DB_OLD_USER=root
  DB_OLD_PASS=una_pass_old
  DB_OLD_NAME=farmacia
```
```
Para libreria:
  Puero: 3312
  DB_HOST=database
  DB_USER=root
  DB_PASS=una_pass
  DB_NAME=libreria  
```