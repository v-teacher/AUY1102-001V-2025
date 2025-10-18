
**Actualizar Node.js con NVM**
La mejor y más fácil manera de actualizar Node.js es con nvm, una herramienta práctica para gestionar múltiples versiones de Node.js. Sigue estos pasos:

1. Comienza actualizando el repositorio de paquetes del sistema:

```bash
sudo apt update
```

2. Instala nvm usando el comando curl:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.0/install.sh | bash
```

**Nota:** Si no tienes curl, instálalo ejecutando el comando:

```bash
sudo apt install curl
```

Alternativamente, usa wget y ejecuta el comando:

```bash
wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.0/install.sh | bash
```

Ejecutar cualquiera de los comandos anteriores descarga un script que instala o actualiza nvm en tu máquina.

3. Cierra y vuelve a abrir la terminal para que el sistema reconozca los cambios, o ejecuta el siguiente comando:

```bash
source ~/.bashrc
```

4. Verifica que nvm se haya instalado correctamente:

```bash
nvm --version
```

5. Antes de actualizar Node.js, revisa qué versión tienes en el sistema:

```bash
nvm ls
```

6. Ahora puedes verificar las versiones disponibles ejecutando:

```bash
nvm ls-remote
```

La salida es una lista de todas las versiones disponibles. Desplázate hasta el final para encontrar la última versión.

7. Para instalar la versión más reciente, usa el comando nvm con el número específico de versión de Node.js:

```bash
nvm install [número_de_versión]
```

Por ejemplo:

```bash
nvm install v20.19.5
```

8. Si tienes varias versiones de Node.js instaladas, usa el siguiente comando para listar las versiones instaladas:

```bash
nvm ls
```

Luego, cambia a una versión específica con:

```bash
nvm use [número_de_versión]
```
Fuente: https://phoenixnap.com/kb/update-node-js-version



