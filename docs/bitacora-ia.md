# Bitácora de Uso Responsable de Inteligencia Artificial

**Proyecto:** Plataforma de Evaluaciones en Línea (React / Firebase)  
**Propósito:** Documentar de forma transparente las herramientas de IA, prompts principales y validaciones humanas realizadas durante el ciclo de vida del proyecto (requisito evaluable en la rúbrica ADSO — 5 puntos).

---

## Principios aplicados
1. **Comprensión y autoría:** Toda especificación, diagrama o código generado con apoyo de IA es revisado, comprendido y ajustado manualmente antes de integrarlo al repositorio.
2. **Privacidad:** Nunca se suministran contraseñas, claves API ni datos personales reales de usuarios a herramientas de IA.
3. **Verificación técnica:** Los requisitos, reglas de seguridad y código se contrastan contra la documentación oficial de React, Firebase y la normativa aplicable (Ley 1581 de 2012).

---

## Registro de uso de IA por fase

| Fecha | Semana / Fase | Herramienta | Objetivo | Prompt principal (resumen) | Validación y ajustes realizados |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 2026-11-30 | Semana 1 — Análisis | ChatGPT / Asistente IA | Estructurar borrador inicial del SRS | *"Elaborar SRS formal para Plataforma de Evaluaciones en Línea en React y Firebase con enfoque en seguridad, roles y generación asistida de preguntas con IA."* | Se verificaron roles, límites iniciales, principio de mínimo privilegio del administrador y referencias APA 7. |
| 2026-12-06 | Semana 1 — Diseño | Google Stitch | Prototipo de alta fidelidad de interfaces | Diseño de pantallas para roles Administrador, Docente y Estudiante (evaluaciones, preguntas IA, presentación y resultados). | Se revisó coherencia de flujos respecto a los RF y la responsividad móvil; publicado en [Stitch](https://stitch.google.com/projects/5547589143114240152). |
| 2026-12-07 | Semana 1 — Modelado y Repo | Antigravity (Gemini) | Alinear SRS a 4 semanas, crear diagramas MER/UML, Backlog y verificar prototipo | *"Alinear el SRS al cronograma de 4 semanas, diseñar MER, Casos de Uso, Diagrama de Clases, Product/Sprint Backlog y mapa de navegación del prototipo."* | Se revisaron cardinalidades (`1:N`, `1:0..1`), separación de `privateQuestions`/`privateResults`, endpoints Cloud Functions, alcance MVP y requisito de acceso/capturas del prototipo Stitch. |
| *Pendiente* | Semana 2 — Backend | *Por registrar* | Reglas Firestore y Cloud Functions HTTP | *Documentar prompts usados para API REST, calificación automática y pruebas en Emulator.* | *Verificar pruebas con Firebase Emulator Suite y Postman.* |
| *Pendiente* | Semana 3 — Frontend | *Por registrar* | Componentes React y conexión Firebase | *Documentar prompts usados para vistas por dominio y temporizador.* | *Probar flujos por rol y responsividad.* |
| *Pendiente* | Semana 4 — Pruebas y Despliegue | *Por registrar* | Casos de prueba y despliegue Hosting | *Documentar prompts de pruebas `T-01`–`T-12` y corrección de errores.* | *Validar ejecución real de pruebas antes de sustentación.* |
