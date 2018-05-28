# Contenedores Docker
Los contenedores Docker son un entorno autónomo y ligero que contiene todo lo necesario para correr por si mismo, sin necedidad de descargar librerías, frameworks, etc. Esto permite que todos los desarrolladores trabajen en el mismo entorno, evitando problemas que podrían ser generados por diferentes versiones de un lenguaje de programación o del framework utilizado.

# Docker-compose
Docker compose es una herramienta que permite definir y crear multiples contenedores docker de manera sencilla mediante un archivo de configuración llamado docker-compose.yaml o docker-compose.yml el cual se encuentra en la carpeta raiz del proyecto.

# Red Docker
En docker existen las redes que permiten conectar distintos contenedores, sin estas redes no podría existir intercambio de información entre contenedores. Los contenedores existentes dentro de un mismo archivo docker-compose quedan conectados automáticamente, pero, si se desea tener servicios corriendo en distintos repositorios, como ocurriría en una arquitectura micro-servicios, es necesario crear una red externa. La red externa se corre por medio del comando >docker network create nombre_red>

# Correr contenedores con docker-compose
El comando para correr un contenedor es > docker-compose up>.
Si es la primera vez que se corre el contenedor, además se debe agregar la etiqueta --build, con la cual se creará el contenedor y además se bajaran las dependencias necesarias para que el contenedor pueda correr por si mismo. (> docker-compose up --build> )
