# Instalación de CMS en arquitectura de 4 capas en alta disponibilidad.
## IWEB - ASIR 2
### Carla González Da Costa
#### 10/12/2026

## ÍNDICE:

1. Direccionamiento IP
Voy a utilizar una red interna propia:
------------------------------------------------------------------------------------
192.168.100.0/24
Máquina	Dirección IP
balanceadorCarla	192.168.100.10
serverweb1Carla	192.168.100.11
serverweb2Carla	192.168.100.12
serverNFSC​​arla	192.168.100.13
proxyBBDDCarla	192.168.100.14
serverdatosCarla	192.168.100.21
serverdatos2Carla	192.168.100.22
serverdatos3Carla	192.168.100.23

2. Crear la carpeta de trabajo y configurar Vagrantfile
   En mi host voy a crear la carpeta de la tarea donde incluiré toda la información sobre la práctica, tiene la siguiente ruta:
   C:\Users\User\Documents\ASIR_2\WEB\practica_4_capas

   Una vez creada la carpeta, desde esa ruta abro el CMD y hago `vagrant init` para que se cree el Vagrantfile iniciar+l y luego editarlo según la tarea.

   Abro el archivo Vagrantfile que se ha creado con vagrant init utilizando Visual Studio Code y voy ha editarlo para crear las ocho máquinas.

   ![1º vm balanceador web, vagrantfile](images/vagrantfile_corregido.png)


3. Crear el fichero .env
  Voy a crear un archivo llamado .env en la misma carpeta donde están el Vagrantfile y la carpeta del proyecto.
Este archivo contendrá las variables que utilizarán los scripts de instalación, principalmente las credenciales de WordPress y MariaDB.

![archivo .env](images/env_corregido.png)

También voy a crear el archivo .env.exaple, el cual será una plantilla sin contraseñas reales que incluiré en el repositorio de GitHub de esta práctica.


4. Crear la carpeta y scripts de provisionamiento.
 Esta carpeta contendrá todos los scripts Bash que utilizará Vagrant para instalar y configurar automáticamente los servicios.

  El primer scripts que creo es mariadb_galera.sh. Lo utilizaremos en los tres nodos de base de datos para:
- Instalar MariaDB y Galera.
- Configurar la comunicación entre los tres nodos.
- Crear el clúster sincronizado.
- Preparar la base de datos y el usuario de WordPress.
- Configurar los permisos de acceso.

![scripts mariadb_galera.sh](images/prov_mariadb.png)

El siguiente paso es crear los script del servidor NFS + PHP-FPM (nfs_php.sh).
- NFS: almacenará WordPress y compartirá sus archivos con los dos servidores web.
- PHP-FPM: procesará el código PHP que envíen los servidores web.

![script NFS - PHP](images/prov_nfs.png)

Lo que he configurado en ese script que vemos en la imagen es:
- Instalamos NFS y PHP-FPM.
- Descargamos WordPress y lo almacenamos en /var/www/html/wordpress.
- Compartimos esa carpeta exclusivamente con los dos servidores web.
- Activamos root_squash para que el usuario root de los clientes NFS no tenga privilegios de root en el servidor.
- Configuramos PHP-FPM para escuchar en el puerto TCP 9000.
- Limitamos las conexiones PHP-FPM a los dos servidores web.
- Preparamos wp-config.php para conectar WordPress con HAProxy (192.168.100.14).

Otro script que voy a crear es el de los servidores web (servidor_web.sh)

![script servidor web](images/prov_sweb.png)

En este script he configurado:
- Instalamos Nginx y el cliente NFS.
- Montamos la carpeta WordPress del servidor NFS.
- Configuramos el montaje automático al arrancar.
- Configuramos Nginx para servir WordPress.
- Enviamos las peticiones PHP a PHP-FPM mediante TCP (puerto 9000).
- Añadimos una cabecera X-Backend-Server para identificar qué servidor web responde.
- Configuramos la IP real del visitante mediante X-Forwarded-For.

Voy a utilizar el mismo script para los dos servidores porque ambos deben tener la misma configuración y así evitamos duplicar código.


Siguiente paso, crear el script de HAProxy (haproxy.sh). Será el balanceador de las conexiones a la base de datos.
Su función será recibir las conexiones de WordPress y repartirlas entre los tres nodos MariaDB Galera.

![script haproxy](images/prov_haproxy.png)

Lo que he configurado en ese código:
- Instalamos HAProxy.
- Creamos un punto de entrada en la dirección 192.168.100.14, puerto 3306.
- Configuramos los tres nodos MariaDB como servidores de destino.
- Utilizamos leastconn para repartir las conexiones según el número de conexiones activas.
- Activamos comprobaciones TCP para detectar nodos que dejan de responder.
  

Después, creo el script del balanceador de web Nginx (balanceador.sh). Su función será repartir las peticiones HTTP entre los dos servidores web.

![script balanceador nginx](images/script_nginx.png)


Ya tendríamos los cinco scripts de porvisionamiento:
![script de provisionamiento](images/provisionamiento.png)

Por último, edito el Vagrantfile para decirle a cada vm que tiene que mirar los scripts de provisionamiento correspondiente a cada vm para que ejecta ese código también cuando vaya a crear la vm.

Ahora ya hago `vagrant up` para que se inicien y creen las 8 vms. 


5. Comprobación de las capas.

   5.1 Galera. Nodo 1
   - `vagrant ssh serverdatosCarla`
   - `sudo mariadb -e "SHOW STATUS LIKE 'wsrep_cluster_size'; SHOW STATUS LIKE 'wsrep_cluster_status'; SHOW STATUS LIKE 'wsrep_local_state_comment';"`
     ![comprobación nodo 1 galera](images/comprobacion_galera.png)

   5.2 HA Proxy y acceso a la base de datos.
   Entro en serverNFSCarla `vagrant ssh serverNFSCarla`
   ![comporbación NFS](images/comporbacion_NFS.png)

   ![acceso directo a nodo](images/acceso_nodo.png)
   Se deniega el acceso al nodo.

   ![PHP-FPM](images/comprobacion.png)

   5.3 Montaje NFS
   Entro en serverweb1Carla:
   ![comprobacion](images/comprobacion02.png)

   Entro en serverweb2Carla:
   ![comprobacion](images/comprobacion03.png)

   5.4 Balanceador
   ![comprobacion url](images/comprobacion_url.png)


 6. Instalar y personalizar Wordpress
    Cuando escribo http://localhost:8080/wp-admin en el navegador del hosts para instalar Wordpress, la página me redirige a esta:  http://localhost/wp-admin/install.php

    Por lo que desde el directorio de mi carpeta entro en el CMD y pongo este comando:
    ```bash
    grep -n -E 'WP_HOME|WP_SITEURL|DB_HOST' /var/www/html/wordpress/wp-config.php
    ```
    Nos confirma que Wordpress recibe la petición sin el puerto 8080 y por eso redirige a esa url. El servidor serverweb1Carla responde bien pero ahora tengo que averiguar quien pierde el puerto por el camino, si el balanceador o los servidores web.
    ![error](images/error01.png)

   ![error](images/error02.png)
   Esta imagen nos confirma que el puerto se pierde en los servidores web, en PHP o en wp-config.php

 ![error](images/error_hosts.png)

 El problema está en los dos servidores web. La variable $host no conserva el puerto 8080. Tenemos que sustituirla por $http_host. Por lo que ahora voy ha corregir ambos servidores:
 `vagrant ssh serverweb1Carla -c "sudo sed -i 's/fastcgi_param  HTTP_HOST        \$host;/fastcgi_param  HTTP_HOST        \$http_host;/' /etc/nginx/fastcgi_params"`

 `vagrant ssh serverweb2Carla -c "sudo sed -i 's/fastcgi_param  HTTP_HOST        \$host;/fastcgi_param  HTTP_HOST        \$http_host;/' /etc/nginx/fastcgi_params"`

 Y ahora reinicio Nginx en ambos servidores:
 `vagrant ssh serverweb1Carla -c "sudo nginx -t && sudo systemctl restart nginx"`

 `vagrant ssh serverweb2Carla -c "sudo nginx -t && sudo systemctl restart nginx"`

 Por último, compruebo que se ha cambiado:
 `vagrant ssh serverweb1Carla -c "grep -n HTTP_HOST /etc/nginx/fastcgi_params"`

 `vagrant ssh serverweb2Carla -c "grep -n HTTP_HOST /etc/nginx/fastcgi_params"`

 ![solucionado](images/solucionado.png)

 Como vemos en la imagen, ya se ha solucionado y el puerto 8080 no debería perderse. Por ello, desde el navegador accedo a http://localhost:8080 para instalar WordPress.
 ![instalacion wordpress](images/instalacionwp.png)


 7. Modificar sesión WordPress
    Una vez que se ha instalado correctamente, voy a modificar lo que me pide el enunciado (tu nombre en el título, un tema distinto del que trae por defecto y al menos una entrada propia).

    ![cambio titulo](images/titulowp.png)
    ![cambio tema](images/enlacewp.png)
    ![añadido usuario](images/usuariowp.png)

    
8. Screencash
   Adjunto el enlace al vídeo sonbre el funcionamiento de la práctica:
   [screencash](images/screencash_practica_disponibilidad.mp4)

   
 

   
   


  
  
   






































