# [Documentacion](https://laravel.com/docs/10.x)

# Crear y correr

```
Crear proyecto: composer create-project laravel/laravel "nombre del proyecto"
```

```
Correr proyecto: cd "nombre del proyecto"  +   php artisan serve
```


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

# Crear Modelo
```
docker compose exec app bash
```
```
php artisan make:model ValorConsolidado
```

# Crear Model, Factory y Controller

```
php artisan make:model ValorConsolidado -mfc
```
[Crear -mfc separados o completos](https://codeanddeploy-com.translate.goog/blog/laravel/how-to-create-model-in-laravel-8?_x_tr_sl=en&_x_tr_tl=es&_x_tr_hl=es&_x_tr_pto=sc)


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


# Test

[Tuto test en laravel](https://youtube.com/playlist?list=PLDYiB4l8VPZa-2tNcgPZYpPuHo-zZBxHY)

```
Crear tess: php artisan make:test CommentTest
```
```
Correr test : php artisan test
```

```
Correr un solo test: php artisan test --filter +nombredeltest
```

```
## Super es la prueba para laravel
```

