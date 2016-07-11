Welcome to the blog_edgardl wiki!

El proyecto se llevó a cabo en una computadora corriendo Debian Stretch de 32 bits. 

## Pasos

# 1. Instalando Rails

Ruby y SQLite3 se encuentran instalados en la máquina virtual.
![](http://i.imgur.com/xN6hpzy.png?1)

Se instaló Rails sin problema ejecuntando "gem install rails".
![](http://i.imgur.com/WCgcSaM.png?1)

# 2. Crear una aplicación llamada blog

Se creó la nueva aplicación mediante la ejecución del comando "rails new blog"
![](http://i.imgur.com/ipHyZx4.png)

![](http://i.imgur.com/f4r46bJ.png)

# 3. Iniciar el Servidor Web

Al intentar arrancar el servidor web se mostró un error indicando que no se contaba con alguna gema que pudiera ejecutar JavaScript.
![](http://i.imgur.com/9mLRN3U.png)

Se procedió a instalar la gema therubyracer.
![](http://i.imgur.com/XhyiuQ9.png)

Esta vez se pudo iniciar el servidor web sin problema.
![](http://i.imgur.com/K8gqjOO.png)

![](http://i.imgur.com/POt1J2o.png)

# 4. Decir "Hello, Rails"

Se ejecutó "rails generate controller Welcome index".
![](http://i.imgur.com/0b8CunW.png)

Se editó el archivo con el saludo.
![](http://i.imgur.com/Kbbpsc2.png)