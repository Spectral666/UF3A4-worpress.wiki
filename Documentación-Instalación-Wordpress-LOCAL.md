# Documentación Instalación Wordpress LOCAL 5.6 - Windows (2020-2021)
En esta wiki de github se le explicará como instalar nuestro Wordpress Local, el primer paso de todo será instalar nuestro servidor local:

![](https://upload.wikimedia.org/wikipedia/commons/thumb/9/98/WordPress_blue_logo.svg/380px-WordPress_blue_logo.svg.png)

***

## Instalación de nuestro servidor local (XAMPP - 3.2.4)
Xampp es el programa que nos recomienda Worpress local ya que cumple con  todos los requisitos y servicios que necesitamos.
Para descargar Xampp deberemos de dirigirnos a la siguiente página donde descargaremos la versión que nosotros queramos y corresponda a nuestro equipo https://www.apachefriends.org/download.html.
Xampp nos instalará MySQL 7.4.3, Apache 2.4.41, PHP y 7.4.3.

![](https://upload.wikimedia.org/wikipedia/en/thumb/7/78/XAMPP_logo.svg/200px-XAMPP_logo.svg.png)

### Requisitos que necesita Wordpress Local:
* Versión 7.4 o superior de PHP.
* Versión 5.6 o superior de MySQL.
* En caso de no tener MySQL tener MariaDB versión 10.1 o superior.
* Necesita Apache o Nginx para correr el servicio.

***

### Pasos para instalar y configurar Xampp
1. Ejecutaremos el instalador y seguiremos los pasos que nos marca hasta finalizar el proceso.
2. Una vez instalado, abriremos xampp y presionaremos start en los apartados de Apache y MySQL.

![](https://github.com/Spectral666/UF3A4-worpress/blob/main/Captura1.PNG)

3. Para poder usar nuestro Wordpress local necesitaremos nuestra base de datos, la cual explicaremos como hacerlo a continuación:
* Teniendo activado nuestro xampp, nos dirigimos al buscador y tecleamos localhost (en vuestro caso ya os redirigirá al dashboard, en mi caso he de especificar la ruta y me sale en html y no CSS).

![](https://github.com/Spectral666/UF3A4-worpress/blob/main/Captura2.PNG)

* En el dashboard nos iremos a phpMyAdmin. Podemos acceder tanto presionando en el enlace del propio dashboard, como especificando la ruta localhost/phpmyadmin.

![](https://github.com/Spectral666/UF3A4-worpress/blob/main/Captura3.PNG)

* Una vez en nuestro phpMyAdmin, iremos a nuestras bases de datos y crearemos la base de datos con el nombre que queramos agregando el prefijo de bd_ (dentro de ella no crearemos ninguna tabla, ya que cuando instalemos wordpress se crearán automaticamente).

![](https://github.com/Spectral666/UF3A4-worpress/blob/main/Captura4.PNG)

***

## Instalación de nuestro Wordpress Local 5.6
Con Wordpress en local, podremos realizar muchas mas acciones y editar infinitamente mas nuestra web que si lo hicieramos desde Wordpress web. A continuación os enseñaremos como poder instalarlo.

### Pasos para instalar Wordpress Local
1. Primero de todo deberemos de tener nuestro xampp ejecutado con el Apache y MySQL, a la vez habiendo creado nuestra base de datos (en nuestro caso bd_prueba).
2. Descomprimiremos el zip descargado de wordpress en el directorio raíz de nuestro servidor local, htdocs. Recomiendo que le pongamos el nombre de lo que queramos hacer en wordpress local, en nuestro caso le hemos puesto Prueba.

![](https://github.com/Spectral666/UF3A4-worpress/blob/main/Captura11.PNG)

3. Una vez asegurados del paso anterior, en nuestro buscador teclearemos de nuevo localhost, y nos enviará al índex de nuestra carpeta raíz de nuestro servidor local xampp (htdocs).

![](https://github.com/Spectral666/UF3A4-worpress/blob/main/Captura10.PNG)

4. Abriremos la carpeta donde se ubica nuestra web que vamos a crear con wordpress. Empezará el proceso de instalación de nuestro wordpress.

5. Empezaremos con el siguiente paso que muestro en pantalla. El primer recuadro a rellenar es la base de datos que queremos usar, como en nuestro caso ya la hemos creado, pondremos su nombre (bd_prueba). En mi caso al no haber creado ningún usuario, usaré el root, el cual no contiene contraseña. Una vez finalizado el proceso de instalación, crearé un usuario correspondiente en el propio wordpress. El resto de momento lo dejamos tal y como está.

![](https://github.com/Spectral666/UF3A4-worpress/blob/main/Captura5.PNG)

6. En este apartado lo que haremos será poner título del sitio web. Y como he comentado anteriormente crearemos un usuario y una contraseña correspondiente. También seleccionaremos un correo electrónico.

![](https://github.com/Spectral666/UF3A4-worpress/blob/main/Captura6.PNG)

7. Habiendo echo todo lo anterior se nos instalará wordpress local, solo nos faltará loggearnos con un usuario que será el que nos hayamos creado, y LISTO !!!

![](https://github.com/Spectral666/UF3A4-worpress/blob/main/Captura7.PNG)

***

## Glosario

* **Back-end de una aplicación:** el backend de una aplicación es aquello que está detrás de aqu

![](https://github.com/Spectral666/UF3A4-worpress/blob/main/Captura8.PNG)

* **Front-end de una aplicación:**

![](https://github.com/Spectral666/UF3A4-worpress/blob/main/Captura9.PNG)

* **Database de una aplicación:**
* **htdocs:**
* **PHP:**
* **phpMyAdmin:**
* **Role:**
* **Web Server:**
* **Widgets de Wordpress:**