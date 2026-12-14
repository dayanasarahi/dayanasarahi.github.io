
# Urban Scooter | Proyecto integral de QA Engineering

**Proyecto final - TripleTen**

**Autora:** Dayana Aldás

## Descripción del proyecto

Urban Scooter es una plataforma de alquiler de scooters que permite a los usuarios realizar pedidos y a los repartidores gestionar su entrega mediante aplicaciones web, móviles y servicios backend.

En este proyecto realicé pruebas de software en diferentes componentes del sistema, desde el análisis de requisitos hasta la ejecución de pruebas y documentación de defectos.

## Objetivos

- Verificar el cumplimiento de los requisitos funcionales.
- Validar los principales flujos de usuario.
- Identificar y documentar defectos.
- Evaluar el comportamiento de la aplicación ante escenarios positivos y negativos.
- Validar la comunicación con los servicios backend.

## Herramientas utilizadas

- Jira
- Postman
- Chrome DevTools
- Android Studio
- Microsoft Excel
- API REST
- JSON

## Técnicas de diseño de pruebas

- Análisis de requisitos.
- Clases de equivalencia.
- Análisis de valores límite.
- Tablas de decisión.
- Mapas mentales.
- Checklists.
- Casos de prueba positivos y negativos.

## 1. Web Testing

Evaluación funcional de la aplicación web de Urban Scooter.

### Escenarios evaluados

- Creación de pedidos.
- Seguimiento del estado de los pedidos.
- Validación de campos de entrada.
- Verificación de mensajes de error.
- Gestión del estado de los pedidos.
- Validación de pedidos atrasados.
- Comprobación del contador de tiempo de alquiler.

### Entregables

- Mapa mental.
- Checklist de pruebas.
- Casos de prueba.
- Informes de defectos.
- Evidencias de ejecución.

## 2. Mobile Testing

Evaluación de la aplicación móvil utilizada por los repartidores para gestionar los pedidos.

### Escenarios evaluados

- Gestión de pedidos.
- Notificaciones.
- Comportamiento de la aplicación ante la pérdida de conexión a Internet.
- Mensajes de alerta.
- Validación de elementos de interfaz.

### Defectos identificados

| ID | Descripción del hallazgo |
| --- | --- |
| MOB-01 | La aplicación permite continuar determinadas acciones sin conexión a Internet. |
| MOB-02 | El botón de una alerta muestra el texto "OK" en lugar de "Aceptar", establecido en los requisitos. |

Adicionalmente, se evaluó la recepción de notificaciones previas a la entrega. Este escenario presentó limitaciones relacionadas con la configuración de permisos, por lo que requiere una validación adicional.

## 3. API Testing

Validación de servicios backend mediante solicitudes HTTP utilizando Postman.

### Funcionalidades evaluadas

- Creación de cuentas de repartidores.
- Validación de usuarios duplicados.
- Validación de datos obligatorios.
- Creación de pedidos.
- Consulta de pedidos mediante número de seguimiento.
- Aceptación de pedidos.
- Finalización de pedidos.
- Cancelación de pedidos.

### Validaciones realizadas

- Códigos de estado HTTP.
- Estructura de respuestas JSON.
- Datos obligatorios.
- Respuestas ante solicitudes incorrectas.
- Estados de los pedidos.
- Manejo de errores.

### Códigos HTTP evaluados

| Código | Descripción |
| --- | --- |
| 200 | Solicitud procesada correctamente |
| 201 | Recurso creado |
| 400 | Solicitud incorrecta |
| 404 | Recurso no encontrado |
| 409 | Conflicto |
| 500 | Error interno del servidor |

## Gestión de defectos

Los defectos identificados fueron documentados considerando:

- Título del defecto.
- Precondiciones.
- Pasos para reproducir.
- Resultado esperado.
- Resultado actual.
- Severidad.
- Entorno de pruebas.
- Evidencias.

## Competencias desarrolladas

- Análisis e interpretación de requisitos.
- Diseño y ejecución de pruebas funcionales.
- Testing de aplicaciones web y móviles.
- Validación de servicios API REST.
- Identificación y documentación de defectos.
- Análisis del comportamiento de sistemas.
- Trazabilidad de pruebas.
- Pensamiento analítico y resolución de problemas.

## Conclusiones

Este proyecto me permitió integrar los conocimientos adquiridos durante mi formación en QA Engineering y aplicarlos a la evaluación de diferentes componentes de un sistema de software.

La ejecución de pruebas funcionales, móviles y de API me permitió identificar desviaciones respecto a los requisitos, analizar el comportamiento de la aplicación y documentar los resultados de manera estructurada.

Mi experiencia profesional en control de calidad y validación de procesos complementó el desarrollo del proyecto, aportando una metodología de trabajo sistemática, analítica y orientada a la calidad.

---

[Volver al portafolio principal](../README.md)
