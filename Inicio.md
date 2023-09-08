Lorena Wiki DPIyCMJYDDHH
# **DPSP**
### **Farmacia**
```
dig farmacia-qa.mjus.gba.gob.ar +short
```
```
En importación a local eliminar  del archivo farmacia.routines :

 "/*!50013 DEFINER=salud@172.16.1.215 SQL SECURITY DEFINER */"
```
```
Configurar Config.php y Database.php como local
```
```
user admin: [admin@admin.gob.ar](mailto:admin@admin.gob.ar) pass: DPSP-%BG756
```

## Una vez realizada la importación agregar la function a la bd:

```
## p1 en bd:
```
```
SET GLOBAL sql_mode=(SELECT REPLACE(@@sql_mode,'ONLY_FULL_GROUP_BY',''));

CREATE DEFINER=`root`@`localhost` FUNCTION `p1`() RETURNS int(11)
    NO SQL
    DETERMINISTIC
return @p1
```


> Base de Datos: exportar del servidor
> > Producción en SPB: Export to Dump Proyect Folder (en importación a local eliminar "/*!50013 DEFINER=`salud`@`172.16.1.215` SQL SECURITY DEFINER */" del archivo 
> > farmacia.routines
> > Configurar Config.php y Database.php
> Aplicación:Bajarla desde producción


```
### Consultas para ubicar la diferencias de stock:
```
Filtro el medicamento desde farmacia central, en Consulta, General, por articulo,
Exporto a xls y controlo cada lote, inventario, vencimiento y tamaño.
Luego ejecuto las consultas en la bd para verificar los datos.
```
### Ingresos:
```
SELECT * FROM farmacia.ingreso_medicamento  where id_medicamento = 668 and tamano = 10 and lote = 'LIC129 (R)';
```
```
SELECT * FROM farmacia.ingresox_medicamento where id_medicamento = 668 and tamano = 10 and lote = 'LIC129 (R)';
```
```
SELECT * FROM farmacia.devolucion_medicamento where id_medicamento = 668 and tamano = 10 and lote = 'LIC129 (R)';
```

### Egresos:

```
SELECT * FROM farmacia.egreso_medicamento where id_medicamento = 668 and tamano = 10 and lote = 'LIC129 (R)';
```
```
SELECT * FROM farmacia.egreso_temp where id_medicamento = 668 and tamano = 10 and lote = 'LIC129 (R)';
```
```
SELECT * FROM farmacia.egresox_medicamento where id_medicamento = 668 and tamano = 15 and lote = 'LIC132 (R)';

```
### **HC**

> Base de Datos: exportar del servidor
> > Producción en SPB: Export to Dump Proyect Folder (en importación a local eliminar " /*!50013 DEFINER=`salud`@`172.16.1.215` SQL SECURITY DEFINER */ " del archivo 
> > historiaclinica.routines
> > Configurar Config.php y Database.php
> Aplicación:Bajarla desde producción


***

***

# **DPIyCMJYDH**


***
### **Clonar proyectos de Gitlab desde windows**
> Instalar GitBash para windows
> Sublime.text
> Generar clave SSH en cada Pc que utilizo gitlab


***

### **GIT**

> **Git pull con errores de rama en local:**
> > Cuando quiero hacer un Pull, y en el repo local tengo para hacer push, NUNCA USAR UPSTREAM
> > Con git reset --hard HEAD~3 ( hace un reset desde las ultimas 3 modificaciones,esto si tengo actualizado el repo remoto).

> **Git branch:** con git branch -d "nombre-rama" (elimino la rama local) "remotes/origin/nombre-rama" (elimino remoto)

> **Buenas prácticas para escribir commits en Git:**

> 1.Usa el verbo imperativo (Add, Change, Fix, Remove, …)
> >Aunque el mensaje puede sonar un poco borde, el verbo presente es una forma de expresar la acción que se realiza en el commit. Por 
> > ejemplo, Add significa que se añade un nuevo archivo, Change significa que se modifica un archivo existente y Fix significa que se arregla un bug.

> **Lo mejor es que el mensaje del commit complete esta frase:**  “Si aplico este commit, entonces este commit…”
> > * …add a new search feature (…añadir una nueva función de búsqueda)
> > * …fix a problem with the topbar (…solucionar un problema con la barra superior)
> > * …change the default system color(…cambiar el color del sistema predeterminado)
> > * …remove a random notification (…eliminar una notificación aleatoria)

> 2. Usa como máximo 50 carácteres para tu mensaje de commit 

> 3. Añade todo el contexto que sea necesario en el cuerpo del mensaje de commit

> >  A veces necesitas proveer de más contexto a tu commit. Para ello, en lugar de saturar el sumario del commit, añade información que sea 
> >  necesaria en el cuerpo del mensaje.
> >  Puedes lograrlo usando **git commit -m "Add summary of commit" -m "This is a message to add more context."** pero en estos casos lo 
> >  mejor es que uses directamente git commit de esta forma:  **git commit**

> 4. Usa un prefijo para tus commits para hacerlos más semánticos
> > Cuando un proyecto crece, es necesario que existan ciertas reglas para que el historial sea legible. Para ello, puedes añadir un prefijo > > para darle más significado a los commits que realizas. A esto se le llama commits semánticos y se haría de la siguiente manera:
> > > (tipo-de-commit) (scope): (descripcion)

> > > Estos serían los prefijos:
> > > > * feat: Una nueva característica para el usuario.
> > > > * fix: Arregla un bug que afecta al usuario.
> > > > * perf: Cambios que mejoran el rendimiento del sitio.
> > > > * build: Cambios en el sistema de build, tareas de despliegue o instalación.
> > > > * ci: Cambios en la integración continua.
> > > > * docs: Cambios en la documentación.
> > > > * refactor: Refactorización del código como cambios de nombre de variables o funciones.
> > > > * style: Cambios de formato, tabulaciones, espacios o puntos y coma, etc; no afectan al usuario.
> > > > * test: Añade tests o refactoriza uno existente.

> > Comandos git [Comandos Git Basicos](https://www.freecodecamp.org/espanol/news/10-comandos-de-git-que-todo-desarrollador-deberia-saber/)

***

* * ### **REACT**
> > * Redux: instalar en vsc --rfc+intro
> > * {useState}
> > * Fragment

*** 

### **VSCODE y MARKDOWN**
> > * Preview: ctrl + shift + V
> > > * Cuando no funciona VSC con Code . 
> > > > *  sudo apparmor_parser -r /etc/apparmor.d/* snap-confine * 
> > > > *  sudo apparmor_parser -r /var/lib/snapd/apparmor/profiles/snap-confine*





