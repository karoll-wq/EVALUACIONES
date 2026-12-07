# Prototipos de Interfaz de Usuario (UI/UX)

**Proyecto:** Plataforma de Evaluaciones en Línea (React / Firebase)  
**Herramienta de diseño:** Google Stitch  
**Enlace del proyecto en Stitch:** [Abrir proyecto en Stitch](https://stitch.google.com/projects/5547589143114240152)

> [!IMPORTANT]
> **Nota de acceso verificada:** Al probar el enlace de Stitch sin sesión activa, Google redirige a inicio de sesión (`accounts.google.com`). Para garantizar que el instructor pueda revisar el prototipo sin bloqueos:
> 1. En **Google Stitch**, abre el proyecto y habilita el enlace compartido con permiso de **lectura** (o comparte acceso con el correo del instructor).
> 2. Exporta las capturas clave desde Stitch (`.png` o `.webp`) y guárdalas dentro de [`./capturas/`](./capturas/) usando los nombres de la tabla inferior para que se rendericen directamente en GitHub.

---

## 1. Mapa de Navegación y Flujos del Prototipo

```mermaid
flowchart TD
    LOGIN["01. Inicio de Sesión / Recuperar Acceso"]

    LOGIN -->|"Rol: Admin"| ADM_DASH["02. Panel Administrador\n(Gestión de cuentas con acceso mínimo)"]
    ADM_DASH --> ADM_ACC["Crear / Invitar / Desactivar cuenta\n(sin acceso a notas)"]
    ADM_DASH --> ADM_AUD["Consulta de Auditoría autorizada"]

    LOGIN -->|"Rol: Docente"| DOC_DASH["03. Panel Docente\n(Evaluaciones propias y métricas)"]
    DOC_DASH --> DOC_EVAL["04. Editor de Evaluaciones\n(Fechas, duración, puntajes, repetición)"]
    DOC_EVAL --> DOC_PREG["05. Banco de Preguntas\n(Selección múltiple y V/F)"]
    DOC_PREG --> DOC_IA["06. Asistente IA\n(Texto educativo -> Vista previa -> Aprobar/Descartar)"]
    DOC_EVAL --> DOC_ASIG["07. Asignación a Estudiantes"]
    DOC_DASH --> DOC_RES["11. Resultados del Grupo y Exportación CSV"]

    LOGIN -->|"Rol: Estudiante"| EST_DASH["08. Panel Estudiante\n(Evaluaciones asignadas y estado)"]
    EST_DASH --> EST_TEST["09. Presentación de Evaluación\n(Temporizador y guardado progresivo)"]
    EST_TEST --> EST_CONF["Confirmación de Envío\n(Cierre inmutable en servidor)"]
    EST_CONF --> EST_RES["10. Resultados, Posición Individual e Historial\n(Hasta 2 intentos)"]
```

---

## 2. Inventario de Pantallas Clave (SRS Sección 12.3)

| # | Pantalla / Flujo | Rol | Archivo sugerido en `capturas/` | Estado |
| :-: | :--- | :---: | :--- | :---: |
| 01 | Inicio de sesión y recuperación de acceso | Todos | `01-login.png` | En Stitch *(exportar PNG)* |
| 02 | Panel de Administrador (cuentas y privacidad mínima) | Admin | `02-panel-admin.png` | En Stitch *(exportar PNG)* |
| 03 | Panel del Docente (evaluaciones propias y métricas) | Docente | `03-panel-docente.png` | En Stitch *(exportar PNG)* |
| 04 | Editor de evaluaciones (fechas, duración, puntajes, repetición) | Docente | `04-editor-evaluacion.png` | En Stitch *(exportar PNG)* |
| 05 | Banco de preguntas + generador asistido con IA (vista previa y aprobación) | Docente | `05-preguntas-ia.png` | En Stitch *(exportar PNG)* |
| 06 | Asignación de evaluaciones a estudiantes | Docente | `06-asignaciones.png` | En Stitch *(exportar PNG)* |
| 07 | Panel del Estudiante (evaluaciones asignadas) | Estudiante | `07-panel-estudiante.png` | En Stitch *(exportar PNG)* |
| 08 | Interfaz de presentación de prueba (preguntas y temporizador) | Estudiante | `08-presentacion-prueba.png` | En Stitch *(exportar PNG)* |
| 09 | Confirmación de envío, puntaje y posición individual | Estudiante | `09-resultados-estudiante.png` | En Stitch *(exportar PNG)* |
| 10 | Historial de intentos (soporte hasta 2 intentos) | Estudiante | `10-historial-intentos.png` | En Stitch *(exportar PNG)* |
| 11 | Resultados docentes y descarga de reporte CSV | Docente | `11-reportes-docente.png` | En Stitch *(exportar PNG)* |

---

## 3. Cómo adjuntar tus capturas de Stitch (2 minutos)

1. Abre tu proyecto en [Google Stitch](https://stitch.google.com/projects/5547589143114240152).
2. Exporta o captura tus pantallas principales en `.png` y guárdalas en `docs/prototipos/capturas/` con los nombres de la tabla anterior.
3. Descomenta (o agrega) las líneas de galería abajo para que GitHub muestre las imágenes automáticamente:

```markdown
<!--
### Galería de pantallas
![Inicio de sesión](./capturas/01-login.png)
![Panel docente](./capturas/03-panel-docente.png)
![Generación de preguntas IA](./capturas/05-preguntas-ia.png)
![Presentación de evaluación](./capturas/08-presentacion-prueba.png)
![Resultados e historial](./capturas/09-resultados-estudiante.png)
-->
```
