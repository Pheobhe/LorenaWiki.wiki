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

https://docker.mjus.clubdevops.ar/