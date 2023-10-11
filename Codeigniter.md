## Debbuger: cuando necesito inspeccionar valores.

````
Colocar debbuger; como punto de interrupcion en calquier archivo js, ir ejecutando paso a paso y colocar funciones, variables, constantes en console para inspeccionar sus valores.
````

## consultar json
https://jsonformatter.curiousconcept.com/#

##  Error: undefined property load intelephense 1014 en codeigniter

```
Ir a Archivos, Preferencias, Configuracion, buscar Intelephense y deshabilitar: diagnostics enabled = false
![image](https://github.com/Pheobhe/LorenaWiki/assets/88856308/4eb7424c-625e-45a6-a6a6-2048f08a6722)

```

## Install Php Mcrypt extension on Ubuntu 22.04

```
sudo apt update
sudo apt install gcc make autoconf libc-dev pkg-config libmcrypt-dev php-pear php-dev
pecl channel-update pecl.php.net
pecl update-channels
pecl install mcrypt
Agregar extension=mcrypt.so en php.ini : sudo nano /etc/php/8.1/cli/php.ini
        Save the file ctrl+X, type Y, and hit the Enter key.
```

## Error Message: Use of undefined constant status - assumed 'status' (this will throw an Error in a future version of PHP)
    Severity: Notice Message: Undefined variable: result .. etc
```
 Agregar comillas simples a las variables del modelo en el cual tira ese error
```
```
Sabersi mcrypt esta ejecutando: php --ri mcrypt
```
# Importante agregar carpeta sessions y agregarla a la ruta del config.php
```
*/
$config['sess_driver'] = 'files';
$config['sess_cookie_name'] = 'ci_session';
$config['sess_expiration'] = 7200;
$config['sess_save_path'] = "sessions";   ************************
$config['sess_match_ip'] = FALSE;
$config['sess_time_to_update'] = 300;
$config['sess_regenerate_destroy'] = FALSE;
/*
```