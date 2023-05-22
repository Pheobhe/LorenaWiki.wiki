# Proyecto Alcaidias Penitenciarias:

```
 Clonar desde gitLab el proyecto a local por https
```
### Ver versión de Laravel

```
php artisan --version 
```

```
 Instalar composer y npm 
```

```
 composer install
 composer update
 composer dump-autoload
```

```
 npm install
```

```
 npm update
```

* Instalar

```
sudo apt-get install php-xml
```

```
sudo apt-get install php-bcmath
```
```
composer require laravel/framework
```

* Correr

``` 
sudo php artisan migrate 
```

```
sudo php artisan migrate:fresh --seed
```

* Para correr la aplicacion:

```
php artisan serve
```

```
npm run dev
```

```
localhost:8000/destinos
```

```
Conexiones Mysql:
DB_CONNECTION=sqlite 
DB_CONNECTION=mysql 
DB_HOST=127.0.0.1 
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=root /userAlc
DB_PASSWORD=root /123456
touch database/database.sqlite
```
*  Me tiro error de usuario con mysql: 


ver en apartado :[Mysql](https://github.com/Pheobhe/LorenaWiki/wiki/MySql-Workbench)

```
Ademas habilitar permisos de escritura con : sudo chmod -R 777 storage/  
```

# Migraciones (Para Cargar la bd)
> Desde consola de la app: 

*  Una vez levantada la app, correr ambos para levantar la bd:
```
docker compose exec app bash
```
```
php artisan migrate:fresh  (borra todos los datos ficticios)
```
```
php artisan db:seed  (agrega todos los datos ficticios)
```

```
  php artisan db:seed
```

# Crear Modelo
```
docker compose exec app bash:
```
```
php artisan make:model ValorConsolidado
```

# Crear Model, Factory y Controller

```
php artisan make:model ValorConsolidado -mfc
```

## Crear Migraciones

```
php artisan make:migration 
Nombre? = create_el_nombre (por convención)
```
## Crear Factory
```
php artisan make:factory 
Nombre? = NombreFactory (por convención)
```
# Archivo .env:
```
 cp env.example --no -cache
```
# Miro: https://miro.com/app/board/uXjVP1rzBak=/