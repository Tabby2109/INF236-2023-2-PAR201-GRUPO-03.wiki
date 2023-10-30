Evidencia que se instalo correctamente el Framework sin problemas:

https://youtu.be/2EnDQnZCSYA

**Como instalar el código de levantamiento (Framework Stack Mern):**

1. Primero se debe descargar e instalar Node.js

2. Posteriormente se debe colocar lo siguiente por consola:

* npm init react-app client

Es importante para el uso futuro de la página tener una base de datos en Atlas MongoDB.

3. Luego, se debe ir a la carpeta client generada con:

* cd .\client\

4. Luego colocar npm start para inicializar la aplicacion

   Despues se puede pulsar la combinacion de teclas ctrl + c para cerrar la app.

5. Posteriormente se debe ir a la carpeta de server generada, para ello se debe colocar en consola:

* cd ..

* mkdir server

* cd .\server\

* npm init -y

* npm install express cors mongoose morgan

Y el framework ya estaria listo para ver y modificar.

Se realizo tambien una carpeta Database dentro de la carpeta server que contiene el archivo **index.js**

![image3](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-03/assets/141451926/a2aeb7a0-231d-4c02-854a-2fcce30d44f3)

Luego dentro de la carpeta server, tambien se realizo un archivo llamado **App.js**, la que levantará el servidor

![image2](https://github.com/Tabby2109/INF236-2023-2-PAR201-GRUPO-03/assets/141451926/862b6ab8-0902-4c20-a861-d6b88a756064)

Tener en cuenta que en **const MONGO_URL = "..." ** debe ir el enlace asociado a la base de datos MongoDB  

Las imágenes contiene el código de los archivos de extensión .js nombrados anteriormente.

[Página de inicio](Home)