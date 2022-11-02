> # Cuando me pide Sudo para guardar una Entidad
> un Controlador etc (pasa cuando lo genero desde consol symfony y lo guarda con otro user
> desde Consola en la carpeta del proyecto:
> ls -la muestra los usuarios y los permisos
> cd src/
> ls -la
> cd Entity/  (x ej)
> ls -la
> cd ..
> sudo chown lorena:lorena -R *
> cd Entity
> ls -la