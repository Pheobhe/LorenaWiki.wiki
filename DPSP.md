# Farmacia:

 ```
pass Prod sadmin/admin = DPSP%BG866
 ```

# Entrar a Farmacia qa
```
https://farmacia-qa.mjus.gba.gob.ar/
 ```
 ```
pass Qa sadmin/admin = DPSP%BG756
 ```
 ```
# Entrar a Libreria qa
```
https://libreria-qa.mjus.gba.gob.ar/
 ```
 ```
pass Libreria prod y qa = sadmin/admin = DPSP%BG756
 ```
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
Para acceder a la db, entro a la virtual [10.42.8.81](http://10.42.8.81/phpmyadmin/), como localhost y root sin pass, ahi modifico los usuarios
```

```
 Acceder por Remmina
```

```
https://10.42.8.81/libreria/index.php/Dashboard# 
conexion MJus:
servidor 10.42.8.81
User:Server_Sistemas
Pass Dpsp2020-fp
```

```
http://localhost/phpmyadmin/index.php

```

### TODO SALUD desp modificarlo
```
[18:37, 11/5/2023] Berni Iturrald: y accede por escritorio remoto a la 10.42.8.81
[18:37, 11/5/2023] Berni Iturrald: con tus credenciales de la pc de salud
[19:10, 12/5/2023] Berni Iturrald: lore
[19:10, 12/5/2023] Berni Iturrald: ya esta
[19:10, 12/5/2023] Berni Iturrald: podes probarlo
[19:10, 12/5/2023] Berni Iturrald: https://sistemassalud.mjus.gba.gob.ar/www/unificado/
[19:10, 12/5/2023] Berni Iturrald: https://sistemassalud.mjus.gba.gob.ar/MESYA/
[19:10, 12/5/2023] Berni Iturrald: https://sistemassalud.mjus.gba.gob.ar/libreria/
[0:57, 12/5/2023] Berni Iturrald: después de la migracion seria
https://sistemassalud.mjus.gba.gob.ar/libreria/
https://sistemassalud.mjus.gba.gob.ar/mesya
[0:57, 12/5/2023] Berni Iturrald: y seria la 10.42.8..81


```
