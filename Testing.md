**Para hacer testing tengo que tener en cuenta siempre que dependo del framework que voy a utilizar para desarrollar el proyecto**
 > Hay algunos que tienen su propia estructura y otros utilizan herramientas externas para testear
***
# Seminarios de Brian
* [Parte 1](https://www.youtube.com/watch?v=U9vjQa89Xjg)
* [Parte 2](https://www.youtube.com/watch?v=gEoMsQNSaDw)
* [Testing para Todos](https://www.youtube.com/watch?v=9b8zcDVWM9M)
***

# Tutos Testing
> > Documentacion para Testing en Symfony:
> > > https://symfony.com/doc/current/testing.html

> > Documentacion para Testing Otros:
> > > https://profile.es/blog/que-es-el-testing-de-software/

***
# Tuto QA (Quality Assurance/seguro de calidad)
https://profile.es/blog/qa-en-el-desarrollo-de-software/

***

# Testing Midudev

* https://www.youtube.com/watch?v=_DzBez4qMi0&t=3s
* https://www.youtube.com/watch?v=_xxVJdGNMrs
***
## Instalar Jest
>  
>  Antes que nada siempre cuando trabajo con jest, debo instalar las librerias:
>  npm init --y
>  En la terminal de vsc: "npm install jest --save-dev"  o lo que es igual "npm install jest -D" (-dev es de develop)
>  Se crea la carpeta __test__
>  Se crea un new file por cada __test__
>  Para poder usar modules, tipo import y export, hay que agregar:
> > Al archivo Package.json, se modifica en linea 8:
> >
> > > REEMPLAZAR: "test": "echo \"Error: no test specified\" && exit 1" POR
> > > node --experimental-vm-modules node_modules/jest/bin/jest.js
>
> EN JS ES CON REQUIRE
> > Se agrega debajo esta linea :
> >
> > >"test:watch": "npm run test -- --watchAll" que es para correr en la terminal los test cada vez que hago un cambio y lo guardo

> >  "jest":{
> >  "testEnvironment" : "node"}
> > 
> >  "env":{
> >  "jest" : "true"}
> >  "test":"jest --verbose" en scripts utilizando el flags verbose

***

***
## Instalar RunJS
>  sudo snap install runjs --edge
> >  Desde terminal en VSC: "node tests/suma_test.js" (con el nombre del test pruebo el error)
> >  Usando Console.assert()
***

**Ejemplo sencillo**

> >    const suma = (a,b) =>{
> >    return a + b
> >    }
  
> >    if (suma(0, 0) !== 0){
> >       new Error(`Se espera que la suma de 0 y 0 sea 0`);
> >     }
> >  
> >     if (suma(1, 3) !== 4){
> >       new Error(`Se espera que la suma de 1 y 3 sea 4`);
> >     }
> >
> >    console.assert(
> >       suma(0, 0) === 0,
> >      `Se espera que la suma de 0 y 0 sea 0`
> >    )

***

**Ejemplo mas ordenado**

> >   const checks = [
> >     { a: 0, b: 0, result: 0 },
> >     { a: 1, b: 3, result: 4 },
> >     { a: -3, b: 3, result: 0 }
> >   ]
> >
> >   checks.forEach(check =>{
> >       const {a ,b, result} = check
> >     
> >     console.assert(
> >      suma(a,b) === result,
> >      `Se espera que la suma de ${a} mas ${b} sea igual a ${result}`
> >     )
> >   });

> > > >  console.log (`${checks.length} checks performed...`)        //para saber el numero de test que pasaron

***