# Fase 2. Capa de red y seguridad

## 1. Objetivo

En esta fase he creado la infraestructura de red sobre la que se desplegarán todos los recursos del proyecto. También he configurado las reglas de comunicación y seguridad para separar las distintas capas de la arquitectura.

## 2. Creación de la VPC

He creado la VPC `odoo-vpc` en la región de Virginia (`us-east-1`), asignándole el bloque IPv4:

- **CIDR:** `10.100.0.0/16`

También he activado las siguientes opciones:
- Resolución DNS.
- Nombres de host DNS.

Estas opciones permiten que los recursos de la VPC puedan utilizar nombres DNS para comunicarse.

## 3. Creación de las subredes

He creado seis subredes distribuidas entre dos zonas de disponibilidad:

- Dos subredes públicas.
- Dos subredes privadas de aplicación.
- Dos subredes privadas de datos.

Las subredes privadas de aplicación utilizan los siguientes rangos:

- `odoo-app-a`: `10.100.3.0/24`
- `odoo-app-b`: `10.100.4.0/24`

Las subredes privadas de datos utilizan:

- `odoo-data-a`: `10.100.5.0/24`
- `odoo-data-b`: `10.100.6.0/24`

En las subredes públicas he habilitado la asignación automática de direcciones IPv4 públicas.

## 4. Internet Gateway y NAT Gateway

He creado el Internet Gateway y lo he asociado a `odoo-vpc` para permitir la comunicación de las subredes públicas con Internet.

También he creado un NAT Gateway en una de las subredes públicas y le he asociado una Elastic IP. De esta forma, las instancias de las subredes privadas de aplicación pueden acceder al exterior para descargar actualizaciones y paquetes sin necesitar una dirección IP pública.

## 5. Tablas de rutas

He configurado las tablas de rutas para controlar la salida de cada tipo de subred:

- **Tabla pública:** ruta local de la VPC y ruta `0.0.0.0/0` hacia el Internet Gateway.
- **Tabla de aplicación:** ruta local y ruta `0.0.0.0/0` hacia el NAT Gateway.
- **Tabla de datos:** únicamente mantiene la ruta local de la VPC.

Después he asociado cada tabla de rutas a las subredes correspondientes.

## 6. Grupos de seguridad

He creado los grupos de seguridad necesarios para controlar la comunicación entre las distintas capas.

La comunicación se ha organizado de forma encadenada, permitiendo únicamente el tráfico necesario entre los recursos. Entre ellos se encuentran los grupos destinados al ALB, las instancias EC2, RDS, EFS y Bastion Host.

## 7. Bastion Host y conexión SSH

He desplegado una instancia Bastion Host en una subred pública para poder acceder a las instancias privadas sin asignarles una dirección IP pública.

He configurado la conexión SSH desde mi equipo utilizando un archivo de configuración situado en:

`C:\Users\Portatil\.ssh\config`

La configuración utiliza un salto SSH mediante el Bastion Host para acceder a la instancia privada.

Para conectarme a la instancia de Odoo he utilizado:

```bash
ssh odoo-inicial
```

De esta forma, la conexión pasa primero por el Bastion Host y después llega a la instancia privada.

## 8. Resultado y comprobaciones

He comprobado la configuración de la VPC, las subredes, las asociaciones de las tablas de rutas y las reglas de entrada de los grupos de seguridad. También he verificado que podía conectarme por SSH al Bastion Host y acceder desde él a la instancia privada.