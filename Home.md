Welcome to the blog_edgardl wiki!

El proyecto se llevó a cabo en una computadora corriendo Debian Stretch de 32 bits. 

## Pasos

# Instalando Rails

Ruby y SQLite3 se encuentran instalados en la máquina virtual.
![](http://i.imgur.com/xN6hpzy.png?1)

Se instaló Rails sin problema ejecuntando "gem install rails".
![](http://i.imgur.com/WCgcSaM.png?1)

# Crear una aplicación llamada blog

Se creó la nueva aplicación mediante la ejecución del comando "rails new blog"
![](http://i.imgur.com/ipHyZx4.png)

![](http://i.imgur.com/f4r46bJ.png)

# Iniciar el Servidor Web

Al intentar arrancar el servidor web se mostró un error indicando que no se contaba con alguna gema que pudiera ejecutar JavaScript.
![](http://i.imgur.com/9mLRN3U.png)

Se procedió a instalar la gema therubyracer.
![](http://i.imgur.com/XhyiuQ9.png)

Esta vez se pudo iniciar el servidor web sin problema.
![](http://i.imgur.com/K8gqjOO.png)

![](http://i.imgur.com/POt1J2o.png)

# Decir "Hello, Rails"

Se ejecutó "rails generate controller Welcome index".
![](http://i.imgur.com/0b8CunW.png)

Se editó el archivo con el saludo.
![](http://i.imgur.com/Kbbpsc2.png)

# Configurando la página de inicio de la aplicación

Se hizo el mapeo para que se llame al controlador "Welcome" cuando se llame a la aplicación.
![](http://i.imgur.com/XZwCr6m.png)

Funcionó a la perfección.
![](http://i.imgur.com/tpmP9wv.png)

# Ejecutando

Se modificó config/routes.rb
![](http://i.imgur.com/LmLYxyC.png)

# Trabajo de campo

Se hicieron las modificaciones necesarias para que la ruta, el controlador y la acción funcionaran juntas.
![](http://i.imgur.com/JYbKYEK.png)

# La primera forma

Aunque la forma ya carga, el botón aún no funciona.
![](http://i.imgur.com/L1LNa5Q.png)

# Mostrando articulos

Ahora finalmente se puede utilizar la forma y el botón.
![](http://i.imgur.com/vkJVYn1.png)

# Enlistando todos los articulos

Funcionó a la perfección.
![](http://i.imgur.com/8jPpDXo.png)

# Agregando links

Los links se agregaron sin problema.
![](http://i.imgur.com/elUBW1k.png)

![](http://i.imgur.com/3wmC1lZ.png)

# Agregando validación

No se pueden agregar artículos sin título.
![](http://i.imgur.com/SEQe8NM.png)

# Editando articulos

Se agregaron links que permiten la edición de los artículos.
![](http://i.imgur.com/WETmOlH.png)

# Borrando artículos

Se agregó una opción que permite borrar artículos.
![](http://i.imgur.com/12rklc5.png)

![](http://i.imgur.com/Jt36ubU.png)

# Agregando un segundo modelo a la aplicación