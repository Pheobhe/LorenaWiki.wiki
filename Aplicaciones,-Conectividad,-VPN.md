[Acceso a documentos para instalar VPN](https://archivos.dpt.gba.gob.ar/index.php/s/ZRsmo2mS43Rz96t)
> Password: RtGTwrqzGXdrrqz
> > correo mjus oficial con fecha 02/07/2021 = DPT, 11/08/2023 dpiycom
### Identidad: 

      1. General: 
	         Pasarela: 
                    vpn-148.gba.gob.ar

	         Autenticación:
                    1. Tipo: Certificado (TLS)
                    2. CA certificado: ca.crt 
                    3. Usuario certificado: cert.crt 
                    4. Usuario clave privada: key.key 
***
      2. Avanzado:
		General:
			Compresión de datos: [check] LZO adaptado (heredado)
			Establecer tipo de dispositivo virtual: [check] TUN y nombre: dev
		Seguridad:
			Cifrado: BF-CBC reemplazado por AES-256-CBC
			Autenticación HMAC: SHA-1

***


### VPN MJUS

>> Descargar la carpeta de mi correo oficial de mjus con fecha 14/11/22, descomprimirla y agregar una nueva conexión vpn desde "Importar 
>> desde archivo". Aunque aparezcan los datos cargados, recargar desde la misma ubicación los certificados, sino no funciona, agregar
>> usuario, y ambas pass.

***

***
### VPN MJUS NUEVA
```
 https://links.fortinet.com/forticlient/deb/vpnagent 

 https://drive.mjus.gba.gob.ar/index.php/s/SPEDQMsnwR6HqfK 

Contraseña: 3M8EwGMGZb
```
***



### Instalar Discord

```
Chequear el estado de discrod: https://discordstatus.com/

```
## https://www.followchain.org/sorry-you-have-been-blocked-discord/    para verificar los errores y como solucionarlos

```
 sudo apt update
```
```
 cd ~/Descargas
```
```
 wget -O discord.deb "https://discordapp.com/api/download?platform=linux&format=deb"
```
```
 sudo apt install ./discord.deb
```

***
### Instalar Docker
 
Link 
> https://docs.docker.com/engine/install/ubuntu/    
  x apt +   Instalar packages

Link post instalacion
> https://docs.docker.com/engine/install/linux-postinstall/

```
 sudo usermod -aG docker $USER
```

***

### Instalar Jest
 
Link 
> https://www.youtube.com/watch?v=VpYSV2D-9NM

> Tener instalado node.js
> en Terminal iniciar npm : npm init REVISAR 

***

### Instalar/Actualizar Google Chrome
 
Link 
> https://www.gruponw.com/noticias-de-colombia-y-el-mundo/nwarticle/157/3/instalar-actualizar-google-chrome-linux-ubuntu-14#:~:text=Despu%C3%A9s%20de%20a%C3%B1adir%20el%20repositorio,con%20la%20versi%C3%B3n%20estable%20reciente.

> wget -q -O - https://dl-ssl.google.com/linux/linux_signing_key.pub | sudo apt-key add -
> sudo sh -c 'echo "deb http://dl.google.com/linux/chrome/deb/ stable main" >> /etc/apt/sources.list.d/google.list'
> sudo apt-get
> sudo apt-get install google-chrome-stable
