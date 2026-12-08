# Fase 4. Capa de presentación, balanceo de carga y alta disponibilidad

## 1. Objetivo

En esta fase he configurado la capa de presentación para publicar Odoo mediante un balanceador de carga y permitir que el servicio funcione con varias instancias.

También he configurado Auto Scaling para que AWS pueda mantener el número de instancias deseado, sustituir las que fallen y aumentar o reducir la capacidad según la carga.

## 2. Creación de la plantilla de lanzamiento

He creado la plantilla de lanzamiento `odoo-lt`, que sirve como modelo para crear las nuevas instancias EC2 del Auto Scaling Group.

La plantilla tiene esta configuración:

- Sistema operativo: Ubuntu Server 24.04 LTS.
- Tipo de instancia: `t3.small`.
- Par de claves: `vockey-odoo`.
- Grupo de seguridad: `odoo-sg-ec2`.
- Sin asignación de IP pública.
- User Data: script `odoo_ec2_02_y_siguientes.sh`.

En el script he configurado los mismos datos de conexión a RDS y EFS que en la primera instancia.

Este segundo script prepara las nuevas instancias para utilizar la base de datos y el almacenamiento compartido ya inicializados. No vuelve a crear ni inicializar la base de datos.

## 3. Creación del Target Group

He creado el grupo de destino `odoo-tg` para que el balanceador pueda comprobar el estado de las instancias y enviarles las peticiones.

La configuración utilizada es:

| Parámetro | Configuración |
|---|---|
| Nombre | `odoo-tg` |
| Tipo de destino | Instancias |
| Protocolo | HTTP |
| Puerto | `80` |
| VPC | `odoo-vpc` |
| Protocolo del health check | HTTP |
| Ruta del health check | `/web/login` |
| Códigos correctos | `200-399` |

El health check permite comprobar que Odoo responde correctamente antes de considerar una instancia disponible para recibir tráfico.

## 4. Creación del Application Load Balancer

He creado el balanceador de carga `odoo-alb` con las siguientes características:

- Esquema: Internet-facing.
- Tipo: Application Load Balancer.
- VPC: `odoo-vpc`.
- Subredes: `odoo-public-a` y `odoo-public-b`.
- Grupo de seguridad: `odoo-sg-alb`.
- Listener: HTTP, puerto `80`.
- Acción: reenviar las peticiones al Target Group `odoo-tg`.

El balanceador recibe las conexiones de los usuarios y las distribuye entre las instancias disponibles del grupo de destino.

El DNS utilizado para acceder a Odoo es:

```text
http://odoo-alb-85211825.us-east-1.elb.amazonaws.com
```

## 5. Creación del Auto Scaling Group

He creado el grupo de Auto Scaling `odoo-asg` utilizando la plantilla `odoo-lt`.

Lo he configurado con las dos subredes privadas de aplicación:

- `odoo-app-a`: `10.100.3.0/24`.
- `odoo-app-b`: `10.100.4.0/24`.

También lo he asociado al Target Group `odoo-tg` y he activado las comprobaciones de estado de EC2 y ELB.

La capacidad del grupo se ha configurado de esta manera:

| Parámetro | Valor |
|---|---:|
| Capacidad mínima | 2 |
| Capacidad deseada | 2 |
| Capacidad máxima | 4 |
| Periodo de gracia | 600 segundos |
| Política de escalado | Seguimiento de objetivo |
| CPU media objetivo | 50 % |
| Preparación de instancia | 600 segundos |

Con esta configuración, el grupo mantiene dos instancias como capacidad deseada y puede aumentar hasta cuatro si la carga lo necesita.

## 6. Retirada de la primera instancia de Odoo

Una vez que las dos nuevas instancias del Auto Scaling Group estuvieron disponibles, elegí terminar la primera instancia `odoo-inicial` en lugar de registrarla también en el Target Group.

De esta forma, las dos instancias creadas por el Auto Scaling Group pasan a encargarse del servicio y AWS puede sustituirlas automáticamente si alguna deja de funcionar.

La base de datos RDS y el almacenamiento EFS se mantienen, por lo que la información compartida no depende de la instancia EC2 que se termine.

## 7. Acceso a Odoo mediante el balanceador

He accedido a Odoo utilizando el DNS del Application Load Balancer:

```text
http://odoo-alb-85211825.us-east-1.elb.amazonaws.com
```

Desde esta dirección he podido acceder a la aplicación a través del balanceador, sin conectarme directamente a las instancias privadas.

## 8. Pruebas de alta disponibilidad

### 8.1. Persistencia de datos

He instalado la aplicación Facturación en Odoo y he creado una factura de prueba.

También he adjuntado el archivo `factura_demo.jpg` para comprobar que los datos y archivos se conservan en el almacenamiento compartido.

Después he vuelto a cargar la página para comprobar que la factura y su adjunto seguían disponibles.

### 8.2. Autorreparación

He terminado manualmente una de las instancias que pertenecían al Auto Scaling Group.

Después he comprobado que el grupo detectaba la pérdida de una instancia y lanzaba otra para recuperar la capacidad deseada.

### 8.3. Escalado

He aumentado la capacidad deseada del Auto Scaling Group de dos a tres instancias para comprobar que podía crear una instancia adicional.

Una vez realizada la comprobación, he vuelto a establecer la capacidad deseada en dos.

### 8.4. Failover de RDS

He realizado un reinicio de la instancia `odoo-db` utilizando la opción de conmutación por error (*Reboot with failover*).

Después he comprobado que Odoo volvía a funcionar tras el cambio a la instancia standby.

El tiempo aproximado que tardó en recuperarse el servicio fue de **3 minutos**.

### 8.5. Aislamiento

He comprobado que las instancias EC2 de Odoo no tienen dirección IP pública y que la base de datos RDS tiene desactivado el acceso público.

También he intentado acceder directamente a una de las direcciones IP privadas de las instancias desde el navegador de mi equipo. La conexión terminó en tiempo de espera, por lo que no fue posible acceder directamente a Odoo.

El acceso externo a la aplicación se realiza mediante el Application Load Balancer.

## 9. Resultado final

Con esta fase he terminado de configurar la arquitectura de tres capas de Odoo 19 en AWS.

La aplicación está publicada mediante un Application Load Balancer, utiliza dos instancias gestionadas por Auto Scaling y comparte la información mediante RDS y EFS.

También he realizado las pruebas de persistencia, autorreparación, escalado, failover de RDS y aislamiento para comprobar el comportamiento de la infraestructura.