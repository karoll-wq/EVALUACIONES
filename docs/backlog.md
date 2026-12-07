# Product Backlog y Sprint Backlog (4 Semanas)

**Proyecto:** 9. Plataforma de Evaluaciones en Línea *(Proyecto ADSO — React / Firebase)*  
**Metodología:** Scrum simplificado — 4 Sprints (1 semana por Sprint)  
**Documento base:** [SRS Maestro (`docs/srs.md`)](./srs.md)  
**Última actualización:** 7 de diciembre de 2026

---

## 1. Product Backlog (`PB-01` a `PB-22`)

| ID | Ítem del Product Backlog | Módulo / Dominio | HU / Requisitos | Prioridad | Sprint | Estado |
| :-: | :--- | :--- | :--- | :---: | :---: | :---: |
| **PB-18** | Diseñar y validar prototipo de interfaces de alta fidelidad (Stitch) | Presentación / UX | RF-02.1, RNF-01, RNF-02 | Alta | Sprint 1 | En revisión |
| **PB-02** | Definir modelo conceptual (MER), UML y separación de colecciones privadas Firestore | Datos / Arquitectura | RF-10.4, RNF-06, RNF-08 | Alta | Sprint 1 | Completado |
| **PB-22** | Estructurar repositorio GitHub, SRS v1.1, bitácora IA, `.gitignore` y licencia | Gestión / Docs | RNF-14 | Alta | Sprint 1 | Completado |
| **PB-01** | Configurar proyecto React (Vite), Firebase (Auth, Firestore, Functions, Emulator) | Infraestructura | RNF-08, RNF-11 | Alta | Sprint 2 | Pendiente |
| **PB-03** | Implementar autenticación (login, logout y recuperación con Firebase Auth) | `authentication` | RF-01.1–01.3 | Alta | Sprint 2 | Pendiente |
| **PB-04** | Implementar roles (`admin`, `docente`, `estudiante`), Custom Claims y `firestore.rules` | `users` / Seguridad | RF-01.7–01.8, RF-02, RF-10.1 | Alta | Sprint 2 | Pendiente |
| **PB-05** | Implementar endpoints y lógica del panel de administración con acceso mínimo | `users` | HU-01, HU-12 / RF-01.4–01.6 | Alta | Sprint 2 | Pendiente |
| **PB-06** | Implementar CRUD y ciclo de vida de evaluaciones (borrador, publicada, cerrada) | `evaluations` | HU-02 / RF-03 | Alta | Sprint 2 | Pendiente |
| **PB-07** | Implementar banco y editor de preguntas (`privateQuestions` con claves ocultas) | `questions` | RF-04.1–04.3, RF-10.4 | Alta | Sprint 2 | Pendiente |
| **PB-09** | Implementar asignaciones de evaluaciones a estudiantes | `assignments` | HU-04 / RF-05 | Alta | Sprint 2 | Pendiente |
| **PB-10** | Implementar presentación de evaluación con preguntas seguras sin claves | `attempts` | HU-05 / RF-06.1–06.2 | Alta | Sprint 3 | Pendiente |
| **PB-11** | Implementar guardado progresivo y envío inmutable de respuestas | `attempts` | HU-05 / RF-06.3–06.4, RF-06.6 | Alta | Sprint 3 | Pendiente |
| **PB-12** | Implementar temporizador en UI y cierre confiable validado en servidor | `attempts` | HU-05 / RF-06.5, RF-06.7–06.8 | Alta | Sprint 3 | Pendiente |
| **PB-13** | Implementar política de repetición (máx. 2 intentos) e historial íntegro | `attempts` | HU-08, HU-09 / RF-07 | Alta | Sprint 3 | Pendiente |
| **PB-14** | Implementar calificación automática de preguntas objetivas en Cloud Functions | `results` | RF-08.1–08.3 | Alta | Sprint 3 | Pendiente |
| **PB-15** | Implementar vista de puntaje, posición individual privada y resultados docentes | `results` | HU-06, HU-10 / RF-08.5–08.8 | Alta | Sprint 3 | Pendiente |
| **PB-08** | Integrar generación de preguntas con IA desde servidor y flujo de revisión/aprobación | `ai-question-generation` | HU-03, HU-11 / RF-04.4–04.8 | Media/Alta | Sprint 3–4 | Pendiente |
| **PB-16** | Implementar consulta y descarga de reportes CSV sanitizados para docentes | `reports` | HU-07 / RF-09 | Alta | Sprint 4 | Pendiente |
| **PB-17** | Implementar auditoría inmutable (`auditLogs`) de operaciones sensibles | `audit` | RF-10.5–10.8, RNF-13 | Alta | Sprint 4 | Pendiente |
| **PB-19** | Ejecutar pruebas funcionales, de seguridad, privacidad y reglas (`T-01`–`T-11`) | Calidad / QA | Plan de pruebas | Alta | Sprint 4 | Pendiente |
| **PB-20** | Realizar pruebas de responsividad, accesibilidad WCAG 2.2 AA y rendimiento (`T-12`) | Calidad / QA | RNF-02, RNF-04, RNF-09 | Media | Sprint 4 | Pendiente |
| **PB-21** | Desplegar MVP en Firebase Hosting + Cloud Functions y preparar sustentación | Despliegue | Criterios globales | Alta | Sprint 4 | Pendiente |

---

## 2. Sprint Backlog por Semana

### Sprint 1 — Semana 1: Análisis y Diseño *(25 pts rúbrica: Requisitos/HU + Arquitectura/BD)*
**Objetivo:** Cerrar el análisis, requisitos, backlog, modelado de datos/UML y prototipo validado en el repositorio GitHub.

- [x] Identificar el problema, objetivos, alcance MVP y perfiles de usuario (`Administrador`, `Docente`, `Estudiante`) → [docs/srs.md](./srs.md)
- [x] Especificar requisitos funcionales (`RF-01`–`RF-10`), no funcionales (`RNF-01`–`RNF-15`) y reglas de negocio (`RN-01`–`RN-20`) → [docs/srs.md](./srs.md)
- [x] Elaborar las 12 Historias de Usuario (`HU-01`–`HU-12`) con criterios de aceptación y Product Backlog (`PB-01`–`PB-22`) → [docs/backlog.md](./backlog.md)
- [x] Diseñar Modelo Entidad-Relación (MER) y mapeo físico a 9 colecciones de Cloud Firestore → [docs/diagramas/modelo-entidad-relacion.md](./diagramas/modelo-entidad-relacion.md)
- [x] Diseñar Diagrama de Casos de Uso (UML) y Diagrama de Clases del Dominio (UML) → [docs/diagramas/](./diagramas/)
- [x] Diseñar contratos de API REST en Cloud Functions HTTP → [docs/srs.md#82-diseño-de-api-rest-cloud-functions](./srs.md)
- [x] Iniciar bitácora de uso responsable de IA → [docs/bitacora-ia.md](./bitacora-ia.md)
- [x] Configurar repositorio GitHub (`main`, `develop`, tag `v1.0-sprint-01`, `.gitignore`)
- [ ] Verificar permisos públicos y adjuntar capturas exportadas del prototipo Stitch → [docs/prototipos/README.md](./prototipos/README.md)
- [ ] Completar nombre del aprendiz e instructor en el encabezado del SRS

**Definition of Done (DoD) Sprint 1:** SRS completo, Backlog trazable, MER + UML en Mermaid, prototipo navegable/evidenciado y repositorio actualizado en GitHub.

---

### Sprint 2 — Semana 2: Backend y Base de Datos *(15 pts rúbrica)*
**Objetivo:** Construir el backend confiable en Firebase (Auth, Firestore, `firestore.rules` y API REST en Cloud Functions) y validar endpoints con Postman.

- [ ] Inicializar `functions/` y configuración Firebase + Firebase Emulator Suite (`PB-01`)
- [ ] Configurar Firebase Authentication y Custom Claims por rol (`PB-03`, `PB-04`)
- [ ] Implementar `firestore.rules` con denegación por defecto y aislamiento de `privateQuestions` / `privateResults` (`PB-04`)
- [ ] Implementar endpoints REST de usuarios (`POST /api/v1/users`, `PATCH /api/v1/users/:userId/status`) (`PB-05`)
- [ ] Implementar CRUD de evaluaciones, preguntas privadas y asignaciones + publicación (`POST /api/v1/evaluations/:id/publish`) (`PB-06`, `PB-07`, `PB-09`)
- [ ] Documentar y probar colección de endpoints en Postman

**DoD Sprint 2:** Reglas Firestore probadas en Emulator Suite y endpoints base funcionando con autenticación y control de roles.

---

### Sprint 3 — Semana 3: Frontend e Integración *(30 pts rúbrica: Frontend + Integración)*
**Objetivo:** Desarrollar la interfaz responsive en React organizada por dominios e integrarla con Firebase y Cloud Functions.

- [ ] Inicializar `frontend/` con React + Vite y arquitectura modular por dominios (`PB-01`)
- [ ] Construir pantallas de login, recuperación y paneles diferenciados por rol (`PB-03`, `PB-04`, `PB-05`)
- [ ] Construir editor de evaluaciones, editor de preguntas manuales y vista de asignaciones (`PB-06`, `PB-07`, `PB-09`)
- [ ] Construir flujo de presentación de prueba: inicio validado en servidor, guardado progresivo, temporizador y cierre automático (`PB-10`, `PB-11`, `PB-12`)
- [ ] Implementar política de repetición (máx. 2 intentos), calificación automática, posición individual e historial (`PB-13`, `PB-14`, `PB-15`)
- [ ] Integrar flujo de generación de preguntas con IA + vista previa editable y aprobación obligatoria (`PB-08`)

**DoD Sprint 3:** Aplicación integrada de extremo a extremo cubriendo los 4 módulos core + IA asistida.

---

### Sprint 4 — Semana 4: Pruebas, Despliegue y Sustentación *(30 pts rúbrica: Pruebas + IA + Sustentación)*
**Objetivo:** Completar reportes CSV y auditoría, ejecutar el plan de pruebas completo, desplegar el MVP y sustentar en vivo.

- [ ] Implementar exportación de reportes CSV sanitizados y bitácora `auditLogs` (`PB-16`, `PB-17`)
- [ ] Ejecutar casos de prueba funcionales y de seguridad `T-01` a `T-11` (`PB-19`)
- [ ] Validar responsividad, accesibilidad WCAG 2.2 AA y tiempos de carga ≤ 3s (`T-12`, `PB-20`)
- [ ] Desplegar frontend en Firebase Hosting y funciones en producción (`PB-21`)
- [ ] Cerrar [docs/bitacora-ia.md](./bitacora-ia.md) con los prompts de las 4 semanas y preparar sustentación con demostración en vivo

**DoD Sprint 4:** MVP desplegado y accesible, pruebas documentadas sin fallos críticos y repositorio final etiquetado (`v1.0-mvp`).
