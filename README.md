# AA1 Despliegue de Odoo 19 en AWS - Arquitectura de tres capas

## 1. ¿En qué consiste este proyecto?

En este proyecto he realizado el despliegue de **Odoo 19 en Amazon Web Services (AWS)** utilizando una arquitectura de tres capas.

El objetivo ha sido crear una infraestructura que permita utilizar Odoo de forma segura, que tenga una base de datos independiente y que pueda seguir funcionando aunque alguna de sus instancias tenga problemas.

He realizado todo el trabajo mediante AWS Academy, utilizando la región **Norte de Virginia (`us-east-1`)**.

El proyecto está dividido en cuatro fases. En cada una he ido creando y configurando los recursos necesarios hasta conseguir que Odoo estuviera funcionando a través de un balanceador de carga y con un sistema de escalado automático.

## 2. Arquitectura utilizada

He organizado la infraestructura en tres capas:

- **Capa de presentación:** he creado un Application Load Balancer (ALB), que recibe las peticiones y las distribuye entre las instancias de Odoo.
- **Capa de aplicación:** he desplegado Odoo 19 en instancias EC2 utilizando Docker. Estas instancias están gestionadas por un Auto Scaling Group.
- **Capa de datos:** he utilizado Amazon RDS con PostgreSQL para la base de datos y Amazon EFS para compartir los archivos entre las instancias.

Todos estos recursos están dentro de una VPC propia, con seis subredes distribuidas entre dos zonas de disponibilidad.

### Datos principales del proyecto

| Recurso | Configuración |
|---|---|
| Región | `us-east-1` |
| VPC | `odoo-vpc` |
| CIDR | `10.100.0.0/16` |
| Número de subredes | 6 |
| Base de datos | PostgreSQL |
| Identificador RDS | `odoo-db` |
| Nombre de la base de datos | `odoo` |
| Almacenamiento compartido | Amazon EFS |
| Versión de Odoo | `19.0` |
| Launch Template | `odoo-lt` |
| Target Group | `odoo-tg` |
| Load Balancer | `odoo-alb` |
| Auto Scaling Group | `odoo-asg` |

## 3. Servicios de AWS utilizados

Durante el proyecto he utilizado los siguientes servicios:

| Servicio | Para qué lo he utilizado |
|---|---|
| VPC | Crear la red privada del proyecto. |
| Subnets | Separar las diferentes capas de la infraestructura. |
| Internet Gateway | Permitir la conexión a Internet desde las subredes públicas. |
| NAT Gateway | Permitir la salida a Internet desde las subredes privadas. |
| Route Tables | Configurar las rutas de comunicación. |
| Security Groups | Controlar las conexiones permitidas entre los recursos. |
| EC2 | Crear las instancias de Odoo y el Bastion Host. |
| RDS | Alojar la base de datos PostgreSQL. |
| EFS | Compartir los archivos entre las instancias de Odoo. |
| Application Load Balancer | Repartir las peticiones entre las instancias. |
| Launch Template | Definir la configuración de las nuevas instancias. |
| Auto Scaling Group | Gestionar las instancias y permitir el escalado automático. |

## 4. Fases del proyecto

### Fase 1. Diseño y arquitectura de AWS

Primero he analizado lo que necesitaba el proyecto y he preparado el diseño de la infraestructura que iba a desplegar.

He organizado los recursos en tres capas y he planteado cómo distribuirlos entre las diferentes subredes y zonas de disponibilidad para conseguir una arquitectura segura y con alta disponibilidad.

### Fase 2. Capa de red y seguridad

En esta fase he creado la VPC `odoo-vpc`, con el bloque CIDR `10.100.0.0/16`, y he configurado las seis subredes necesarias, repartidas entre dos zonas de disponibilidad.

También he creado el Internet Gateway, el NAT Gateway, las tablas de rutas y los grupos de seguridad para controlar las comunicaciones entre los recursos.

Por último, he desplegado el Bastion Host y he comprobado que podía acceder mediante SSH.

### Fase 3. Capa de datos y primera instancia de Odoo

En esta fase he preparado la parte de datos del proyecto. Para ello he creado una base de datos PostgreSQL en Amazon RDS y un sistema de almacenamiento compartido mediante Amazon EFS.

Después he preparado el script `odoo_ec2_01_inicializar.sh` y he creado la primera instancia EC2 con Ubuntu Server 24.04 y Docker para instalar Odoo 19.

He comprobado que la instancia podía conectarse a RDS, que EFS estaba montado y que el contenedor de Odoo funcionaba correctamente.

Durante la inicialización tuve un problema con el endpoint de RDS, que corregí posteriormente y terminé la inicialización de Odoo de forma manual.

### Fase 4. Capa de presentación, Auto Scaling y alta disponibilidad

En la última fase he creado el Launch Template y el Target Group, y después he desplegado el Application Load Balancer para poder acceder a Odoo mediante su nombre DNS.

También he configurado el Auto Scaling Group con dos instancias iniciales, una capacidad mínima de dos y máxima de cuatro, y una política de escalado basada en el uso medio de CPU.

Para terminar, he realizado las pruebas de alta disponibilidad: persistencia de datos, autorreparación, escalado, failover de RDS y aislamiento de los recursos.

## 5. Acceso a Odoo y enlaces importantes

La aplicación se puede abrir mediante el DNS del Application Load Balancer:

**URL de Odoo:**

http://odoo-alb-85211825.us-east-1.elb.amazonaws.com

Otros enlaces utilizados durante el proyecto:

- [Repositorio de GitHub](https://github.com/marcenteno/aa1-odoo-aws-3capas)
- [Consola de AWS](https://console.aws.amazon.com/)

La aplicación está publicada mediante el balanceador de carga. Las instancias EC2 y la base de datos RDS se encuentran en subredes privadas.

## 6. Scripts utilizados

He utilizado dos scripts para preparar las instancias de Odoo:

**`odoo_ec2_01_inicializar.sh`**

Lo he utilizado para preparar la primera instancia. Se encarga de instalar y configurar los componentes necesarios, conectar con RDS, montar EFS e inicializar la base de datos de Odoo.

**`odoo_ec2_02_y_siguientes.sh`**

Lo he utilizado en las siguientes instancias creadas mediante Auto Scaling. Este script instala Docker, monta el EFS compartido y arranca Odoo utilizando la base de datos que ya estaba inicializada.

Los dos scripts utilizan variables de configuración como las siguientes:

```bash
DB_HOST="odoo-db.czuykkaey8tj.us-east-1.rds.amazonaws.com"
DB_PORT="5432"
DB_NAME="odoo"
DB_USER="odoo"
DB_PASSWORD="TU_CONTRASEÑA"
EFS_DNS="fs-0293ded5880c13979.efs.us-east-1.amazonaws.com"
ODOO_VERSION="19.0"
```

**Importante:** antes de ejecutar los scripts hay que configurar las credenciales correspondientes. No se deben subir contraseñas reales ni claves privadas a GitHub.

## 7. Comandos utilizados

Estos son algunos de los comandos que he utilizado durante el despliegue para acceder a las instancias y comprobar que los servicios funcionaban correctamente.

### Conexión SSH

Para conectarme al Bastion Host:

```powershell
ssh bastion
```

Para acceder a una instancia privada utilizando el Bastion Host como salto SSH:

```powershell
ssh -J bastion ubuntu@IP_PRIVADA_EC2
```

### Comprobar los contenedores Docker

```bash
sudo docker ps
```

Para consultar los registros del contenedor de Odoo:

```bash
sudo docker logs --tail=100 odoo19
```

### Comprobar el montaje de EFS

```bash
df -h | grep odoo-efs
```

### Comprobar que Odoo responde

```bash
curl -I http://localhost
```

Una respuesta HTTP `303 SEE OTHER`, con redirección hacia `/odoo`, indica que el servicio está respondiendo.

### Comprobar la conexión con RDS

```bash
nc -zv odoo-db.czuykkaey8tj.us-east-1.rds.amazonaws.com 5432
```

### Consultar los registros de inicialización

```bash
sudo tail -n 100 /var/log/cloud-init-output.log
```

## 8. Pruebas realizadas

Una vez desplegada la infraestructura, he realizado varias pruebas para comprobar que todo funcionaba correctamente:

1. **Persistencia de datos:** he instalado la aplicación Facturación, creado una factura y adjuntado el archivo `factura_demo.jpg`. Después he comprobado que los datos y el archivo seguían disponibles.
2. **Autorreparación:** he terminado manualmente una instancia del Auto Scaling Group y he comprobado que AWS creaba otra para sustituirla.
3. **Escalado:** he aumentado la capacidad deseada a tres instancias y después la he vuelto a dejar en dos.
4. **Failover de RDS:** he reiniciado la base de datos utilizando la opción de conmutación por error a la instancia standby. Odoo volvió a funcionar en aproximadamente **3 minutos**.
5. **Aislamiento:** he comprobado que las instancias EC2 y RDS no tienen IP pública y que no se puede acceder directamente a Odoo desde Internet sin pasar por el balanceador.

## 9. Resultado final

Con este proyecto he conseguido desplegar Odoo 19 en AWS utilizando una arquitectura de tres capas.

He configurado la red, la seguridad, la base de datos, el almacenamiento compartido y las instancias de aplicación. También he publicado Odoo mediante un balanceador de carga y he configurado el escalado automático.

Por último, he realizado las pruebas para comprobar que los datos se mantienen, que las instancias se pueden sustituir automáticamente y que la aplicación vuelve a funcionar después de un fallo de la base de datos.

En este repositorio he organizado todo el trabajo por fases, incluyendo los archivos de documentación, las evidencias y los scripts que he utilizado.