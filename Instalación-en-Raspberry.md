Pasos para la instalación en la Raspberry.

He decidido instalar el servidor en un contenedor docker, de esta forma puedo separarlo de los diferentes servicios que tengo instalado y en un futuro poder trasladar esta configuración a otro servidor de mayor potencia. 

1. Instalación Base de datos

La base de datos que está usando el docker-compose del [nginxproxymanager.com](http://nginxproxymanager.com/), no es compatible con la arquitectrua ARM, por lo que se debe instalar previamente una BBDD compatible.

Crear carpeta del servidor:

`mkdir nginx

cd nginx

nano config.json`

Configuración config.json:

`{
  "database": {
    "engine": "mysql",
    "host": "db",
    "name": "NombreBD",
    "user": "UsuarioBD",
    "password": "ContraseñaBD",
    "port": 3306
  }
}`

2. Crear docker-compose.yml

`nano docker-compose.yml`

`---
version: "3"
services:
  app:
    image: jc21/nginx-proxy-manager:latest
    container_name: nginx-proxy-manager
    volumes:
      - ./config.json:/app/config/production.json
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt
    depends_on:
      - db
    ports:
      - 80:80
      - 443:440
      - 82:81
    restart: unless-stopped
  db:
    image: yobasystems/alpine-mariadb:latest
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ROOTPASSWORD
      MYSQL_DATABASE: NombreBD
      MYSQL_USER: UsuarioBD
      MYSQL_PASSWORD: ContraseñaBD
    volumes:    
      - /srv/dev-disk-by-label-Files/Config/NGINXDB:/var/lib/mysql
    expose:
      - "3306"`

(Ajustar parámetros a lo deseado, user,pass,volumen...)
