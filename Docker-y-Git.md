# cuando no funciona luego de formatear la note docker compose build uso: 

```
sudo chmod 666 /var/run/docker.sock
```
# Si tengo problemas con el contenedor local,  no me permite hacer un pull, en terminal de vsc:
```

```
ls -a
```
```
cd..
```
```
ls
```
```
mkdir auxiliar (ejemplo)"y el nombre del directorio donde voy a generar una copia"
``````

```
mv farmacia/ auxiliar/
```
```
ls nuevamente para listar
```
```
git clone https://gitlab.mjus.gba.gob.ar/dpsp-salud-penitenciaria/farmacia.git
```
```
cd farmacia/ vuelvo a la ruta del proyecto
```
```
git pull
```


# 1. Si un contenedor corre en un puerto, no puedo correr otro contenedor en el mismo
# ERRORES:

```
access denied for user 'root'@'localhost' (using password no) 
Solucion: bajar los contenedores y levantarlos
```

```
 docker-compose build  o  docker-compose build --no-cache (es cuando tira algún error en la construccion)
```

```
 docker-compose down -v
```
```
 docker-compose up
```


# Archivo .env:
* cp env.example --no -cache

## Curso Git devops:

https://docker.mjus.clubdevops.ar/


## Normalizacion de Repositorios:

Si necesito:

```
Eliminar una rama local: git branch -d "nombre-rama"
```
```
Eliminar una rama remota: git push origin -d "nombre-rama"

```
```
Hacer un rebase: git rebase "nombre de la rama"  
```
```
* El rebase solo la haces desde la rama nueva que hiciste para hacer ponerle un issue y lo haces contra develop
* ponele tenes que sacar x item de inventario, como issue. Creas esa rama 319-task/sacater-x-inventario
```
```
* Laburas, commiteas, y despues antes de pushear al remoto, salis a la rama develop, git pull para traer lo último, volves a tu rama del * * * issue, haces git rebase develop, y despues un push o un push --force de ser necesario
* Todo el resto, de develop a qa, y qa a main, va solo por merge request desde gitlab, sin ningun tipo de rebase
````

https://wiki.mjus.gba.gob.ar/es/home/Desarrollo/devops/normalizacion-repo