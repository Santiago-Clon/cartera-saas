# Cartera SaaS

Sistema SaaS multi-tenant para la gestión de cartera,
créditos, cobranza en ruta y control financiero.

## Objetivo

Desarrollar una plataforma que permita a múltiples empresas
administrar clientes, créditos, abonos, rutas, gastos y cierres
de caja desde una aplicación web y móvil.

## Arquitectura

- Backend: Python + FastAPI
- Base de datos: PostgreSQL
- ORM: SQLAlchemy
- Migraciones: Alembic
- Aplicación web: HTML, CSS y JavaScript
- Aplicación móvil: Flutter (planificado)
- Infraestructura: Docker y Docker Compose
- Autenticación: JWT

## Características principales

- Arquitectura SaaS multi-tenant.
- Aislamiento de información por empresa.
- Identificadores UUID v4.
- Gestión de clientes y créditos.
- Registro auditable de abonos.
- Gestión de rutas y cobranza.
- Control de gastos y cierres de caja.
- Aplicación móvil Offline-First.
- Sincronización de operaciones con el servidor.

## Estado del proyecto

Fase 1: Preparación del entorno y cimentación técnica.

## Reglas de integridad

- No eliminar físicamente movimientos financieros.
- Mantener trazabilidad de las operaciones.
- Validar la pertenencia de los registros a cada empresa.
- Utilizar transacciones para operaciones financieras.