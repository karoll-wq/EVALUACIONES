# Modelo Entidad-Relación (MER) y Mapeo a Cloud Firestore

**Proyecto:** Plataforma de Evaluaciones en Línea (React / Firebase)  
**Referencia:** [SRS Sección 7](../srs.md#7-modelo-de-datos-mer-y-cloud-firestore)

---

## 1. Diagrama Entidad-Relación (Conceptual)

```mermaid
erDiagram
    USER {
        string userId PK
        string nombre
        string correo UK
        string rol "admin | docente | estudiante"
        string estado "activo | suspendido | desactivado"
        timestamp createdAt
    }

    EVALUATION {
        string evaluationId PK
        string ownerId FK "Docente creador"
        string titulo
        string descripcion
        string instrucciones
        int duracionMin "Max 180 min"
        timestamp fechaApertura
        timestamp fechaCierre
        float puntajeMaximo
        string estado "borrador | publicada | cerrada | archivada"
        boolean permiteRepeticion
        int maxIntentos "1 o 2"
        boolean mostrarClasificacion
        int version "Inmutable ante intentos"
        timestamp createdAt
    }

    QUESTION {
        string questionId PK
        string evaluationId FK
        string tipo "seleccion_multiple | verdadero_falso"
        string enunciado
        json opciones "Hasta 5 opciones"
        string respuestaCorrectaPrivada "Solo servidor y docente"
        float puntaje
        string origen "manual | ia_aprobada"
        int orden
    }

    ASSIGNMENT {
        string assignmentId PK
        string evaluationId FK
        string studentId FK
        string assignedBy FK "Docente que asigna"
        timestamp assignedAt
        string estado "asignada | revocada"
    }

    ATTEMPT {
        string attemptId PK
        string evaluationId FK
        string studentId FK
        int numeroIntento "1 o 2"
        int evaluationVersion
        timestamp startedAt
        timestamp submittedAt
        string estado "en_progreso | enviado | expirado | calificado"
    }

    ANSWER {
        string answerId PK
        string attemptId FK
        string questionId FK
        string respuestaEstudiante
        float puntajeAsignado "Calculado en servidor"
        timestamp updatedAt
    }

    RESULT {
        string resultId PK
        string attemptId FK UK
        string evaluationId FK
        string studentId FK
        float totalScore
        float percentage
        json rankingSnapshot "Solo posicion propia"
        string gradingStatus "automatico | pendiente_revision | final"
        timestamp calculatedAt
    }

    REPORT_EXPORT {
        string exportId PK
        string evaluationId FK
        string teacherId FK
        timestamp createdAt
        string formato "CSV | PDF"
        string estado "generado | descargado | error"
    }

    AUDIT_EVENT {
        string eventId PK
        string actorId FK
        string action "rol_cambio | estado_cuenta | descarga_reporte | ajuste_nota | config_intentos"
        string resourceType
        string resourceId
        timestamp timestamp
        string outcome "exito | denegado | error"
    }

    USER ||--o{ EVALUATION : "crea y administra (1:N)"
    EVALUATION ||--|{ QUESTION : "contiene (1:N)"
    EVALUATION ||--o{ ASSIGNMENT : "se asigna mediante (1:N)"
    USER ||--o{ ASSIGNMENT : "recibe como estudiante (1:N)"
    USER ||--o{ ASSIGNMENT : "emite como docente (1:N)"
    USER ||--o{ ATTEMPT : "realiza como estudiante (1:N)"
    EVALUATION ||--o{ ATTEMPT : "registra (1:N)"
    ATTEMPT ||--o{ ANSWER : "almacena (1:N)"
    QUESTION ||--o{ ANSWER : "es respondida en (1:N)"
    ATTEMPT ||--o| RESULT : "produce (1:0..1)"
    USER ||--o{ REPORT_EXPORT : "descarga como docente (1:N)"
    EVALUATION ||--o{ REPORT_EXPORT : "origina (1:N)"
    USER ||--o{ AUDIT_EVENT : "ejecuta (1:N)"
```

---

## 2. Diccionario de Relaciones y Cardinalidades

| Relación | Cardinalidad | Regla de negocio / integridad |
| :--- | :---: | :--- |
| **User (Docente) — Evaluation** | `1:N` | Un docente administra únicamente evaluaciones propias o asignadas (`ownerId`, `RN-03`). |
| **Evaluation — Question** | `1:N` | Requiere mínimo 1 pregunta para publicarse (`RN-04`); versión protegida al iniciar intentos (`RN-05`). |
| **Evaluation — Assignment** | `1:N` | Una evaluación puede asignarse a múltiples estudiantes. |
| **User (Estudiante) — Assignment** | `1:N` | Solo los estudiantes asignados pueden visualizar y presentar la evaluación (`RN-06`). |
| **User (Estudiante) — Attempt** | `1:N` | 1 intento inicial + máximo 1 repetición autorizada (`RN-08`, `RN-09`, `RN-10`). |
| **Evaluation — Attempt** | `1:N` | Cada intento queda vinculado a la versión vigente de la evaluación. |
| **Attempt — Answer** | `1:N` | Respuestas editables solo mientras el intento está `en_progreso`; inmutables al cerrar (`RN-19`). |
| **Attempt — Result** | `1:0..1` | Sin resultado durante el intento (`0`); genera 1 resultado al enviarse/calificarse (`1`, `RN-11`, `RN-12`). |
| **User (Docente) — ReportExport** | `1:N` | Solo docentes autorizados pueden exportar reportes de sus evaluaciones (`RN-15`). |
| **User — AuditEvent** | `1:N` | Registro inmutable (append-only) de operaciones sensibles sin almacenar secretos (`RNF-13`). |

---

## 3. Mapeo Físico a Cloud Firestore (9 Colecciones)

| Colección Firestore | Entidad MER | Sensibilidad | Reglas de seguridad (Firestore Rules + Cloud Functions) |
| :--- | :--- | :---: | :--- |
| `users` | `User` | Media | Admin gestiona datos básicos/rol/estado. Cada usuario lee su perfil. Nunca guarda contraseñas. |
| `evaluations` | `Evaluation` | Media | Docente propietario: CRUD (edición bloqueada si ya existen intentos). Estudiante: lectura solo si está asignado. |
| `privateQuestions` | `Question` | **Crítica** | **Solo docente propietario y Cloud Functions.** Oculta `respuestaCorrectaPrivada` al estudiante. |
| `assignments` | `Assignment` | Media | Docente propietario crea/consulta; estudiante solo lee sus propias asignaciones. |
| `attempts` | `Attempt` | Alta | Inicio, cierre por tiempo y tope `numeroIntento <= maxIntentos` validados en Cloud Functions. |
| `answers` | `Answer` | Alta | Estudiante escribe solo con `attempt.estado == 'en_progreso'`; lectura para titular y docente propietario. |
| `privateResults` | `Result` | **Crítica** | **Escritura exclusiva de Cloud Functions.** Estudiante lee solo su resultado y su posición (`rankingSnapshot`). Admin denegado por defecto. |
| `reportExports` | `ReportExport` | Alta | Generación autorizada en servidor para docente propietario; sin archivos en rutas públicas. |
| `auditLogs` | `AuditEvent` | Alta | **Solo escritura desde servidor** (append-only); lectura restringida a perfiles autorizados. |
