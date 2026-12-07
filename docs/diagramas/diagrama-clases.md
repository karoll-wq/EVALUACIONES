# Diagrama de Clases del Dominio (UML)

**Proyecto:** Plataforma de Evaluaciones en Línea (React / Firebase)  
**Arquitectura:** Monolito modular organizado por dominios (`Domain`, `Application`, `Infrastructure`, `Presentation`)  
**Referencia:** [SRS Secciones 7 y 8](../srs.md)

---

## 1. Diagrama UML de Clases

```mermaid
classDiagram
    class User {
        +string userId
        +string nombre
        +string correo
        +string rol
        +string estado
        +Timestamp createdAt
        +estaActivo() boolean
        +tieneRol(rol) boolean
    }

    class Evaluation {
        +string evaluationId
        +string ownerId
        +string titulo
        +string descripcion
        +string instrucciones
        +int duracionMin
        +Timestamp fechaApertura
        +Timestamp fechaCierre
        +float puntajeMaximo
        +string estado
        +boolean permiteRepeticion
        +int maxIntentos
        +boolean mostrarClasificacion
        +int version
        +validarParaPublicar(totalPreguntas) boolean
        +estaDisponible(fechaActual) boolean
        +publicar() void
        +cerrar() void
    }

    class Question {
        +string questionId
        +string evaluationId
        +string tipo
        +string enunciado
        +string[] opciones
        -string respuestaCorrectaPrivada
        +float puntaje
        +string origen
        +int orden
        +esCorrecta(respuesta) boolean
        +toVistaEstudiante() Object
    }

    class AIQuestionProposal {
        +string proposalId
        +string tipo
        +string enunciado
        +string[] opciones
        +string respuestaSugerida
        +float puntajeSugerido
        +string estadoRevision
        +aprobar() Question
        +descartar() void
    }

    class Assignment {
        +string assignmentId
        +string evaluationId
        +string studentId
        +string assignedBy
        +Timestamp assignedAt
        +string estado
        +estaVigente() boolean
        +revocar() void
    }

    class Attempt {
        +string attemptId
        +string evaluationId
        +string studentId
        +int numeroIntento
        +int evaluationVersion
        +Timestamp startedAt
        +Timestamp submittedAt
        +string estado
        +puedeEditarse() boolean
        +haExpirado(duracionMin, ahora) boolean
        +finalizar(motivo) void
    }

    class Answer {
        +string answerId
        +string attemptId
        +string questionId
        +string respuestaEstudiante
        +float puntajeAsignado
        +Timestamp updatedAt
        +asignarPuntaje(valor) void
    }

    class Result {
        +string resultId
        +string attemptId
        +string evaluationId
        +string studentId
        +float totalScore
        +float percentage
        +Object rankingSnapshot
        +string gradingStatus
        +Timestamp calculatedAt
        +calcularPorcentaje(puntajeMaximo) float
    }

    class ReportExport {
        +string exportId
        +string evaluationId
        +string teacherId
        +Timestamp createdAt
        +string formato
        +string estado
        +sanitizarCeldaCSV(valor) string
    }

    class AuditEvent {
        +string eventId
        +string actorId
        +string action
        +string resourceType
        +string resourceId
        +Timestamp timestamp
        +string outcome
    }

    User "1" --> "0..*" Evaluation : administra
    Evaluation "1" *-- "1..*" Question : contiene
    AIQuestionProposal ..> Question : genera al aprobar
    Evaluation "1" --> "0..*" Assignment : se asigna en
    User "1" --> "0..*" Assignment : recibe / asigna
    User "1" --> "0..*" Attempt : presenta
    Evaluation "1" --> "0..*" Attempt : registra
    Attempt "1" *-- "0..*" Answer : agrupa
    Question "1" --> "0..*" Answer : referenciada por
    Attempt "1" --> "0..1" Result : produce
    User "1" --> "0..*" ReportExport : descarga
    Evaluation "1" --> "0..*" ReportExport : origina
    User "1" --> "0..*" AuditEvent : registra
```

---

## 2. Notas de Diseño (Separación de Responsabilidades)

- **Encapsulamiento de clave de respuesta:** El atributo `-respuestaCorrectaPrivada` en `Question` se almacena exclusivamente en la colección `privateQuestions`; el método `toVistaEstudiante()` construye la proyección segura enviada al cliente React durante la evaluación.
- **Control de propuestas de IA:** `AIQuestionProposal` nunca se persiste directamente como pregunta publicada; únicamente tras la acción explícita `aprobar()` del docente se transforma en una entidad `Question` con `origen = "ia_aprobada"`.
- **Inmutabilidad del intento:** `Attempt.puedeEditarse()` retorna `true` solo mientras `estado == "en_progreso"` y `!haExpirado()`, regla reforzada tanto en `firestore.rules` como en Cloud Functions.
