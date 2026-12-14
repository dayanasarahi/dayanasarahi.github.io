
# SQL y análisis de logs | Backend Testing

**Proyecto de QA Engineering - TripleTen | Sprint 7**

**Autora:** Dayana Aldás

## Descripción del proyecto

En este proyecto trabajé con registros de servidores y bases de datos para recuperar información, identificar errores y analizar el comportamiento de un sistema.

Utilicé comandos de terminal Linux y consultas SQL como herramientas de apoyo al aseguramiento de calidad de software, fortaleciendo mis habilidades de investigación y análisis de datos.

## Objetivos

- Identificar errores registrados en el servidor.
- Filtrar información mediante comandos de terminal.
- Recuperar información de bases de datos mediante SQL.
- Analizar resultados y detectar posibles inconsistencias.
- Documentar hallazgos técnicos.

## Herramientas utilizadas

- SQL.
- PostgreSQL.
- Linux.
- Terminal de comandos.
- Registros del servidor (logs).

## 1. Análisis de logs

Realicé ejercicios de búsqueda, filtrado e interpretación de registros del servidor para identificar solicitudes y respuestas relacionadas con errores del sistema.

### Actividades realizadas

- Búsqueda de información en archivos de logs.
- Filtrado de registros según criterios específicos.
- Identificación de códigos de estado HTTP.
- Análisis de errores HTTP 400 y 500.
- Filtrado de registros por fechas.
- Conteo de registros que cumplen determinadas condiciones.
- Documentación de hallazgos.

### Códigos HTTP analizados

| Código | Descripción |
| --- | --- |
| 400 | Solicitud incorrecta (Bad Request) |
| 500 | Error interno del servidor (Internal Server Error) |

## 2. Consultas SQL

Utilicé consultas SQL para recuperar, organizar y analizar información almacenada en bases de datos relacionales.

### Conocimientos aplicados

- Selección de registros.
- Filtrado de información.
- Ordenamiento de resultados.
- Aplicación de condiciones de búsqueda.
- Funciones de agregación.
- Análisis e interpretación de datos.

### Ejemplos ilustrativos de consultas

Selección y filtrado de registros:

```sql
SELECT *
FROM orders
WHERE status = 'completed';
```

Conteo de registros agrupados por estado:

```sql
SELECT status, COUNT(*) AS total
FROM orders
GROUP BY status;
```

Estos ejemplos ilustran operaciones SQL aplicables
al testing y no corresponden necesariamente a las
tablas originales del proyecto.

## 3. Aplicación de SQL y logs en QA

El análisis de bases de datos y registros del servidor permite complementar las pruebas funcionales mediante:

- Investigación de defectos.
- Validación de información almacenada.
- Identificación de inconsistencias.
- Análisis de respuestas del servidor.
- Verificación del comportamiento del backend.
- Obtención de información para documentar defectos.

## Resultados

Durante el desarrollo del proyecto realicé ejercicios
de recuperación, filtrado y análisis de información,
incluyendo la identificación de errores HTTP 400 y 500.

Estas actividades me permitieron comprender la
importancia de los registros del servidor y las
bases de datos en la investigación de problemas
de software.

## Competencias desarrolladas

- SQL.
- Análisis de bases de datos.
- Interpretación de logs.
- Manejo de terminal Linux.
- Investigación de errores.
- Backend Testing.
- Pensamiento analítico.
- Resolución de problemas.
- Interpretación de resultados.
- Documentación técnica.

## Conclusiones

Este proyecto me permitió comprender la importancia
del análisis de datos y registros del servidor dentro
del proceso de aseguramiento de calidad de software.

Mi formación como Ingeniera Química y mi experiencia
en análisis de resultados facilitaron la aplicación
de un enfoque sistemático para interpretar información,
identificar desviaciones e investigar problemas técnicos.

Los conocimientos adquiridos complementan mis habilidades
en pruebas funcionales, API Testing y automatización.

---

[Volver al portafolio principal](../README.md)
