```
En farmaciaQa en local: la bd en workbench: usa db pass y db name del environment de docker-compose.yml
```

**PARA ACCEDER A LA DB DESDE CONSOLA:**
> > docker-compose exec mysql bash

**PARA OPTIMIZAR LA DB USAR EL SIG COMANDO EN EL CONTENEDOR DE MARIADB**
> > mysqlcheck -uroot -proot --all-databases --optimize --skip-write-binlog

