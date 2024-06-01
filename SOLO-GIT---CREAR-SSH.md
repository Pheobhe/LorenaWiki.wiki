 
#Curso Git Valen
```
https://git.mjus.clubdevops.ar/

```
# Crear clave global en git by Pollo
```
https://wiki.mjus.gba.gob.ar/es/home/instructivos/gitlab-acces-token
```

***

> > IMPORTANTE: Cuando vuelvo a fabrica el celu tengo que entrar a gitlab, edit profile, account saco el factor y lo vuelvo a generar, me tira un QR, y lo uso para ambos SO.

## GITBASH como Administrador
> >  git config --global user.name 'Lorena Defalco'
> >  git config --global user.email 'ledefa.mjus@gmail.com'
> >  git config --global user.email 'l.defalco@mjus.gba.gob.ar'

> > > Lorena Defalco@DESKTOP-2QCN4F7 MINGW64 ~ (master)
> > > $ ssh-keygen -t rsa -b 4096 -C 'ledefa.mjus@gmail.com'
> >  o
> > > 

> > > Generating public/private rsa key pair.
> > > Enter file in which to save the key (/c/Users/Lorena Defalco/.ssh/id_rsa):
> > > Created directory '/c/Users/Lorena Defalco/.ssh'.
> > > Enter passphrase (empty for no passphrase):
> > > Enter same passphrase again:
> > > Your identification has been saved in /c/Users/Lorena Defalco/.ssh/id_rsa
> > > Your public key has been saved in /c/Users/Lorena Defalco/.ssh/id_rsa.pub
> > > The key fingerprint is:
> > > SHA256:qcsDORvxAbwmDaKSmwg5yGsdl8wbCyhSWyQgB2ik3Fw l_e_defalco@yahoo.com.ar
> > > The key's randomart image is:
> > > +---[RSA 4096]----+
> > > |*+oo.E           |
> > > |*o=.=            |
> > > |**.Boo.          |
> > > |@ooo=*.  .       |
> > > |*+oo+++.S        |
> > > |+o .=o..         |
> > > |.    =.          |
> > > |    ....         |
> > > |      o.         |
> > > +----[SHA256]-----+

## Hacer todo el proceso y ejecuto:
> > > > cat ~/.ssh/id_rsa.pub  esta clave la copio en gitlab preferencias clave ssh, que es lo mismo que copiarla desde el archivo/carpeta

##  git clone con ruta ssh 
> se copia a dire del proyecto en git lab y se usa el comando en gita bash con la carpeta del repositorio vacia
> con comando ls probamos y aparece el directorio
> una vez hecho, ejecuto GBash desde la carpeta del proyecto
> y el comando git status para ver los archivos que copie pero que aun no guardo

1. git init
2. git clone con ssh
3. git status
4. git add . o nombre
5. git commit -m "aca pongo el cambio que quiero hacer"
6. git push -u origin master (para subir)
7. git pull (para bajar al repo)
8. git log --oneline (historial de commit)
9. git log --oneline --graph
10. git log --oneline --graph --decorate --all
11. git reset --hard HEAD~3 (para volver a modificaciones anteriores)

## GITBASH como Acces Token para Push

1. git init --initial-branch=main
2. git remote add origin git@gitlab.com:min-jus-gba-informatica-global/min-jus-gba-informatica/salud-penitenciaria/unificado.git
3. git add .
4. git commit -m "Initial commit"
5. git push -u origin main

>  user: consola
>  pass: glpat-iGt6vnGsKWZuusydcCyU
