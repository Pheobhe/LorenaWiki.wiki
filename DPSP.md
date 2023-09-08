# Farmacia:

## Errores Codegniter:
  ``` 
   An Error Was Encountered:   The Encrypt library requires the Mcrypt extension.
   Solucion:
    
   sudo apt-get install php-pear php8.1-dev
   sudo apt-get -y install gcc make autoconf libc-dev pkg-config
   sudo apt-get -y install gcc make autoconf libc-dev pkg-config
   sudo apt-get -y install libmcrypt-dev
   Puede elegir su versión de mcrypt según la versión de php [Leer](https://pecl.php.net/package/mcrypt)

   sudo pecl install mcrypt-1.0.5 (para la v 8.1)
     ```
    Para editar archivo php.ini desde consola: sudo gedit /etc/php/8.1/cli/php.ini
    ```
   ;extension=/usr/lib/php/20190902/mcrypt.so
   ;extension=mcrypt.so

   También puedes reiniciar php-fpm

   sudo service php7.4-fpm restart
   Finalmente, ¿cómo puedo verificar que mycrpt esté instalado o no? (Nota: cierre su terminal y ábralo nuevamente)
   php -m | grep mcrypt
  ```
```
 Clonar desde gitLab el proyecto a local rama origin/produccionserver por https
```
### Modificar conexiones en:

```
database.php:

 'hostname' => '172.16.1.209', X 'localhost'
 'username' => 'salud', X  'root',
 'password' => 'jhtREAfsd4', X '',
 'database' => 'farmacia', idem

```
### Creación de usuarios

```
Mediante remmina server salud  10.42.8.81 a workbench, sino desde windows en mi note: tienen que agregar nombre, legajo, correo oficial y rol.
```

```
config.php:

$config['base_url'] = 'https://www.spb.gba.gov.ar/farmacia'; X $config['base_url'] = 'http://localhost/farmacia';

```

# Libreria:


```
 Acceder por Remmina
```

```
https://10.42.8.81/libreria/index.php/Dashboard# 

```

```
http://localhost/phpmyadmin/index.php

```
