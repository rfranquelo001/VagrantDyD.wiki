Diseño y despliegue de infraestructuras y servicios telemáticos
# Ejercicio Vagrant
## 1. Introducción
El objetivo de esta práctica es aprender a desplegar servicios usando máquinas virtuales. Para ello, utilizaremos la herramienta Vagrant. El caso a implementar plantea la creación de los servicios de la empresa akme.eus. Esta empresa constará de cuatro departamentos: Calidad, Desarrollo, Servicios Externos y Recursos Internos. Por lo tanto, se desplegarán servicios web para los departamentos de Desarrollo, Calidad y Recursos Externos y, por otro lado, se desplegarán los servicios internos de DNS y git.
Para el despliegue emplearemos el sofware Vagrant junto con VirtualBox. Mediante el Vagrantfile podremos desplegar todos los servicios necesarios de forma automática ya que, este archivo es el encargado de describir las máquinas virtuales necesarias para el proyecto, así como la forma de configurar y aprovisionar las máquinas.

## 2. Primeros pasos
En primer lugar, instalaremos Vagrant y crearemos la máquina virtual. En este caso, hemos instalado Vagrant en Windows. Para crear la máquina hemos ejecutado el comando `vagrant init debian/contrib-jessie64`. A continuación, para arrancar la máquina hemos ejecutado `vagrant up`. Una vez se ha instalado y verificado el correcto funcionamiento de Vagrant, hemos decidido las direcciones IP de las máquinas, asignando las siguientes direcciones:

<table>
<tr><th>Máquina</th><th>Dir IP</th>
<tr><td>Calidad</td><td>192.168.33.10</td>
</tr>
<tr><td>Desarrollo</td><td>192.168.33.20</td>
</tr>
<tr><td>ServiciosExternos</td><td>192.168.33.30</td>
</tr>
</tr>
<tr><td>DNS</td><td>192.168.33.40</td>
</tr>
</tr>
<tr><td>Repositorios</td><td>192.168.33.50</td>
</tr>
</table>
El siguiente paso será editar el Vagrantfile para configurar las máquinas. Hemos decidido utilizar un solo Vagrantfile para configurar todos los servicios.[1]

## 3. Servidores de Calidad, Desarrollo y Servicios externos
Estos tres servidores son máquinas con SO Debian que contienen un servidor Apache que gestiona una página Wordpress. Además, para poder instalar Wordpress es necesario instalar una base de datos MySQL. La instalación de Apache, MySQL y Wordpress se automatiza y los ficheros de configuración obtenidos se copiarán en las ubicaciones pertinentes de las VM.
Los ficheros de configuración que se obtienen serán:

<table>
<tr><td>wordpress.config</td><td>fichero de configuración de Wordpress donde se indican datos como el nombre del servidor [2]</td>
</tr>
<tr><td>wp-config.php</td><td>fichero que indica la configuración del sitio de Wordpress específico [2]</td>
</tr>
<tr><td>wp.sql</td><td>contiene las sentencias para la creación de la base de datos (wordpressBBDD)</td>
</tr>
</table>

## 4. Servidor git
Dentro del servidor de Git encontraremos un repositorio para cada departamento: "dev" para desarrollo, "prod" para recursos externos y "test" para calidad. 
La instalación y configuración del servidor se realiza mediante el archivo "git-server-setup.sh" [3]. La dirección ip del servidor git es 192.168.33.50. Primero, se instala git, se crean los usuarios, los directorios para los archivos ssh y el archivo de claves autorizadas para loggearse mediante ssh. Además, se definen diferentes permisos para cada uno de los usuarios y finalmente, se crean los repositorios.

<table>
<tr><th>Repositorio</th><th>Departamento</th><th>Usuario</th><th>Permisos</th>
<tr><td>dev</td><td>Desarrollo</td><td>u_d1</td><td>push u_d1</td>
</tr>
<tr><td>test</td><td>Calidad</td><td>u_q1</td><td>push u_q1</td>
</tr>
<tr><td>prod</td><td>Servicios Externos</td><td>u_es1</td><td>push u_es1</td>
</tr>
</table>


## 5. Servidor DNS
Probando a ver si se editar esto

## 6. Organización del trabajo

## 7. Referencias
[1]. https://desarrollowebtutorial.com/vagrant-multiples-maquinas-virtuales-y-multiples-carpetas-sincronizadas/

[2]. https://www.donwordpress.com/blog/hosting/guia-instalar-wordpress-linux#Preparar_base_de_datos_para_WordPress
     https://www.folkstalk.com/2022/09/apache-wordpress-config-file-with-code-examples.html

[3]. https://www.andrewhoog.com/post/howto-setup-a-private-git-server-on-ubuntu-18.04/