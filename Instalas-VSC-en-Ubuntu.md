La forma más sencilla de instalar Visual Studio Code para distribuciones basadas en Debian/Ubuntu es descargar e instalar el 
```
sudo apt install ./<file>.deb
```
sudo apt-get install wget gpg
```
```
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > packages.microsoft.gpg
```
```
sudo install -D -o root -g root -m 644 packages.microsoft.gpg /etc/apt/keyrings/packages.microsoft.gpg
```
```
echo "deb [arch=amd64,arm64,armhf signed-by=/etc/apt/keyrings/packages.microsoft.gpg] https://packages.microsoft.com/repos/code stable main" |sudo tee /etc/apt/sources.list.d/vscode.list > /dev/null
```
```
rm -f packages.microsoft.gpg
```
Luego actualice el caché del paquete e instale el paquete usando:

```
sudo apt install apt-transport-https
```
```
sudo apt update
```
```
sudo apt install code # or code-insiders
```

[Pagin VSC](https://code-visualstudio-com.translate.goog/docs/setup/linux?_x_tr_sl=en&_x_tr_tl=es&_x_tr_hl=es&_x_tr_pto=sc)