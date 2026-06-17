# Proyecto Final SIS313: Streaming Educativo USFX
Asignatura: SIS313: Infraestructura, Plataformas Tecnológicas y Redes
Semestre: 1/2026
Docente: Ing. Marcelo Quispe Ortega
Integrantes: Fernandez Menacho Nicol Milena
             Morejon Morales luz Yumara
             Paola Alvarez Oliva
             Aaron Andrade Mallco
---------------------------------------------
# Miembros del Equipo ([2])
| Nombre Completo            | Rol en el Proyecto                              | Contacto       |
| -------------------------- | ----------------------------------------------- | -------------- |
| Nicol Fernandez Menacho    | Proxy Monitor / Balanceador (proxy-monitor)     | GitHub / Email |
| Luz Yumana Morejón Morales | Servidor de Aplicación 1 (app1-usfx)            | GitHub / Email |
| Aaron Andrade Mallco       | Servidor de Aplicación 2 (app2-usfx)            | GitHub / Email |
| Paola Alvarez Oliva        | Base de Datos y Backup (db-usfx / backup-admin) | GitHub / Email |

# I. Objetivo del Proyecto
Implementar una plataforma de streaming educativo para la Universidad San Francisco Xavier, desplegada sobre una arquitectura distribuida de cinco servidores en la VLAN 214, que permita el acceso a contenidos académicos mediante el dominio `streaming.usfx.local`, utilizando un proxy inverso Nginx con balanceo de carga entre dos servidores de aplicación Node.js, una base de datos MariaDB para la gestión de información académica, monitoreo en tiempo real con Prometheus y Grafana, cifrado del tráfico mediante TLS/HTTPS, scripts de verificación de estado de los nodos y respaldos automáticos de la base de datos y contenidos educativos.

El proyecto tiene como finalidad aplicar de manera práctica los conceptos avanzados de infraestructura, plataformas tecnológicas y redes, integrando servicios de red, balanceo de carga, seguridad, monitoreo, automatización y respaldo, para construir una solución funcional, escalable y orientada al contexto académico universitario.
#  II. Justificación e Importancia

El desarrollo de una plataforma de streaming educativo resulta importante dentro del contexto universitario, debido a la necesidad de contar con servicios digitales que permitan organizar, distribuir y consultar contenidos académicos de forma segura, continua y accesible. En este sentido, el proyecto responde a una necesidad real de infraestructura tecnológica, ya que no se limita al diseño de una página web, sino que integra servidores, red interna, balanceo de carga, base de datos, monitoreo, cifrado y respaldo de información.

La implementación de esta plataforma permite aplicar conceptos fundamentales de la asignatura SIS313, como proxy inverso, balanceo de carga, DNS interno, despliegue de aplicaciones, administración de base de datos, monitoreo de recursos, automatización mediante scripts, seguridad mediante TLS y respaldo programado de información. Estos elementos son relevantes porque permiten construir una arquitectura más robusta, capaz de mantener la disponibilidad del servicio incluso cuando una aplicación presenta fallas, además de facilitar el control del estado de los servidores mediante herramientas de monitoreo.

Asimismo, el proyecto aporta valor académico porque simula un entorno real de una plataforma educativa universitaria. Los estudiantes podrían acceder a videos organizados por carreras, materias y docentes, mientras que la infraestructura permite administrar los contenidos desde una base de datos centralizada. Como mejora adicional, se plantea la incorporación de funciones de seguimiento académico, como preguntas de atención durante la reproducción del video y control de progreso, fortaleciendo el uso de la plataforma como herramienta de apoyo al aprendizaje.

Por tanto, la importancia del proyecto radica en que permite integrar la teoría y la práctica en una solución funcional, segura y escalable, demostrando cómo una infraestructura distribuida puede sostener un servicio académico moderno. Además, la separación de roles por servidor mejora la organización, facilita la administración y permite evidenciar el funcionamiento de cada componente dentro de la arquitectura implementada.
# III. Tecnologías y Conceptos Implementados
### 3.1. Tecnologías Clave

Para la implementación de la plataforma de streaming educativo USFX se utilizaron diferentes tecnologías orientadas al despliegue de servicios, administración de red, seguridad, monitoreo y respaldo de información. Cada una cumple una función específica dentro de la arquitectura distribuida del proyecto.

**Nginx:** Se utilizó como proxy inverso y balanceador de carga. Este servicio recibe las solicitudes realizadas al dominio `streaming.usfx.local` y las distribuye entre los servidores de aplicación `app1-usfx` y `app2-usfx`, permitiendo mejorar la disponibilidad del sistema y repartir las peticiones entre ambos nodos.

**Node.js:** Se empleó para desarrollar y ejecutar la aplicación web de streaming educativo. La aplicación muestra la interfaz principal de la plataforma, los contenidos académicos, las materias, los videos y el servidor activo que responde a la solicitud.

**PM2:** Se utilizó como gestor de procesos para mantener la aplicación Node.js activa en los servidores de aplicación. PM2 permite iniciar, reiniciar y supervisar el estado de la aplicación, asegurando que el servicio continúe ejecutándose.

**MariaDB:** Se implementó como sistema gestor de base de datos relacional. En esta base se almacena la información académica de la plataforma, como carreras, materias, docentes, videos y preguntas asociadas al contenido educativo.

**BIND9:** Se utilizó como servidor DNS interno para resolver el dominio `streaming.usfx.local` hacia la dirección IP del servidor proxy. Esto permite acceder a la plataforma mediante un nombre de dominio en lugar de utilizar directamente la dirección IP.

**Prometheus:** Se implementó para recolectar métricas de los servidores que forman parte de la infraestructura. Permite obtener información sobre el estado de los nodos, consumo de recursos y disponibilidad de servicios.

**Grafana:** Se utilizó para visualizar las métricas recolectadas por Prometheus mediante paneles gráficos. A través de Grafana se puede observar el uso de CPU, memoria RAM, disco y estado general de los servidores.

**Node Exporter:** Se instaló en los servidores para exponer métricas del sistema operativo, como uso de CPU, memoria, almacenamiento y red. Estas métricas son recolectadas por Prometheus y visualizadas en Grafana.

**OpenSSL y TLS/HTTPS:** Se utilizaron para generar un certificado autofirmado y habilitar el acceso seguro a la plataforma mediante HTTPS. Además, se configuró la redirección automática de HTTP hacia HTTPS para cifrar el tráfico entre el cliente y el servidor proxy.

**Bash y Cron:** Se emplearon para automatizar tareas administrativas, principalmente el script de health check y los respaldos automáticos. Cron permite programar la ejecución periódica de estos scripts.

**mysqldump:** Se utilizó para generar copias de seguridad de la base de datos MariaDB. Esta herramienta permite exportar la información académica de la plataforma para su posterior recuperación en caso de fallas.

**SSH:** Se utilizó para la administración remota de los servidores y también para habilitar túneles de acceso desde un equipo cliente externo hacia los servicios internos de la VLAN 214.

---

### 3.2. Conceptos de la Asignatura Puestos en Práctica

En el desarrollo del proyecto se aplicaron diferentes conceptos avanzados de la asignatura SIS313, integrando servicios de red, seguridad, monitoreo, automatización y administración de servidores.

✅ **Balanceo de carga y proxy inverso:**
Se implementó Nginx como punto de entrada principal de la plataforma. El proxy recibe las solicitudes del dominio `streaming.usfx.local` y distribuye el tráfico entre dos servidores de aplicación, `app1-usfx` y `app2-usfx`, permitiendo mejorar la disponibilidad del servicio.

✅ **DNS interno:**
Se configuró BIND9 para resolver el dominio `streaming.usfx.local` dentro de la red lógica del proyecto. Esto permite acceder al sistema mediante un nombre de dominio interno, simulando el funcionamiento de una plataforma institucional.

✅ **Seguridad y cifrado TLS/HTTPS:**
Se habilitó HTTPS mediante un certificado TLS autofirmado, asegurando que el tráfico entre el cliente y el servidor proxy se encuentre cifrado. También se configuró la redirección forzada de HTTP hacia HTTPS.

✅ **Despliegue de aplicaciones con alta disponibilidad básica:**
La aplicación web fue desplegada en dos servidores independientes mediante Node.js y PM2. Esta configuración permite que, si uno de los servidores de aplicación deja de responder, el sistema pueda continuar funcionando mediante el otro nodo disponible.

✅ **Administración de base de datos:**
Se implementó MariaDB como base de datos central para almacenar información académica de la plataforma, incluyendo carreras, materias, docentes, videos y preguntas. La base de datos se encuentra separada de los servidores de aplicación, siguiendo una arquitectura distribuida.

✅ **Monitoreo en tiempo real:**
Se utilizó Prometheus y Grafana para supervisar los recursos de los servidores. Esto permite observar el estado de la infraestructura, identificar posibles fallas y analizar el consumo de CPU, memoria RAM y almacenamiento.

✅ **Automatización de tareas administrativas:**
Se desarrollaron scripts Bash para realizar verificaciones de estado de los servicios y respaldos automáticos. Estas tareas se programaron mediante Cron, reduciendo la intervención manual del administrador.

✅ **Backups y recuperación:**
Se configuró un servidor dedicado para realizar copias de seguridad de la base de datos de la plataforma. Además, se realizó una prueba de restauración para validar que la información respaldada pueda recuperarse correctamente.

✅ **Segmentación de red mediante VLAN:**
Todos los servidores del proyecto fueron organizados dentro de la VLAN 214, utilizando la red lógica `192.168.214.x`. Esta segmentación permite separar el tráfico del proyecto y mejorar la organización de la infraestructura.

✅ **Validación de servicios desde cliente:**
Se realizaron pruebas de acceso mediante navegador y terminal, comprobando el funcionamiento del dominio, HTTPS, balanceo entre aplicaciones y acceso a la plataforma desde un equipo cliente mediante túnel SSH.

## IV. Diseño de la Infraestructura y Topología

### 4.1. Diseño Esquemático

La infraestructura fue desplegada sobre cinco servidores conectados a la VLAN 214. Cada nodo cuenta con una IP de gestión en la red `192.168.100.0/24` y una IP lógica de servicio en la red `192.168.214.0/29`. La segmentación mediante VLAN permite aislar el tráfico del proyecto y organizar los servicios de proxy, aplicaciones, base de datos, monitoreo y respaldo dentro de una red controlada.

![tabla](image-15.png)

![Topología](topologia_usfx_v2.png)

Los servidores `app1-usfx` y `app2-usfx` cumplen la misma función dentro de la arquitectura: ambos ejecutan la plataforma web de streaming educativo. Esta duplicación permite que el servidor proxy distribuya las solicitudes entre ambos nodos mediante Nginx, mejorando la disponibilidad del servicio. La diferencia visible entre ambos se muestra únicamente para fines de validación, ya que la interfaz indica qué servidor respondió a cada petición: `app1-usfx` o `app2-usfx`.

El flujo general de la plataforma es el siguiente: el usuario accede al dominio `https://streaming.usfx.local`; el DNS interno resuelve el dominio hacia el servidor `proxy-monitor`; Nginx recibe la solicitud HTTPS y la distribuye hacia `app1-usfx` o `app2-usfx`; la aplicación consulta la información académica en MariaDB; Prometheus recolecta métricas de los nodos; Grafana permite visualizarlas; y el servidor `backup-admin` realiza respaldos automáticos de la base de datos.

## 4.2. Estrategia Adoptada

La estrategia adoptada para el diseño de la infraestructura se basó en la separación de roles por servidor. Esta decisión permitió organizar los servicios de forma clara, evitando concentrar toda la plataforma en una sola máquina. De esta manera, se asignó un servidor para el acceso principal, balanceo, DNS, HTTPS y monitoreo; dos servidores para la aplicación web; un servidor para la base de datos; y un servidor independiente para respaldos automáticos.

* Estrategia de balanceo de carga y disponibilidad de la aplicación:
Se utilizó Nginx como proxy inverso y balanceador de carga. El servidor proxy-monitor recibe las solicitudes realizadas al dominio streaming.usfx.local y las distribuye entre los servidores app1-usfx y app2-usfx. Ambos servidores ejecutan la misma aplicación Node.js mediante PM2, por lo que cualquiera de los dos puede responder al usuario. Esta estrategia permite mejorar la disponibilidad del servicio y comprobar la distribución del tráfico mediante la alternancia visible entre app1-usfx y app2-usfx.

* Estrategia de DNS interno:
Se implementó BIND9 en el servidor proxy-monitor para resolver el dominio streaming.usfx.local hacia la IP 192.168.214.2. Esta estrategia permite acceder a la plataforma mediante un nombre de dominio interno, simulando el funcionamiento de un servicio institucional dentro de una red controlada.

* Estrategia de seguridad:
Se habilitó TLS/HTTPS mediante un certificado autofirmado generado para el dominio streaming.usfx.local. También se configuró la redirección forzada de HTTP hacia HTTPS, garantizando que el tráfico hacia la plataforma se realice de forma cifrada.

* Estrategia de monitoreo:
Se integraron Prometheus, Grafana y Node Exporter para supervisar el estado de los servidores. Esta estrategia permite visualizar métricas de CPU, memoria RAM, disco y estado general de los nodos, facilitando el análisis del comportamiento de la infraestructura.

* Estrategia de respaldo y recuperación:
Se configuró el servidor backup-admin para ejecutar respaldos automáticos de la base de datos mediante scripts Bash, mysqldump, compresión y tareas programadas con cron. Esta estrategia permite proteger la información académica y recuperar la base de datos en caso de fallas.

* Estrategia de detección de fallas:
Se implementó un script de health check para verificar periódicamente el estado de los nodos y servicios principales. Esta estrategia permite registrar alertas cuando un servidor o aplicación deja de responder, facilitando la administración y seguimiento de la plataforma.
# V. Guía de Implementación y Puesta en Marcha
## 5.1. Pre-requisitos

Se verificó el acceso a las cinco máquinas asignadas por el docente y se configuró la VLAN 214 sobre la interfaz ens18. Las máquinas quedaron distribuidas de la siguiente manera:
* 5 máquinas virtuales con Ubuntu Server 22.04:
- proxy-monitor: 192.168.214.2/29   ![proxy-monitor](image-16.png)
- app1-usfx: 192.168.214.3/29       ![app1](image-17.png)
- app2-usfx: 192.168.214.4/29       ![app2](image-18.png)
- db-usfx: 192.168.214.5/29         ![db-usfx](image-19.png)
- backup-admin: 192.168.214.6/29    ![backup-admin](image-20.png)

* Acceso SSH con permisos sudo en cada nodo.
* Conectividad entre los servidores dentro de la VLAN 214.
* Configuración de red 192.168.214.0/29.
* Usuario administrador para la ejecución de comandos.
* Herramientas básicas instaladas: bash, ssh, curl, nano.
* Acceso a repositorio o scripts de automatización del proyecto (Ansible).

## 5.2. Servidor server-202 / proxy-monitor
1. INSTALACIÓN DE ANSIBLE: En el servidor de control se instaló Ansible ![proxy-monitor=> inst.ansible](image-21.png)
2. Instalación y configuración de Nginx: Nginx fue instalado para funcionar como proxy inverso y balanceador de carga entre los servidores app1-usfx y app2-usfx ![alt text](image-22.png)
3. Se creó el archivo de configuración del sitio y tambien podemos ver la Configuración de certificado TLS/HTTPS: : ![archivo](image-23.png)
4. Configuración de DNS interno con BIND9: Se instaló BIND9 para resolver el dominio interno streaming.usfx.local hacia la IP del servidor proxy ![bind9](image-25.png), tambien se configuro el DNS ![DNS-config](image-26.png) y luego se creó el archivo de zona ![zona](image-29.png)
5. Instalación de Prometheus y Grafana: En el mismo servidor se instaló Prometheus para recolectar métricas y Grafana para visualizarlas ![garfana](image-30.png) y el archivo de configuración principal de Prometheus se encuentra en ![Se agregaron los servidores de la VLAN 214 como objetivos de monitoreo:](image-31.png)

## 5.3 Servidor server-203 / app1-usfx
1. stalación de Node.js, npm y PM2 ![verificacion](image-32.png)
2. Creación de la carpeta de la aplicación ![contenido dentro de la carpeta](image-33.png)
3. Configuración de la aplicación Node.js: La aplicación fue configurada para ejecutarse en el puerto 3000, conectarse a la base de datos MariaDB ubicada en 192.168.214.5 y mostrar la interfaz web de la plataforma de streaming educativo. Además, se incluyó una etiqueta visible con el hostname del servidor activo, permitiendo identificar si la petición fue atendida por app1-usfx o app2-usfx.
![parte 1](image-34.png)
4. Prueba local de la aplicación:Desde el propio servidor o desde proxy-monitor, se validó que la aplicación respondiera en el puerto 3000:![prueba](image-35.png)
## 5.3. Servidor server-204 / app2-usfx
El servidor app2-usfx cumple el rol de segundo servidor de aplicación. Este nodo ejecuta la misma plataforma de streaming educativo que app1-usfx, permitiendo que Nginx distribuya las solicitudes entre ambos servidores. Su dirección dentro de la VLAN 214 es 192.168.214.4.
## 5.4 Servidor server-205 / db-usfx
El servidor db-usfx cumple el rol de base de datos principal de la plataforma. En este nodo se instaló MariaDB y se creó la base de datos streaming_usfx, donde se almacena la información académica relacionada con carreras, materias, docentes, videos y preguntas. Su dirección dentro de la VLAN 214 es 192.168.214.5.
1. Instalación de MariaDB ![instalcion](image-36.png)
2. Configuración de acceso por red:Se configuró el parámetro bind-address para permitir conexiones desde la red de la VLAN 214 ![alt text](image-37.png)
3. Creación de base de datos y usuario: Dentro del gestor se ejecutaron comandos para crear la base de datos y el usuario de la plataforma: ![alt text](image-38.png)
## 5.5. Servidor server-206 / backup-admin
1. Instalación de herramientas de respaldo

# VI. Pruebas y Validación

## 6.1 Prueba: conexión remota desde App1 y App2 hacia MariaDB
Se verificó la conexión remota desde los servidores de aplicación app1-usfx y app2-usfx hacia el servidor db-usfx mediante el usuario usr_streaming. La prueba confirma que ambas aplicaciones pueden acceder a la base de datos streaming_usfx a través de la VLAN 214.

![app2](image.png)
![app1](image-1.png)
## 6.2 Prueba: disponibilidad de App1 y App2 desde el servidor proxy
Ambas aplicaciones responden por el puerto 3000 dentro de la VLAN 214.En los servidores app1-usfx y app2-usfx se desplegaron dos instancias de la aplicación de streaming educativo utilizando Node.js. Cada aplicación fue configurada para escuchar en el puerto 3000 mediante la dirección 0.0.0.0, permitiendo el acceso desde el servidor proxy a través de la VLAN 214. Las aplicaciones fueron gestionadas con PM2 para mantener su ejecución en segundo plano y facilitar su reinicio automático.
![app1](image-3.png)
![app2](image-2.png)
![desde proxy-monitor hicimos mabas pruebas : curl http://192.168.214.3:3000 ; curl http://192.168.214.4:3000](image-4.png)

## 6.3 prueba: server-202 / proxy-monitor: Proxy inverso y balanceador
En el servidor proxy-monitor se instaló y configuró Nginx como proxy inverso y balanceador de carga. Se definió un bloque upstream denominado streaming_apps, compuesto por los servidores app1-usfx y app2-usfx, ambos ejecutando la aplicación Node.js en el puerto 3000. El balanceo se configuró mediante la directiva least_conn, permitiendo distribuir las solicitudes hacia la instancia con menor cantidad de conexiones activas.
![sudo systemctl status nginx](image-5.png)
![Archivo /etc/nginx/sites-available/streaming-usfx](image-6.png)
![sudo nginx -t](image-7.png)
![curl http://192.168.214.2 mostrando App1 y App2](image-8.png)
## Prueba: seguridad TLS y redirección HTTP a HTTPS
Se implementó cifrado TLS en el servidor proxy-monitor mediante un certificado autofirmado generado con OpenSSL. La configuración de Nginx fue ajustada para redirigir automáticamente las solicitudes HTTP hacia HTTPS, garantizando que el tráfico de acceso a la plataforma sea cifrado. Además, se añadieron cabeceras básicas de seguridad para reforzar la protección del servicio web.
![ls -lh /etc/nginx/ssl/](image-10.png)
![Archivo /etc/nginx/sites-available/streaming-usfx con bloque 443 ssl](image-11.png)
![sudo nginx -t](image-12.png)
![curl -I http://192.168.214; curl -k http://192.168.214.](image-14.png)

| Prueba Realizada                          | Comandos Ejecutados                                                                         | Resultado Esperado                                                                | Resultado Obtenido |
| ----------------------------------------- | ------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | ------------------ |
| Prueba de disponibilidad de Base de Datos | `systemctl status mariadb` <br> `mysql -h 192.168.214.5 -u usr_streaming -p streaming_usfx` | La base de datos debe estar activa y accesible desde los servidores de aplicación | **OK**             |
| Prueba de balanceo de carga               | `curl -k https://streaming.usfx.local`                                                      | Las solicitudes deben alternar entre app1-usfx y app2-usfx                        | **OK**             |
| Prueba de redirección HTTP a HTTPS        | `curl -I http://streaming.usfx.local`                                                       | Debe devolver código 301 y redirigir a HTTPS                                      | **OK**             |
| Prueba de acceso HTTPS                    | `curl -k https://streaming.usfx.local`                                                      | La plataforma debe responder correctamente por HTTPS                              | **OK**             |
| Prueba de resolución DNS                  | `dig streaming.usfx.local @192.168.214.2`                                                   | El dominio debe resolver a la IP del proxy (192.168.214.2)                        | **OK**             |
| Prueba de conectividad de red             | `ping streaming.usfx.local`                                                                 | El host debe responder correctamente en la VLAN 214                               | **OK**             |


# VII. Conclusiones y Lecciones Aprendidas

El proyecto “Plataforma de Streaming Educativo USFX” fue implementado correctamente sobre una arquitectura distribuida utilizando la VLAN 214, integrando servicios de proxy inverso, balanceo de carga, DNS interno, servidores de aplicación, base de datos, monitoreo y respaldo. Se logró el acceso a la plataforma mediante el dominio streaming.usfx.local, validando el funcionamiento del DNS y del servidor proxy como punto de entrada del sistema.Asimismo, se comprobó el balanceo de carga entre los servidores app1-usfx y app2-usfx, garantizando la disponibilidad del servicio desde ambos nodos. También se verificó la conexión con la base de datos MariaDB y el funcionamiento de los servicios principales mediante pruebas básicas del sistema.

Finalmente, se concluye que la plataforma cumple con los objetivos planteados, integrando servicios reales de infraestructura de redes y servidores Linux dentro de un entorno académico funcional.Si se realizara nuevamente el proyecto, se mejoraría la arquitectura implementando mecanismos de alta disponibilidad más avanzados, como un sistema de failover automático en el proxy y la base de datos, para evitar puntos únicos de falla.También se consideraría la implementación de un sistema de escalamiento automático para los servidores de aplicación, permitiendo mayor capacidad de respuesta ante aumento de tráfico. Finalmente, se optimizaría la gestión de despliegue mediante herramientas de automatización más completas, reduciendo la configuración manual de los servicios y mejorando el tiempo de implementación del sistema
