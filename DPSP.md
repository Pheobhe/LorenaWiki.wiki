# Farmacia:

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
