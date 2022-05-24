# Requerimientos
- [Node.js](https://nodejs.org/en/download/)
- [PHP8](https://www.php.net/downloads.php)
- [Composer](https://getcomposer.org/download/)
- Docker (opcional)
- [MySQL(si no usas Docker)](https://www.mysql.com/downloads/)

# Preparar entorno
Descarga el proyecto:
```bash
git clone https://github.com/davidcanogallardo/snap-robot
```

**Navega ``./backend`` y ejecuta:**
```bash
composer install
composer update 
```

```bash
cp .env.example .env
```
<br>   

**Pasos si usas docker:**  

Reemplaza los valores de las siguientes variables de entorno en ``.env``:
```bash
DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=snapRobot
DB_USERNAME=sail
DB_PASSWORD=password
FORWARD_DB_PORT=3308
```

Ejecuta los siguientes comandos:

```bash
sudo ./vendor/bin/sail artisan storage:link
sudo ./vendor/bin/sail artisan key:generate
sudo ./vendor/bin/sail artisan migrate
```
<br>

**Pasos si no usas docker:**  
En ``.env`` pon el usuario y contraseña de tu usuario de MySQL
```bash
DB_DATABASE=snapRobot
DB_USERNAME=root
DB_PASSWORD=
```

Y crea una base de datos llamada "snapRobot"


Finalmente ejecuta los siguientes comandos:
```bash
php artisan storage:link
php artisan key:generate
php artisan migrate
```

**Navega ``./frontend`` y ejecuta:**
```bash
npm i
```

```bash
cp ./src/axios_import_example.js ./src/axios_import.js
cp ./public/env-example.js ./public/env.js
```

**Navega ``./server`` y ejecuta:**
```bash
npm i
```



# Dev
## Levantar backend:
**Navega ``./backend`` y ejecuta:**
```bash
sudo ./vendor/bin/sail up -d
```

## Levantar node:
**Navega ``./server`` y crear este dockerfile:**
```bash
node server.js
```



## Levantar frontend:
**Navega ``./frontend`` y ejecuta:**
Antes de levantar el frontend tienes que poner URL del backend en ``./frontend/src/axios_import.js``:
```jsx
import axios from "axios";
axios.defaults.withCredentials = true;
axios.defaults.baseURL = "<url del backend>/api/";
export default axios;
```

<details>
<summary>Ejemplo</summary>
El backend usa el puerto 1111: 

```jsx
import axios from "axios";
axios.defaults.withCredentials = true;
axios.defaults.baseURL = "http://localhost:1111/api/";
export default axios;
```
</details>
<br>

Y luego poner la URL del node en ``./frontend/public/env.js``:
```jsx
window.socketUrl = "<url node>"
window.apiUrl = "<url del backend>/api/"
window.snapUrl = "./snap.html"
window.armUrl = "./arm.html"
```

<details>
<summary>Ejemplo</summary>
El node usa el puerto 3333: 

```jsx
window.socketUrl = "ws://localhost:3333"
window.apiUrl = "http://127.0.0.1:1111/api/"
window.snapUrl = "./snap.html"
window.armUrl = "./arm.html"
```
</details>

Finalmente levanta el frontend con: 
```bash
npm run serve
```
| Ejecútalo dentro de la carpeta de ``frontned``

Ahora pon la URL que devuelve el comando anterior y ponla en el navegador.

# Prod
## Levantar backend:
**Navega ``./backend`` y ejecuta:**
```bash
sudo ./vendor/bin/sail up -d
```

## Levantar node:
**Navega ``./server`` y ejecuta:**

```docker
FROM node:16
WORKDIR /usr/src/app

# Install app dependencies
# A wildcard is used to ensure both package.json AND package-lock.json are copied
# where available (npm@5+)
COPY package*.json ./

RUN npm install
# If you are building your code for production
# RUN npm ci --only=production

# Bundle app source
COPY . .

EXPOSE 3000
CMD [ "node", "server.js" ]
```

Y ejecuta:
```bash
sudo docker build . -t noderobot2:noderobot2
sudo docker run --name noderobot2 -p 3333:3000 -d noderobot2:noderobot2
```





## Levantar frontend:
**Navega ``./frontend`` y ejecuta:**
Antes de levantar el frontend tienes que poner URL del backend en ``./frontend/src/axios_import.js``:
```jsx
import axios from "axios";
axios.defaults.withCredentials = true;
axios.defaults.baseURL = `https://api.snap-robot.es/api/`;
export default axios;
```

Y luego poner la URL del node en ``./frontend/public/env.js``:
```jsx
window.socketUrl = "wss://node.snap-robot.es"
window.apiUrl = "https://api.snap-robot.es/api/"
window.snapUrl = "https://arm.snap-robot.es/snap.html"
window.armUrl = "https://arm.snap-robot.es/arm.html"
```

Ejecuta este comando para crear el bundle de producción de la web: 
```bash
npm run build
```
| :warning: Ejecuta esto cada vez que haya cambios en el frontend

Y luego ejecuta:
```bash
serve -s dist -l 4444
```