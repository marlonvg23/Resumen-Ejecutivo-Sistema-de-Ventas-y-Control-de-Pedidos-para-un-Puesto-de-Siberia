# Resumen-Ejecutivo-Sistema-de-Ventas-y-Control-de-Pedidos-para-un-Puesto-de-Siberia
Este proyecto consiste en el desarrollo de un sistema simple de ventas y control de pedidos para un puesto de comida estilo Siberia. El propósito principal es digitalizar el proceso de toma de pedidos, facilitar el cálculo de totales y mejorar la administración de métodos de pago con el fin de optimizar las operaciones del negocio.

## Problema Identificado

Actualmente el negocio lleva el control de pedidos de manera manual. Esto genera problemas frecuentes como:

Errores en los cálculos de totales.

Pérdida o mala organización de la información.

Falta de reportes diarios o semanales.

Procesos más lentos en momentos de alta demanda.

## Solución Propuesta

Desarrollo de un mini punto de venta (POS) que permita:

Registrar pedidos de forma rápida.

Calcular totales automáticamente.

Registrar formas de pago.

Generar reportes diarios y semanales.

## Arquitectura del Sistema

Frontend: HTML, CSS y JavaScript

Backend: Java con Spring Boot

Base de Datos: MySQL

Despliegue: Local, Heroku o Render

API REST para los módulos de pedidos, totales y reportes.

# Tabla de Contenidos

Resumen Ejecutivo

Requerimientos

Instalación

Configuración

Uso

Contribución

Roadmap

Documentación Externa

# Requerimientos
## Servidores Necesarios

Servidor de Aplicación: Spring Boot con Tomcat embebido

Base de Datos: MySQL 8 o MariaDB

## Paquetes Adicionales

Spring Web

Spring Data JPA

Lombok

MySQL Connector

JUnit y Mockito

## Versión de Java

Java 17

# Instalación
## Requisitos Previos

Java 17

Git

MySQL

Un IDE como IntelliJ IDEA o VS Code

## Pasos de Instalación

Clonar el repositorio:

git clone https://github.com/tu-usuario/sistema-siberia.git
cd sistema-siberia


Instalar dependencias:

./mvnw clean install


Crear la base de datos:

CREATE DATABASE siberia_db;


Ejecutar la aplicación:

./mvnw spring-boot:run

## Ejecución de Pruebas Manuales

Pruebas recomendadas mediante Postman:

POST /api/pedidos

GET /api/pedidos

GET /api/reportes/diario

Validar:

Cálculo correcto de totales

Almacenamiento de datos en la base de datos

## Implementación en Producción
Opción Local
java -jar target/siberia.jar

#Opción Heroku

Crear la aplicación:

heroku create siberia-pos


Agregar servicio MySQL o ClearDB

Desplegar:

git push heroku main

## Opción Render o Railway

Subir el proyecto como servicio Java y agregar base de datos MySQL.

# Configuración
## Archivo principal de configuración

src/main/resources/application.properties

spring.datasource.url=jdbc:mysql://localhost:3306/siberia_db
spring.datasource.username=root
spring.datasource.password=1234
spring.jpa.hibernate.ddl-auto=update

## Otros parámetros

Variables de entorno para credenciales

Configuración de puertos

Ajustes de reportes (diarios y semanales)

# Uso
## Manual para Usuario Final

El usuario podrá:

Registrar un pedido nuevo

Seleccionar productos

Ver el total calculado automáticamente

Registrar el método de pago

Guardar la venta

La interfaz está pensada para ser clara y fácil de usar.

## Manual para Administrador

El administrador podrá:

Consultar ventas por día

Generar reportes semanales

Revisar estadísticas básicas

Administrar catálogo de productos

# Contribución
## Pasos para Colaborar

Clonar el repositorio:

git clone https://github.com/tu-usuario/sistema-siberia.git


Crear un nuevo branch:

git checkout -b feature/nueva-funcionalidad


Realizar cambios y subirlos:

git commit -m "Nueva funcionalidad agregada"
git push origin feature/nueva-funcionalidad


Crear un Pull Request desde GitHub

Esperar revisión y autorización para hacer merge

# Roadmap
Fase	Funcionalidad	Estado
1	Módulo de inventario	                      Pendiente
2	Reportes avanzados con gráficos	            Pendiente
3	Dashboard administrativo	                  Planeado
4	Aplicación móvil para toma de pedidos	      En evaluación
5	Pagos electrónicos	                        En evaluación
