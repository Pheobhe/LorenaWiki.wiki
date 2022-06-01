[Link Instalacion en Ubuntu](https://muylinux.xyz/como-instalar-mysql-workbench-en-ubuntu-20-04/)
> 1. Recordar copiar la versión del paquete descargado
> 2. Recordar verificar la versión del SO

### Permisos cuando quiero acceder local
> Para mi usuario root@localhost mysql durante la instalación, se le asignó un complemento llamado auth_socket, que permite que el usuario 
> "root" de Unix inicie sesión como un usuario "root" de mysql sin contraseña, pero no permite iniciar sesión como otro usuario de Unix.  
> Entonces, para solucionarlo, debe desactivar este complemento y configurar la autenticación habitual:
> > > open Linux terminal
> > > enter "sudo mysql"
> > > Verá "mysql >", lo que significa que se ha conectado a mysql como usuario 'raíz' de Unix y puede escribir consultas SQL.
> > > ingrese la consulta SQL para cambiar la forma en que iniciará sesión:
> > > ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'your_new_password';

