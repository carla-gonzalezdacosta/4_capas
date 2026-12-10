# Instalación de CMS en arquitectura de 4 capas en alta disponibilidad.
## IWEB - ASIR 2
### Carla González Da Costa
#### 10/12/2026

## ÍNDICE:
1. Introducción
2. Direccionamiento IP
3. Creación de la carpeta de trabajo y del Vagrantfile
4. Fichero `.env`
5. Scripts de aprovisionamiento
6. Puesta en marcha de las máquinas
7. Comprobación de las capas
8. Instalación y personalización de WordPress
9. Problemas encontrados y soluciones
10. Screencast


## 1. Introducción
En esta práctica se instala el CMS **WordPress** sobre una arquitectura de **cuatro capas en alta disponibilidad**, desplegada con **Vagrant** y **VirtualBox** a partir de ocho máquinas virtuales. Todo el aprovisionamiento se automatiza con scripts Bash.

Las cuatro capas son:

| Capa | Función | Máquinas |
|------|---------|----------|
| 1. Balanceador web | Recibe las peticiones HTTP y las reparte entre los servidores web (Nginx). | `balanceadorCarla` |
| 2. Servidores web | Sirven WordPress y envían el código PHP a PHP-FPM. | `serverweb1Carla`, `serverweb2Carla` |
| 3. Almacenamiento y PHP | Comparte los archivos de WordPress por NFS y procesa el PHP con PHP-FPM. | `serverNFSCarla` |
| 4. Base de datos | Proxy HAProxy y clúster MariaDB Galera de tres nodos. | `proxyBBDDCarla`, `serverdatosCarla`, `serverdatos2Carla`, `serverdatos3Carla` |


## 2. Direccionamiento IP
   Se utiliza una red interna propia: **192.168.100.0/24**.

| Máquina | Dirección IP | Función |
|---------|--------------|---------|
| balanceadorCarla | 192.168.100.10 | Balanceador web (Nginx) |
| serverweb1Carla | 192.168.100.11 | Servidor web 1 |
| serverweb2Carla | 192.168.100.12 | Servidor web 2 |
| serverNFSCarla | 192.168.100.13 | NFS + PHP-FPM |
| proxyBBDDCarla | 192.168.100.14 | Balanceador de base de datos (HAProxy) |
| serverdatosCarla | 192.168.100.21 | Nodo 1 de Galera |
| serverdatos2Carla | 192.168.100.22 | Nodo 2 de Galera |
| serverdatos3Carla | 192.168.100.23 | Nodo 3 de Galera |


## 3. Creación de la carpeta de trabajo y del Vagrantfile

En el equipo anfitrión creo la carpeta de la tarea, donde guardaré toda la información de la práctica:

```
C:\Users\User\Documents\ASIR_2\WEB\practica_4_capas
```

Desde esa ruta abro el CMD y ejecuto `vagrant init`, que genera el fichero `Vagrantfile`. A continuación lo abro con Visual Studio Code y lo edito para definir las ocho máquinas virtuales.

![Vagrantfile con las ocho máquinas](imagenes/8vm_vagrantfile.png)

![Definición de la primera máquina (balanceador web)](imagenes/maquina1_vagrantfile.png)



## 4. Fichero `.env`

Creo un archivo `.env` en la misma carpeta que el `Vagrantfile`. Contiene las variables que usan los scripts de instalación, principalmente las credenciales de WordPress y MariaDB.

![Fichero .env](imagenes/env.png)

También creo el archivo `.env.example`, una plantilla **sin contraseñas reales** que se incluye en el repositorio de GitHub en lugar del `.env` verdadero.


## 5. Scripts de aprovisionamiento

Todos los scripts se guardan en una carpeta de aprovisionamiento. Vagrant los ejecuta automáticamente al crear cada máquina.

### 5.1. `mariadb_galera.sh` (nodos de base de datos)

Se usa en los tres nodos de base de datos y se encarga de:

- Instalar MariaDB y Galera.
- Configurar la comunicación entre los tres nodos.
- Crear el clúster sincronizado.
- Preparar la base de datos y el usuario de WordPress.
- Configurar los permisos de acceso.

![Script mariadb_galera.sh](imagenes/scripts_mariadb.png)

### 5.2. `nfs_php.sh` (servidor NFS y PHP-FPM)

- **NFS** almacena WordPress y comparte sus archivos con los dos servidores web.
- **PHP-FPM** procesa el código PHP que envían los servidores web.

Configuración realizada:

- Instalación de NFS y PHP-FPM.
- Descarga de WordPress en `/var/www/html/wordpress`.
- Carpeta compartida exclusivamente con los dos servidores web.
- `root_squash` activado, para que el usuario root de los clientes no tenga privilegios de root en el servidor.
- PHP-FPM escuchando en el puerto TCP 9000 y limitado a los dos servidores web.
- `wp-config.php` preparado para conectar WordPress con HAProxy (`192.168.100.14`).

![Script nfs_php.sh](imagenes/script_nfs_php.png)

### 5.3. `servidor_web.sh` (servidores web)

Se usa el mismo script en los dos servidores, porque deben tener la misma configuración y así se evita duplicar código.

- Instalación de Nginx y del cliente NFS.
- Montaje de la carpeta de WordPress del servidor NFS, con montaje automático al arrancar.
- Configuración de Nginx para servir WordPress.
- Envío de las peticiones PHP a PHP-FPM por TCP (puerto 9000).
- Cabecera `X-Backend-Server`, para identificar qué servidor web responde.
- Configuración de la IP real del visitante mediante `X-Forwarded-For`.

![Script servidor_web.sh](imagenes/script_servidor_web.png)

### 5.4. `haproxy.sh` (balanceador de la base de datos)

Recibe las conexiones de WordPress y las reparte entre los tres nodos MariaDB Galera.

- Instalación de HAProxy.
- Punto de entrada en `192.168.100.14:3306`.
- Los tres nodos MariaDB como servidores de destino.
- Algoritmo `leastconn`, que reparte las conexiones según las que haya activas en cada nodo.
- Comprobaciones TCP para detectar los nodos que dejan de responder.

![Script haproxy.sh](imagenes/haproxy.png)

### 5.5. `balanceador.sh` (balanceador web)

Reparte las peticiones HTTP entre los dos servidores web con Nginx.

![Script balanceador.sh](imagenes/script_nginx.png)

Con esto quedan creados los cinco scripts de aprovisionamiento:

![Scripts de aprovisionamiento](imagenes/provisionamiento.png)

Por último, edito el `Vagrantfile` para indicar a cada máquina qué script debe ejecutar al crearse.

![Provisionamiento de Galera](imagenes/prov_mariadb.png)

![Provisionamiento de NFS](imagenes/prov_nfs.png)

![Provisionamiento de los servidores web](imagenes/prov_sweb.png)

![Provisionamiento de HAProxy](imagenes/prov_haproxy.png)


## 6. Puesta en marcha de las máquinas

Con todo configurado, ejecuto desde la carpeta del proyecto:

```bash
vagrant up
```

Vagrant crea y aprovisiona las ocho máquinas virtuales.


## 7. Comprobación de las capas

### 7.1. Clúster Galera

Entro en el primer nodo y compruebo el estado del clúster:

```bash
vagrant ssh serverdatosCarla
sudo mariadb -e "SHOW STATUS LIKE 'wsrep_cluster_size'; SHOW STATUS LIKE 'wsrep_cluster_status'; SHOW STATUS LIKE 'wsrep_local_state_comment';"
```

El resultado correcto es `wsrep_cluster_size = 3`, `wsrep_cluster_status = Primary` y `wsrep_local_state_comment = Synced`.

![Comprobación de Galera](imagenes/comprobacion_galera.png)

### 7.2. HAProxy y acceso a la base de datos

Desde `serverNFSCarla` compruebo que la conexión a la base de datos funciona a través de HAProxy:

```bash
vagrant ssh serverNFSCarla
```

![Comprobación desde el servidor NFS](imagenes/comporbacion_NFS.png)

También compruebo que el **acceso directo a un nodo de la base de datos está denegado** para el usuario de WordPress, de modo que solo se puede entrar por HAProxy.

![Acceso directo denegado](imagenes/acceso_nodo.png)

### 7.3. PHP-FPM y montaje NFS

Compruebo que PHP-FPM está escuchando en el puerto 9000 y que los servidores web montan correctamente la carpeta compartida.

![Comprobación 1](imagenes/comprobacion.png)

En `serverweb1Carla`:

![Montaje NFS en serverweb1Carla](imagenes/comprobacion02.png)

En `serverweb2Carla`:

![Montaje NFS en serverweb2Carla](imagenes/comprobacion03.png)

### 7.4. Balanceador web

Compruebo que el balanceador reparte las peticiones entre los dos servidores web, observando la cabecera `X-Backend-Server`, que cambia de un servidor a otro.

![Comprobación del balanceador](imagenes/comprobacion_url.png)


## 8. Instalación y personalización de WordPress

### 8.1. Instalación

Accedo desde el navegador del anfitrión a `http://localhost:8080/wp-admin`. 

## 9. Problemas encontrados y soluciones

### Problema 1: WordPress redirige perdiendo el puerto 8080

Al escribir `http://localhost:8080/wp-admin` para instalar WordPress, la página me redirigía a `http://localhost/wp-admin/install.php`, sin el puerto 8080.

Ejecuté el siguiente comando para revisar la configuración de WordPress:

```bash
grep -n -E 'WP_HOME|WP_SITEURL|DB_HOST' /var/www/html/wordpress/wp-config.php
```

Esto confirmó que WordPress recibía la petición sin el puerto. El servidor `serverweb1Carla` respondía bien, así que había que averiguar en qué punto del camino se perdía: en el balanceador o en los servidores web.

![Error de redirección](imagenes/error01.png)

![Diagnóstico del error](imagenes/error02.png)

El puerto se perdía en los servidores web: en `fastcgi_params`, la variable `$host` no conserva el puerto 8080.

**Solución.** Sustituir `$host` por `$http_host` en ambos servidores web:

```bash
vagrant ssh serverweb1Carla -c "sudo sed -i 's/fastcgi_param  HTTP_HOST        \$host;/fastcgi_param  HTTP_HOST        \$http_host;/' /etc/nginx/fastcgi_params"
vagrant ssh serverweb2Carla -c "sudo sed -i 's/fastcgi_param  HTTP_HOST        \$host;/fastcgi_param  HTTP_HOST        \$http_host;/' /etc/nginx/fastcgi_params"
```

Después reinicié Nginx en ambos:

```bash
vagrant ssh serverweb1Carla -c "sudo nginx -t && sudo systemctl restart nginx"
vagrant ssh serverweb2Carla -c "sudo nginx -t && sudo systemctl restart nginx"
```

Y comprobé que el cambio se había aplicado:

```bash
vagrant ssh serverweb1Carla -c "grep -n HTTP_HOST /etc/nginx/fastcgi_params"
vagrant ssh serverweb2Carla -c "grep -n HTTP_HOST /etc/nginx/fastcgi_params"
```


![Problema solucionado](imagenes/solucionado.png)

Tras corregir el problema del puerto, el instalador funciona correctamente en `http://localhost:8080`.

![Instalación de WordPress](imagenes/instalacionwp.png)

### 9.1. Personalización

Una vez instalado, realizo los cambios que pide el enunciado:

1. **Título del sitio** con mi nombre.
2. **Tema** distinto del que trae WordPress por defecto.
3. **Una entrada propia** y un usuario añadido (colaborador).

![Cambio de título](imagenes/titulowp.png)

![Usuario añadido](imagenes/usuariowp.png)

![Enlace de WordPress](imagenes/enlacewp.png)



## 10. Screencast

Enlace al vídeo que muestra el funcionamiento de la práctica (alta disponibilidad incluida):

[Ver screencast](ENLACE_AL_VIDEO)







