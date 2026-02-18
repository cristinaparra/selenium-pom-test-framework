# Proyecto de Automatización de Pruebas Web | Python + Selenium

## Resumen del Proyecto

Este proyecto automatiza 9 escenarios end-to-end para una aplicación web utilizando Python y Selenium WebDriver.  
Valida flujos críticos de usuario e identifica defectos funcionales mediante pruebas automatizadas estructuradas.

## Resultados de Ejecución

- Total de escenarios automatizados: 9
- Pruebas aprobadas: 7
- Pruebas fallidas: 2 (defectos funcionales identificados)

Las pruebas fallidas corresponden a bugs reales detectados durante la ejecución y documentados con su respectivo análisis.

## Aspectos Técnicos Destacados

- Sincronización explícita implementada con `WebDriverWait`
- Uso de localizadores robustos para mayor estabilidad
- Implementación de reintentos para manejar elementos dinámicos y animaciones
- Assertions bien estructuradas para validación precisa
- Arquitectura de pruebas limpia y legible
- Documentación completa en `README.md`, incluyendo análisis de bugs

## Modelo Actual de Ejecución

Actualmente cada prueba:

1. Abre el navegador
2. Configura la ruta
3. Selecciona la tarifa Comfort

Este enfoque garantiza independencia entre pruebas, aunque incrementa el tiempo total de ejecución.

## Propuesta de Optimización

Para mejorar la eficiencia, las pruebas pueden encadenarse utilizando configuración compartida:

- Utilizar `setup_class()` para inicializar el navegador una sola vez
- Mantener el estado de la sesión entre pruebas relacionadas
- Cerrar el navegador en `teardown_class()`

### Beneficios

- Reducción significativa del tiempo de ejecución
- Mejor simulación del flujo real del usuario
- Menor consumo de recursos del sistema
- Mayor eficiencia general

## Mejora de Arquitectura (Refinamiento POM)

Para fortalecer la modularidad y mantenibilidad, el proyecto puede estructurarse de la siguiente forma:

```
helpers.py   → funciones auxiliares (ej. retrieve_phone_code)
pages.py     → localizadores y acciones de página
main.py      → ejecución de pruebas
```

Esta estructura permite:

- Separación clara de responsabilidades
- Mayor escalabilidad
- Arquitectura más profesional
- Código más limpio y mantenible

## Conclusión

- Se implementaron todos los escenarios solicitados.
- Se identificaron defectos funcionales reales.
- El proyecto demuestra comprensión sólida de Selenium y automatización de pruebas.
- El código sigue buenas prácticas de testing y principios de diseño estructurado.
