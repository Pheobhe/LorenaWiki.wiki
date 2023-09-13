##  Error: undefined property load intelephense 1014 en codeigniter

```
Solucion: deshabilitar diagnostico en composer.json:  
	"suggest": {
		
		"intelephense.diagnostics.undefinedProperties": "false"
	},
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
# Importante agregar carpeta sessions