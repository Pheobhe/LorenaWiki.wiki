# Informacion y todo lo referente al framework CLI

[Pagina Symfony](https://symfony.com/doc/7.4/setup.html)

Es importante el orden de instalación: 

1. php  y mysql     [php&mysql](https://www.digitalocean.com/community/tutorials/how-to-install-lamp-stack-on-ubuntu)

2. composer  [Composer](https://getcomposer.org/download/)

>> Requerimientos:

```
symfony check:requirements
```
>>(php8.3 por que es la versión que tengo)

```
sudo apt-get install php8.3-mysql
```
```
sudo apt-get install php8.3-mbstring
```
```
sudo apt-get install php8.3-intl
```

3. symfony   https://symfony.com/doc/current/setup.html 

> > Insall Symfony CLI para Linux-Debian/Ubuntu



 En caso de error cuando quiero crear un proyecto nuevo, mirar si están instaladas las dependencias:

1. Ejecutar : symfony check:requirements

> > En mi caso me faltaban; php8.1 xml, dom, y pdo

2. Así que los instale de esta manera

> > sudo apt install php8.1-xml php8.1-dom php8.1-pdo 

3. Verifico la versión con: 
```
 composer -v
```
4. Ayuda 
```
 composer -h  

```
***
# Documentacion para Testing

> > https://symfony.com/doc/current/testing.html

***
# Para correr los test instalar

> > > composer require --dev symfony/test-pack

> > > composer require --dev phpunit/phpunit

***
# Documentacion para Database

> > https://symfony.com/doc/current/doctrine.html
***
> Desinstalar/eliminar el paquete php-symfony-console:

```
 sudo apt remove php-symfony-console
```
```
 sudo apt autoclean && sudo apt autoremove
```
***
## Crear un nuevo Proyecto nuevo:

> > Primer comando, lo ejecuto en la carpeta donde quiero que se descargue :
  
> > > Para crear app web, descarga dependencias y librerías necesarias
``` 
 symfony new --webapp my_proyect 
```
> > Si necesitamos un proyecto con menos librerías y menos dependencias ejecutamos el siguiente comando:

  > > > (apl. consolas o microservicios)
```
 symfony new my_proyect 
```
   ## Correr la app creada:

> > Desde la terminal en la carpeta ejecuto:

> > > *symfony server:start* 

> > > http://127.0.0.1:######

#Errores:
> > con php my admin: con docker ps veo los contenedores, copio el numero de cada uno y los bajo con docker stop

> > luego hago un docker-compose down -v

> > docker-compose build

> > docker-compose up

> > y ya en otra terminal:

> > > docker-compose exec php ash

> > > php bin/console d:f:l y YES y purga la base de datos

> > > > Con php bin/console (Help)

> > > >  Con php bin/concsole make (los help)

> > > > php bin/console make:entity



> > Hago la clase, le asigno los campos y los tipos de datos

> > Genero la tabla, y los controladores

       * Hago la clase

       * me pregunta por el controlador

       * Te pregunta los test

       * symfony server:start (lo corro)
> Errores en local en caso que haga un clone nuevamnerte de la aplicacion.

![image](https://user-images.githubusercontent.com/88856308/178017533-1acb8761-a677-423b-bad8-90f084e17180.png)

> > sudo apt install php8.1-gd (donde coloco la version del phpx.x-el archivo que muestra la ext.
> > y vuelvo a correr composer install

***

> server php localhost:8080

***


>  php bin/console make:crud 

> >  Genero un abm proporcionando el nombre de la clase


> Con php bin/console doctrine:database:create

> > > Recordar modificar el archivo .env para la conexión a la bd

> > creo la base de datos

> Con php bin/console doctrine:schema:update --force

> > modifico la bd creada, el update funciona con *--force*

>  php bin/console doctrine:schema:drop    
                   
>  php bin/console doctrine:schema:update --force    

> > > php bin/console make:controller ProductController

> > > > composer require --dev phpunit/phpunit

***
# Recursos formativos gratuitos:

# https://www.youtube.com/watch?v=tBky2V2NEzc   es ultimo y completo


## https://refactoring.guru/refactoring/smells
## Symfony: dfbastidas:

[Lista Bastidas Symfony](https://www.youtube.com/playlist?list=PLDbrnXa6SAzU83fjbPnZ0mkxaklPSEZip)


## Symfony: Latte And Code:

https://www.youtube.com/watch?v=AUmpOVXFmOw&list=PLC8ntN5__iMJGuQHtRaswkAPkMYdtO7me
[Lista Symfoni Latte And Code](https://www.youtube.com/watch?v=cYCCCgrFSi4&list=PLC8ntN5__iMIAy9V6XO37Dx_bQ5V7zc-h)

## Otros:

* [English for Developers: 15 recursos para aprender por tu cuenta](https://www.dataart.com.ar/news/english-for-developers-15-recursos-para-aprender-por-tu-cuenta/).

* Dentro de la plataforma [codigofacilito.com](https://codigofacilito.com/):
* PHP y PHP OOP: [Curso de PHP 7 Básico Gratis (6 horas aprox. en Español)](https://codigofacilito.com/cursos/php7)
* Dentro de la plataforma [freecodecamp.org/learn](https://www.freecodecamp.org/learn) tenéis el currículum formativo de:
* HTML/CSS: [Responsive Web Design Certification (300 horas en Inglés)](https://www.freecodecamp.org/learn/#responsive-web-design)
* Dentro de la plataforma [symfonycasts.com](https://symfonycasts.com/)
* Composer: [Wonderful World of Composer (15 minutos aprox. en Inglés)](https://symfonycasts.com/screencast/composer)

***
### Crear un nuevo proyecto
 https://www.youtube.com/watch?v=9OUvACXdxFs

 symfony new proyecto-prueba --version="6.0.*" --webapp
 symfony new MyApp --webapp

***
# Correr los testeos del Proyecto

> docker-compose exec php ash (con docker-compose up antes : BESTIA)

> php bin/phpunit tests/"la carpeta del test"/"nombre del test.php"
***


symfony/orm-pack → instala todo lo necesario para trabajar con Doctrine ORM.
doctrine/doctrine-bundle → el bundle que Symfony necesita.
doctrine/doctrine-migrations-bundle → para manejar migraciones fácilmente.


composer require symfony/orm-pack
composer require doctrine/doctrine-bundle
composer require doctrine/doctrine-migrations-bundle