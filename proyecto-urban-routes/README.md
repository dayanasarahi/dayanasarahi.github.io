
# Urban Routes | Automatización de pruebas

**Proyecto de QA Engineering - TripleTen | Sprint 9**

**Autora:** Dayana Aldás

## Descripción del proyecto

Urban Routes es una aplicación web que permite solicitar servicios de transporte, seleccionar tarifas, configurar métodos de pago y personalizar los servicios asociados al viaje.

En este proyecto desarrollé una suite de pruebas automatizadas para validar el flujo de solicitud de un taxi, desde el establecimiento de la ruta hasta la visualización de la información del conductor.

## Objetivo

Verificar el cumplimiento de los requisitos funcionales de la aplicación mediante pruebas automatizadas, aplicando buenas prácticas de programación, organización del código y validación de resultados.

## Herramientas y tecnologías

- Python
- Selenium WebDriver
- Pytest
- PyCharm
- Google Chrome
- Chrome DevTools
- Git y GitHub

## Metodología

Para el desarrollo del proyecto apliqué:

- Análisis de requisitos funcionales.
- Identificación de escenarios de prueba.
- Automatización de interacciones con elementos web.
- Patrón de diseño Page Object Model (POM).
- Localización de elementos mediante selectores.
- Esperas explícitas con WebDriverWait.
- Validación de resultados mediante assertions.
- Ejecución y depuración de pruebas automatizadas.

## Escenarios automatizados

| ID | Escenario de prueba | Resultado final |
| --- | --- | --- |
| TC-01 | Establecer las direcciones de origen y destino | PASSED |
| TC-02 | Seleccionar la tarifa Comfort | PASSED |
| TC-03 | Agregar y verificar el número de teléfono | PASSED |
| TC-04 | Agregar una tarjeta de crédito | PASSED |
| TC-05 | Escribir un mensaje para el conductor | PASSED |
| TC-06 | Solicitar manta y pañuelos | PASSED |
| TC-07 | Agregar dos helados | PASSED |
| TC-08 | Verificar el modal de búsqueda de taxi | PASSED |
| TC-09 | Verificar la información del conductor | PASSED |

## Resultados obtenidos

En la ejecución final de la suite automatizada se obtuvieron los siguientes resultados:

| Indicador | Resultado |
| --- | --- |
| Total de pruebas ejecutadas | 9 |
| Pruebas aprobadas | 9 |
| Pruebas fallidas | 0 |
| Porcentaje de aprobación | 100 % |
| Tiempo de ejecución | 166,63 segundos |

Resultado de Pytest:

`9 passed in 166.63s (0:02:46)`

Código de salida: 0.

## Organización del código

El proyecto utiliza el patrón Page Object Model (POM), separando la lógica de interacción con la aplicación, los datos de prueba y los escenarios automatizados.

Esta organización facilita la lectura, el mantenimiento y la reutilización del código.

## Competencias desarrolladas

- Automatización de pruebas funcionales.
- Programación orientada a testing.
- Identificación y localización de elementos web.
- Manejo de elementos dinámicos.
- Validación de flujos de usuario.
- Depuración y resolución de problemas.
- Organización y mantenimiento de código.
- Interpretación de resultados de pruebas.

## Conclusiones

El desarrollo de este proyecto me permitió fortalecer mis conocimientos en automatización de pruebas y comprender la importancia de estructurar el código de manera organizada y reutilizable.

La ejecución final de las nueve pruebas permitió verificar el cumplimiento de los escenarios funcionales evaluados.

Este proyecto representa la aplicación práctica de mis conocimientos en QA Engineering, programación y resolución de problemas.

## Repositorio del proyecto

[Consultar código fuente en GitHub](https://github.com/dayanasarahi/qa-project-Urban-Routes-es)

---

[Volver al portafolio principal](../README.md)
