Clonar localmente el proyecto de github usando el método de preferencia. Por línea de comandos se hace como sigue:

git clone https://github.com/ISWPOLI/poli-booking.git

[[images/manual_ambiente_desarrollo_1.png]]

Luego se debe importar el proyecto al IDE de preferencia. En el caso de Eclipse se debe importar como un proyecto Maven existente:

[[images/manual_ambiente_desarrollo_3.png]]
[[images/manual_ambiente_desarrollo_4.png]]
[[images/manual_ambiente_desarrollo_5.png]]

Una vez importado el proyecto en Eclipse se debe instalar las dependencias del proyecto. Primero se debe instalar las dependencias de NPM:

[[images/npm_install.png]]

Y luego se debe instalar las dependencias de Bower:

[[images/bower_install.png]]

La aplicación se ejecuta como una aplicación Java.

[[images/manual_ambiente_desarrollo_6.png]]

Se debe indicar a Eclipse la clase principal que contiene el método main:

[[images/manual_ambiente_desarrollo_2.png]]

Una vez arranque la aplicación se mostrará el siguiente mensaje en consola.

[[images/manual_ambiente_desarrollo_7.png]]

Para acceder a la aplicación se debe acceder a [http://localhost:8080/](http://localhost:8080/)

En local se usa la base de datos H2 en memoria, para hacer consultas sobre esta base de datos se puede usar este link:
[http://localhost:8080/h2-console/](http://localhost:8080/h2-console/)