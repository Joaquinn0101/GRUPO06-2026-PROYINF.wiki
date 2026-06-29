## 1. Revisión de la Escala de Story Points

Durante el Hito 2, el equipo adoptó la Secuencia de Fibonacci (1, 2, 3, 5, 8) para estimar las HUs, priorizando la complejidad y el riesgo técnico sobre las horas cronológicas.  En base a la experiencia acumulada en el desarrollo del MVP (específicamente la HU10), el equipo ha decidido expandir la escala a (1, 2, 3, 5, 8, 13). La justificación de este cambio radica en que el equipo ahora comprende de manera más profunda el esfuerzo real que conllevan las integraciones con servicios de terceros y el manejo de excepciones en la plataforma, haciendo necesario un valor superior (13) para aquellas tareas con extrema incertidumbre técnica.

## 2. Análisis de Precisión: HUs Implementadas

Para las HUs que sí fueron integradas en los hitos posteriores, el análisis de la estimación original es el siguiente:

* HU 10 - Oferta de Simulación Personalizada (Estimación original: 8 SP):
 
     Análisis: La estimación fue correcta.

     Justificación: Se le asignó el puntaje máximo de la escala original debido a la alta complejidad de diseñar el algoritmo dinámico y conectar el frontend con el backend en tiempo real. El registro de trabajo confirma esta alta complejidad, ya que requirió el mayor esfuerzo conjunto del equipo (lógica core, integración y frontend), consolidándose como el núcleo del MVP.

* HU 7 - Panel de Administración (Estimación original: 3 SP):

    Análisis: La estimación fue correcta.

    Justificación: Se estimó con baja complejidad (3 SP) al estar centrada en controles de acceso, roles y consultas a la base de datos. Durante el desarrollo, estas tareas resultaron ser predecibles y directas, coincidiendo con el esfuerzo proyectado inicialmente.

## 3. Re-estimación mediante Planning Poker: HUs No Implementadas

* HU 08 - Validación de Identidad (Original: 5 SP | Nueva estimación: 8 SP):

    Análisis: Difiere de la estimación original, aumentando su valor.

    Justificación: Inicialmente se estimó con complejidad media (5 SP) para conectar con el portal institucional. Sin embargo, tras el análisis de arquitectura (ATAM) realizado en el Hito 4, se descubrió que el control de acceso no puede depender del frontend, requiriendo validaciones estrictas de sesión y roles directamente en el servidor ante cada petición (CA3). Esta capa extra de seguridad incrementa considerablemente la complejidad.

* HU 09 - Notificación Omnicanal de Vencimiento (Original: 5 SP | Nueva estimación: 5 SP):

    Análisis: Se mantiene la estimación.

    Justificación: La configuración de tareas programadas (cron jobs) y la integración con las APIs de mensajería (WhatsApp y Mail) sigue representando un esfuerzo técnico medio y bien documentado. El equipo ya domina la creación de endpoints, por lo que la incertidumbre no ha variado.

* HU 11 - Captura y Extracción Digital de Datos (Original: 8 SP | Nueva estimación: 13 SP):

    Análisis: Difiere de la estimación original, aumentando al nuevo tope de la escala (13 SP).

    Justificación: En el Hito 2 se le dio el puntaje máximo por la integración de APIs de visión. Hoy, tras haber programado la HU10, el equipo sabe que procesar imágenes borrosas, autocompletar formularios y manejar las caídas de un servicio OCR externo es significativamente más complejo e incierto que la lógica interna del simulador. Por ende, se le asigna el nuevo valor de 13 SP para reflejar ese riesgo técnico desproporcionado.

## Tabla

| ID | Historia de Usuario | SP (Hito 2) | SP (Nuevo) | Justificación Técnica Actualizada |
| :--- | :--- | :---: | :---: | :--- |
| **HU10** | Oferta de Simulación Personalizada y Probabilidad de Aprobación | 8 | **8** | **Estimación correcta (Implementada).** Alta complejidad confirmada en la práctica por el desarrollo del algoritmo dinámico central del MVP. |
| **HU11** | Captura y Extracción Digital de Datos | 8 | **13** | **Aumenta (No implementada).** Riesgo técnico extremo al requerir procesamiento de imágenes borrosas y manejo de fallos con una API OCR externa. |
| **HU08** | Validación de Identidad | 5 | **8** | **Aumenta (No implementada).** Mayor complejidad descubierta tras análisis ATAM, requiriendo validación estricta de seguridad y sesión directamente en el backend. |
| **HU09** | Notificación Omnicanal de Vencimiento | 5 | **5** | **Se mantiene (No implementada).** Esfuerzo medio y predecible para la configuración de procesos automatizados (cron jobs) y APIs de mensajería. |
| **HU07** | Panel de Administración y Revisión de Documentos | 3 | **3** | **Estimación correcta (Implementada).** Baja complejidad confirmada en el desarrollo, centrada principalmente en vistas, control de acceso y base de datos. |