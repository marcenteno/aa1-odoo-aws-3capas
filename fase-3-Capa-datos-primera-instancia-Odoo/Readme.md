# Fase 3. Capa de datos y primera instancia de Odoo

## 1. Objetivo

En esta fase he preparado la capa de datos y he desplegado la primera instancia de Odoo 19. Para ello he utilizado Amazon RDS con PostgreSQL como base de datos y Amazon EFS como almacenamiento compartido.

## 2. Creación del grupo de subredes de RDS

He creado el grupo de subredes de base de datos utilizando las dos subredes privadas de datos:

- `odoo-data-a`: `10.100.5.0/24`
- `odoo-data-b`: `10.100.6.0/24`

De esta forma, RDS puede utilizar las subredes de las dos zonas de disponibilidad.

## 3. Creación de la base de datos en Amazon RDS

He creado una instancia de Amazon RDS con las siguientes características:

| Parámetro | Configuración |
|---|---|
| Identificador | `odoo-db` |
| Motor | PostgreSQL |
| Nombre inicial de la base de datos | `odoo` |
| Usuario maestro | `odoo` |
| Clase | `db.t3.micro` |
| Puerto | `5432` |
| Acceso público | No |
| Multi-AZ | Sí |
| Grupo de seguridad | `odoo-sg-postgres` |

He utilizado el grupo de seguridad de PostgreSQL para permitir la conexión únicamente desde el grupo de seguridad de las instancias de Odoo.

El endpoint de conexión utilizado es:

```text
odoo-db.czuykkaey8tj.us-east-1.rds.amazonaws.com
```

Este endpoint es el que utilizan las instancias de Odoo para conectarse a la base de datos.

## 4. Creación del sistema de archivos EFS

He creado un sistema de archivos Amazon EFS dentro de `odoo-vpc`.

He configurado dos puntos de montaje, uno en cada subred privada de aplicación, y he asociado el grupo de seguridad `odoo-sg-efs`.

El DNS utilizado para montar el sistema de archivos es:

```text
fs-0293ded5880c13979.efs.us-east-1.amazonaws.com
```

EFS permite que las distintas instancias de Odoo utilicen un almacenamiento compartido para conservar los archivos de la aplicación.

## 5. Preparación del script de inicialización

He utilizado el script `odoo_ec2_01_inicializar.sh` para preparar la primera instancia.

En el script he configurado las variables necesarias para conectar Odoo con RDS y montar EFS:

```bash
DB_HOST="odoo-db.czuykkaey8tj.us-east-1.rds.amazonaws.com"
DB_PORT="5432"
DB_NAME="odoo"
DB_USER="odoo"
DB_PASSWORD="VALOR_CONFIGURADO_EN_AWS"
EFS_DNS="fs-0293ded5880c13979.efs.us-east-1.amazonaws.com"
ODOO_VERSION="19.0"
```

La contraseña se ha sustituido en esta documentación por un valor de ejemplo para no publicar credenciales.

## 6. Lanzamiento de la primera instancia EC2

He lanzado una instancia EC2 con estas características:

- Sistema operativo: Ubuntu Server 24.04 LTS.
- Tipo de instancia: `t3.small`.
- Subred: privada de aplicación A.
- Sin dirección IP pública.
- Grupo de seguridad: `odoo-sg-ec2`.
- Script de inicialización: `odoo_ec2_01_inicializar.sh`, configurado como User Data.

La instancia se utiliza para realizar la primera inicialización de Odoo y preparar la base de datos y el almacenamiento compartido.

## 7. Acceso a la instancia y resolución de problemas

He accedido a la instancia privada mediante SSH utilizando el Bastion Host:

```bash
ssh odoo-inicial
```

Durante la primera inicialización se produjo un error debido a que el endpoint de RDS estaba escrito incorrectamente en el script. Corregí el valor y comprobé la conectividad desde la instancia.

Para comprobar que el nombre DNS de RDS se resolvía correctamente utilicé:

```bash
getent hosts odoo-db.czuykkaey8tj.us-east-1.rds.amazonaws.com
```

También comprobé que el puerto de PostgreSQL estaba accesible:

```bash
nc -zv odoo-db.czuykkaey8tj.us-east-1.rds.amazonaws.com 5432
```

Después comprobé la conexión a la base de datos y que se podía acceder a la base `odoo`.

Como el User Data no vuelve a ejecutarse automáticamente cuando ya ha terminado su primera ejecución, completé manualmente la inicialización de Odoo sin volver a inicializar la base de datos.

## 8. Comprobaciones finales

Para comprobar el funcionamiento de la instancia utilicé los siguientes comandos:

**Comprobar los contenedores en ejecución:**

```bash
sudo docker ps
```

**Consultar los registros del contenedor de Odoo:**

```bash
sudo docker logs --tail=100 odoo19
```

**Comprobar que EFS está montado:**

```bash
df -h | grep odoo-efs
```

**Comprobar la respuesta HTTP local de Odoo:**

```bash
curl -I http://localhost
```

La aplicación respondió con una redirección HTTP hacia `/odoo`, y el contenedor permaneció en ejecución. También comprobé que EFS estaba montado correctamente.