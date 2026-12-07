# Diagrama de Casos de Uso (UML)

**Proyecto:** Plataforma de Evaluaciones en Línea (React / Firebase)  
**Referencia:** [SRS Secciones 2, 3 y 6](../srs.md)

---

## 1. Diagrama UML de Casos de Uso

```mermaid
flowchart LR
    ADMIN["Administrador"]
    DOCENTE["Docente"]
    ESTUDIANTE["Estudiante"]
    IA(("Servicio de IA\n(Cloud Function)"))

    subgraph SISTEMA["Sistema: Plataforma de Evaluaciones en Línea"]
        UC01(["UC-01: Autenticarse y recuperar acceso"])

        subgraph MOD_ADMIN["Gestión de Cuentas y Auditoría"]
            UC02(["UC-02: Crear / invitar y gestionar cuentas"])
            UC03(["UC-03: Activar / suspender / desactivar cuenta"])
            UC04(["UC-04: Consultar auditoría autorizada"])
        end

        subgraph MOD_DOCENTE["Evaluaciones, Preguntas, IA y Reportes"]
            UC05(["UC-05: Crear, editar y publicar evaluación"])
            UC06(["UC-06: Gestionar preguntas manuales"])
            UC07(["UC-07: Generar propuestas de preguntas con IA"])
            UC08(["UC-08: Revisar, editar y aprobar preguntas IA"])
            UC09(["UC-09: Asignar evaluación a estudiantes"])
            UC10(["UC-10: Configurar política de repetición"])
            UC11(["UC-11: Consultar intentos y resultados del grupo"])
            UC12(["UC-12: Descargar reporte CSV"])
        end

        subgraph MOD_ESTUDIANTE["Presentación, Intentos y Resultados"]
            UC13(["UC-13: Consultar evaluaciones asignadas"])
            UC14(["UC-14: Presentar y enviar evaluación"])
            UC15(["UC-15: Calificar intento automáticamente"])
            UC16(["UC-16: Consultar puntaje y posición individual"])
            UC17(["UC-17: Consultar historial de intentos"])
        end
    end

    ADMIN --> UC01
    ADMIN --> UC02
    ADMIN --> UC03
    ADMIN --> UC04

    DOCENTE --> UC01
    DOCENTE --> UC05
    DOCENTE --> UC06
    DOCENTE --> UC07
    DOCENTE --> UC09
    DOCENTE --> UC10
    DOCENTE --> UC11
    DOCENTE --> UC12

    ESTUDIANTE --> UC01
    ESTUDIANTE --> UC13
    ESTUDIANTE --> UC14
    ESTUDIANTE --> UC16
    ESTUDIANTE --> UC17

    UC07 -. "<<include>>" .-> UC08
    UC07 --> IA
    UC14 -. "<<include>>" .-> UC15
```

---

## 2. Especificación Resumida de Casos de Uso

| ID | Caso de uso | Actor principal | Precondición clave | Historias / RF asociados |
| :-: | :--- | :--- | :--- | :--- |
| **UC-01** | Autenticarse y recuperar acceso | Todos | Cuenta activa en Firebase Auth | `RF-01.1`–`RF-01.3` |
| **UC-02** | Crear / invitar y gestionar cuentas | Administrador | Rol `admin` validado en servidor | `HU-01` / `RF-01.4`–`RF-01.7` |
| **UC-03** | Activar / suspender / desactivar cuenta | Administrador | Rol `admin`; conserva historial | `HU-12` / `RF-01.6`, `RF-10.5` |
| **UC-04** | Consultar auditoría autorizada | Administrador | Permiso explícito de auditoría | `RF-10.8` |
| **UC-05** | Crear, editar y publicar evaluación | Docente | Rol `docente`; mín. 1 pregunta al publicar | `HU-02` / `RF-03` |
| **UC-06** | Gestionar preguntas manuales | Docente | Evaluación propia en borrador | `RF-04.1`–`RF-04.3` |
| **UC-07** | Generar propuestas de preguntas con IA | Docente | Texto educativo sin datos personales | `HU-03` / `RF-04.4`–`RF-04.6` |
| **UC-08** | Revisar, editar y aprobar preguntas IA | Docente | Propuestas generadas en vista previa | `HU-11` / `RF-04.7`–`RF-04.8` |
| **UC-09** | Asignar evaluación a estudiantes | Docente | Evaluación propia creada | `HU-04` / `RF-05` |
| **UC-10** | Configurar política de repetición | Docente | Evaluación propia (máx. 2 intentos) | `HU-09` / `RF-07.6`–`RF-07.8` |
| **UC-11** | Consultar intentos y resultados del grupo | Docente | Propiedad verificada (`ownerId`) | `HU-10` / `RF-07.4`, `RF-09.1` |
| **UC-12** | Descargar reporte CSV | Docente | Propiedad verificada; genera auditoría | `HU-07` / `RF-09.3`–`RF-09.8` |
| **UC-13** | Consultar evaluaciones asignadas | Estudiante | Rol `estudiante` con asignaciones | `RF-05.4`–`RF-05.5` |
| **UC-14** | Presentar y enviar evaluación | Estudiante | Asignada, vigente e intentos < máximo | `HU-05` / `RF-06` |
| **UC-15** | Calificar intento automáticamente | Sistema (Cloud Function) | Intento enviado o tiempo expirado | `RF-08.1`–`RF-08.3` |
| **UC-16** | Consultar puntaje y posición individual | Estudiante | Resultado publicado en `privateResults` | `HU-06` / `RF-08.5`–`RF-08.7` |
| **UC-17** | Consultar historial de intentos | Estudiante | Al menos un intento registrado | `HU-08` / `RF-07.5`, `RF-08.8` |
