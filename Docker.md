# 1. Si un contenedor corre en un puerto, no puedo correr otro contenedor en el mismo
# ERRORES:

access denied for user 'root'@'localhost' (using password no) 
Solucion: bajar los contenedores y levantarlos

> docker-compose down -v

> docker-compose up