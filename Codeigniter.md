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