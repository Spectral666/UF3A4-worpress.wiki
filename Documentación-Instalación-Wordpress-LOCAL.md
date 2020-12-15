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
* En el dashboard nos iremos a phpMyAdmin. Podemos acceder tanto presionando en el enlace del propio dashboard, como especificando la ruta localhost/phpmyadmin.
* Una vez en nuestro phpMyAdmin, iremos a nuestras bases de datos y crearemos la base de datos con el nombre que queramos agregando el prefijo de bd_ (dentro de ella no crearemos ninguna tabla, ya que cuando instalemos wordpress se crearán automaticamente).
*


