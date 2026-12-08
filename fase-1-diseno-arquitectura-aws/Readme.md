# Fase 1. Análisis, diseño y documentación de la arquitectura AWS

## 1. Objetivo

En esta fase he realizado el análisis y diseño inicial de la infraestructura necesaria para desplegar Odoo 19 en AWS mediante una arquitectura de tres capas.

Antes de crear los recursos, he identificado los componentes que necesitaría para separar la capa de presentación, la capa de aplicación y la capa de datos, teniendo en cuenta la seguridad, la disponibilidad y la comunicación entre los servicios.

## 2. Diseño de la arquitectura

He planteado una arquitectura distribuida en dos zonas de disponibilidad de AWS para evitar depender de una única zona.

La infraestructura se organiza en tres capas:

- **Capa de presentación:** Application Load Balancer (ALB), encargado de recibir las conexiones HTTP de los usuarios y distribuirlas entre las instancias de Odoo.
- **Capa de aplicación:** instancias EC2 donde se ejecuta Odoo 19 mediante Docker. Estas instancias estarán gestionadas por un Auto Scaling Group.
- **Capa de datos:** Amazon RDS con PostgreSQL para almacenar la información de Odoo y Amazon EFS para compartir los archivos entre las instancias.

También he previsto una instancia Bastion Host para poder acceder de forma segura mediante SSH a las instancias privadas.

## 3. Planificación de los recursos

Antes de comenzar el despliegue, he identificado los principales recursos que iba a necesitar:

- Una VPC para aislar la infraestructura.
- Subredes públicas, privadas de aplicación y privadas de datos.
- Internet Gateway y NAT Gateway para controlar la conectividad.
- Tablas de rutas y grupos de seguridad.
- Una instancia Bastion Host.
- Una base de datos PostgreSQL en Amazon RDS.
- Un sistema de archivos compartido Amazon EFS.
- Instancias EC2 para ejecutar Odoo.
- Un Application Load Balancer y un Auto Scaling Group.

## 4. Documentación

He preparado el diseño y la documentación inicial del proyecto para utilizarlo como guía durante las siguientes fases.