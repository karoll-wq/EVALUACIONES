# Plataforma de Evaluaciones en Línea

Aplicación web orientada a la creación, asignación, presentación, calificación automática y consulta de evaluaciones académicas, incorporando **generación asistida de preguntas con IA** (con revisión docente obligatoria) y control estricto de privacidad por roles.

- **Proyecto:** N.º 9 — Plataforma de Evaluaciones en Línea *(Proyecto ADSO — 4 semanas)*
- **Stack tecnológico:** React (JavaScript/JSX, CSS) + Firebase (Authentication, Cloud Firestore, Cloud Functions HTTP/REST, Hosting)
- **Arquitectura:** Monolito modular organizado por dominios
- **Prototipo UI (Stitch):** [Ver proyecto en Google Stitch](https://stitch.google.com/projects/5547589143114240152)
- **Licencia prevista:** Propietaria gratuita de uso (*freeware*), código cerrado

---

## Módulos principales
1. **Evaluaciones:** Creación en borrador, configuración de fechas, duración, puntajes, política de repetición y publicación.
2. **Preguntas + IA asistida:** Preguntas de selección múltiple y verdadero/falso (manuales o propuestas por IA desde contenido educativo, siempre revisadas y aprobadas por el docente).
3. **Intentos y presentación:** Control de ventanas de disponibilidad, temporizador, guardado progresivo, cierre confiable en servidor y máximo 2 intentos (1 inicial + 1 repetición autorizada).
4. **Calificación, resultados y reportes:** Calificación automática en servidor, puntaje y posición individual privada, historial íntegro y descarga de reportes CSV para docentes autorizados.

---

## Documentación del proyecto (`docs/`)

| Documento | Descripción |
| :--- | :--- |
| **[SRS Maestro (`docs/srs.md`)](./docs/srs.md)** | Especificación completa (v1.1): problema, usuarios, `RF`/`RNF`/`RN`, historias de usuario, arquitectura, diseño de API REST (Cloud Functions), seguridad, plan de pruebas y cronograma de 4 semanas. |
| **[Product Backlog y Sprint Backlog (`docs/backlog.md`)](./docs/backlog.md)** | Backlog priorizado (`PB-01`–`PB-22`) y plan de tareas por Sprint (Semanas 1 a 4) con Definition of Done. |
| **[Modelo Entidad-Relación y Firestore](./docs/diagramas/modelo-entidad-relacion.md)** | Diagrama ER (Mermaid), cardinalidades y mapeo físico a las 9 colecciones de Cloud Firestore. |
| **[Diagrama de Casos de Uso (UML)](./docs/diagramas/casos-de-uso.md)** | Diagrama UML por actor (Administrador, Docente, Estudiante) y especificación de casos de uso. |
| **[Diagrama de Clases (UML)](./docs/diagramas/diagrama-clases.md)** | Diagrama UML del dominio con atributos, métodos clave y reglas de encapsulamiento. |
| **[Prototipos UI (Stitch)](./docs/prototipos/README.md)** | Enlace oficial al prototipo de alta fidelidad en Stitch e inventario de pantallas. |
| **[Bitácora de uso de IA](./docs/bitacora-ia.md)** | Registro transparente de herramientas de IA, prompts principales y validaciones humanas. |
| **[Entregables oficiales](./docs/entregables/README.md)** | Carpeta reservada para la versión final exportada en PDF / APA 7. |

---

## Estructura del repositorio

```text
EVALUACIONES/
├── README.md                                  # Portada e índice del proyecto
├── .gitignore                                 # Reglas para React, Firebase, secretos y Office
├── docs/                                      # Documentación técnica (Semana 1 y actualización continua)
│   ├── srs.md                                 # Fuente única de verdad del SRS
│   ├── backlog.md                             # Product Backlog (PB-01..PB-22) y Sprint Backlog (4 semanas)
│   ├── bitacora-ia.md                         # Registro de prompts y uso responsable de IA
│   ├── diagramas/
│   │   ├── modelo-entidad-relacion.md         # MER + mapeo a Cloud Firestore
│   │   ├── casos-de-uso.md                    # UML Casos de Uso
│   │   └── diagrama-clases.md                 # UML Clases del Dominio
│   ├── prototipos/
│   │   └── README.md                          # Enlace a Stitch y capturas
│   └── entregables/
│       └── README.md                          # Exportación oficial PDF / APA 7
├── frontend/                                  # (Semana 3) Aplicación React por dominios
└── functions/                                 # (Semana 2) Cloud Functions HTTP/REST + firestore.rules
```

---

## Plan de desarrollo (4 Semanas)

| Semana | Sprint | Enfoque | Estado |
| :-: | :-: | :--- | :---: |
| **1** | Sprint 1 | Análisis y diseño (SRS, UML, MER, Backlog, Prototipo Stitch, Bitácora IA) | En curso |
| **2** | Sprint 2 | Backend y base de datos (Firebase Auth, Firestore Rules, Cloud Functions API REST, Postman) | Pendiente |
| **3** | Sprint 3 | Frontend React e integración completa por roles | Pendiente |
| **4** | Sprint 4 | Pruebas (`T-01`–`T-12`), correcciones, despliegue en Firebase Hosting y sustentación | Pendiente |
