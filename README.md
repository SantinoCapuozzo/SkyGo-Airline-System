# SkyGo-Airline-System

Airline management system developed in C# and SQL Server. Reservations, flights, payments and maintenance modules.

## SkyGo

Sistema de gestión aeronáutica desarrollado en C# y SQL Server, diseñado para centralizar procesos operativos, comerciales y técnicos de una aerolínea.

## Descripción

SkyGo surge como respuesta a la necesidad de modernizar tareas que habitualmente se realizan de forma manual o mediante herramientas aisladas. El sistema integra en una única plataforma la gestión de reservas, administración de vuelos y mantenimiento de aeronaves.

Su implementación permite:

- Reducir errores operativos y administrativos.
- Mejorar la trazabilidad de la información.
- Agilizar procesos internos.
- Facilitar la toma de decisiones.
- Optimizar la atención al cliente.

## Funcionalidades principales

### Gestión de reservas

- Registro de pasajeros.
- Búsqueda de vuelos por origen, destino y clase.
- Visualización de disponibilidad.
- Generación de reservas.
- Procesamiento de pagos.
- Confirmación de operaciones.
- Cancelación de reservas.
- Liberación automática de asientos.

### Gestión de mantenimiento

- Registro de fallas técnicas.
- Clasificación de prioridades.
- Diagnóstico de reportes.
- Cambio de estado de aeronaves.
- Solicitud de repuestos.
- Asignación de personal técnico.
- Registro de reparaciones realizadas.

## Roles del sistema

- **Operador:** administra reservas, pasajeros y pagos.
- **Técnico:** reporta fallas detectadas en aeronaves.
- **Jefe de mantenimiento:** evalúa reportes y coordina acciones.
- **Mecánico:** ejecuta reparaciones y registra resultados.

## Tecnologías utilizadas

- C#
- .NET
- Windows Forms
- SQL Server
- Visual Studio

## Arquitectura del proyecto

Desarrollado bajo arquitectura en capas:

- **BE (Business Entities)**
- **BLL (Business Logic Layer)**
- **DAL (Data Access Layer)**
- **Servicios**
- **UI (User Interface)**

## Patrones de diseño implementados

### Singleton

Utilizado en el módulo de login para asegurar una única instancia encargada de la sesión del usuario.

### Observer

Aplicado al sistema multiidioma, permitiendo actualizar automáticamente la interfaz al cambiar el idioma.

### Composite

Implementado en la administración de perfiles y permisos, permitiendo estructuras jerárquicas de roles y accesos.

## Base de datos

Microsoft SQL Server utilizado para gestionar:

- Usuarios
- Pasajeros
- Vuelos
- Reservas
- Pagos
- Aeronaves
- Reportes técnicos
- Repuestos

## Instalación

### Requisitos previos

- Microsoft SQL Server instalado.
- SQL Server Management Studio (recomendado).
- .NET Framework correspondiente.
- Permisos de administrador en Windows.

### Consideraciones importantes

- Instalar el sistema en una ubicación con permisos de lectura y escritura.
- Si la base de datos está configurada en una unidad específica, instalar el sistema en otra unidad sin permisos puede generar errores.
- Se recomienda ejecutar el instalador como administrador.

## Contenido del repositorio

- Código fuente completo.
- Scripts de base de datos.
- Instalador.
- Documentación funcional y técnica.
- Recursos adicionales.

## Objetivo del proyecto

Aplicar conocimientos de análisis de sistemas, programación orientada a objetos, bases de datos y patrones de diseño en una solución empresarial integral.

## Autor

Santino Capuozzo
