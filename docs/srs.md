# ESPECIFICACIÓN DE REQUISITOS DE SOFTWARE (SRS)
## PLATAFORMA DE EVALUACIONES EN LÍNEA

**Proyecto:** Plataforma de Evaluaciones en Línea  
**Versión:** 1.1 — Alineado al cronograma de 4 semanas y alcance MVP  
**Tecnologías:** React (JavaScript/JSX, CSS) y Firebase (Authentication, Cloud Firestore, Cloud Functions HTTP/REST, Hosting)  
**Arquitectura:** Monolito modular organizado por dominios  
**Repositorio oficial (GitHub):** https://github.com/karoll-wq/EVALUACIONES.git  
**Mockups / Prototipo oficial (Stitch):** https://stitch.google.com/projects/5547589143114240152  
**Autor(a):** Karoll Nikol Coronado Bermeo  
**Institución:** SENA — Análisis y Desarrollo de Software (ADSO)  
**Instructor(a):** Javier Humberto Pinto
**Fecha:** 7 Diciembre de 2026

---

## Control del documento

| Campo | Valor |
| :--- | :--- |
| **Nombre del proyecto** | Plataforma de Evaluaciones en Línea |
| **Documento** | Especificación de Requisitos de Software (SRS) |
| **Versión** | 1.1 — Consolidado para repositorio del proyecto completo |
| **Estado** | En validación — Semana 1 (Sprint 1: Análisis y diseño) |
| **Tecnologías** | React, JavaScript/JSX, CSS, Firebase (Auth, Firestore, Cloud Functions, Hosting) |
| **Arquitectura** | Monolito modular organizado por dominios |
| **Licencia prevista** | Propietaria gratuita de uso (freeware), código cerrado |
| **Repositorio (GitHub)** | [https://github.com/karoll-wq/EVALUACIONES.git](https://github.com/karoll-wq/EVALUACIONES.git) |
| **Mockups / Prototipo UI (Stitch)** | [https://stitch.google.com/projects/5547589143114240152](https://stitch.google.com/projects/5547589143114240152) |

---

## Tabla de contenidos

1. [Introducción](#1-introducción)
2. [Descripción general y usuarios](#2-descripción-general-y-usuarios)
3. [Requisitos funcionales (RF)](#3-requisitos-funcionales-rf)
4. [Requisitos no funcionales (RNF)](#4-requisitos-no-funcionales-rnf)
5. [Reglas de negocio (RN)](#5-reglas-de-negocio-rn)
6. [Historias de usuario y Product Backlog (HU)](#6-historias-de-usuario-y-product-backlog-hu)
7. [Modelo de datos (MER y Cloud Firestore)](#7-modelo-de-datos-mer-y-cloud-firestore)
8. [Arquitectura de software y API REST (Cloud Functions)](#8-arquitectura-de-software-y-api-rest-cloud-functions)
9. [Seguridad y protección de datos personales](#9-seguridad-y-protección-de-datos-personales)
10. [Licencia y propiedad intelectual](#10-licencia-y-propiedad-intelectual)
11. [Límites y restricciones](#11-límites-y-restricciones)
12. [Interfaces externas y prototipo](#12-interfaces-externas-y-prototipo)
13. [Plan de trabajo — Cronograma de 4 semanas (4 Sprints)](#13-plan-de-trabajo--cronograma-de-4-semanas-4-sprints)
14. [Criterios de aceptación global](#14-criterios-de-aceptación-global)
15. [Plan de pruebas](#15-plan-de-pruebas)
16. [Implementación, control de versiones y operación](#16-implementación-control-de-versiones-y-operación)
17. [Decisiones de alcance MVP y pendientes de validación](#17-decisiones-de-alcance-mvp-y-pendientes-de-validación)
18. [Referencias (APA 7)](#18-referencias-apa-7)

---

## 1. Introducción

### 1.1 Propósito
Establecer los requisitos funcionales, no funcionales, reglas de negocio, historias de usuario, modelo de datos, arquitectura, diseño de API REST, medidas de seguridad y criterios de aceptación de la **Plataforma de Evaluaciones en Línea**, sirviendo como fuente única de verdad durante las 4 semanas de análisis, diseño, desarrollo, pruebas y despliegue del Producto Mínimo Viable (MVP).

### 1.2 Planteamiento del problema
En entornos académicos, la creación, distribución, aplicación y calificación manual de cuestionarios presenta cuatro problemáticas críticas:
1. **Sobrecarga operativa docente:** Diseñar, aplicar y calificar evaluaciones manualmente consume tiempo excesivo y aumenta errores de conteo o transcripción.
2. **Falta de trazabilidad y control confiable de intentos:** Sin validación en servidor, resulta difícil controlar ventanas de disponibilidad, temporizadores, versiones de evaluaciones y políticas de repetición conservando el historial previo.
3. **Producción repetitiva de preguntas:** Elaborar bancos de reactivos desde material de estudio demanda esfuerzo constante; integrar IA sin revisión humana introduce riesgos de errores conceptuales o publicación indebida.
4. **Riesgos de seguridad y privacidad de datos académicos:** Exponer respuestas correctas en el navegador, publicar listados abiertos de calificaciones o otorgar al administrador acceso irrestricto a notas individuales vulnera el principio de mínimo privilegio y la Ley 1581 de 2012 (Colombia).

### 1.3 Alcance del MVP (4 semanas)
La plataforma permitirá a docentes crear cuestionarios, gestionar preguntas (manuales y generadas con IA bajo revisión obligatoria), asignar evaluaciones, controlar intentos, calificar automáticamente preguntas objetivas y consultar/descargar resultados en CSV. Los estudiantes podrán presentar evaluaciones asignadas y consultar su propio puntaje, posición individual (si está habilitada) e historial de intentos.

**Acotamiento explícito para el MVP de 1 mes:**
- **Incluido en el MVP:** Institución única; roles de Administrador, Docente y Estudiante; preguntas de selección múltiple y verdadero/falso; generación asistida con IA (vista previa + aprobación docente); calificación automática en servidor; máximo 2 intentos (1 inicial + 1 repetición autorizada); exportación de reportes en CSV; auditoría básica de eventos sensibles; despliegue en Firebase Hosting.
- **Fuera del alcance del MVP (Fase 2 / evolución futura):** Multiinstitución, módulo avanzado de grupos académicos, exportación PDF, preguntas abiertas con calificación manual, pagos, matrículas, asistencia o videoconferencias.

### 1.4 Objetivos
- **Objetivo general:** Desarrollar y desplegar una plataforma web de evaluaciones en línea con React y Firebase que automatice la gestión de cuestionarios, intentos y calificación, incorporando generación asistida de preguntas con IA y controles de privacidad por rol.
- **Objetivos específicos:**
  1. Digitalizar la creación, asignación y presentación controlada de evaluaciones en línea.
  2. Automatizar la calificación de preguntas objetivas en servidor conservando un historial verificable de intentos.
  3. Integrar generación asistida de preguntas con IA a partir de texto educativo con revisión docente obligatoria.
  4. Garantizar privacidad y control de acceso por rol mediante Firebase Authentication, Firestore Security Rules y Cloud Functions.
  5. Habilitar consulta de resultados y descarga segura de reportes CSV para docentes autorizados.

### 1.5 Convenciones
- `RF`: Requisito Funcional | `RNF`: Requisito No Funcional | `RN`: Regla de Negocio | `HU`: Historia de Usuario | `CA`: Criterio de Aceptación | `UC`: Caso de Uso | `T`: Caso de Prueba | `P`: Pendiente de validación.

---

## 2. Descripción general y usuarios

### 2.1 Perspectiva del producto
Aplicación web responsiva desarrollada con **React** en el frontend y **Firebase** como backend administrado. Las operaciones sensibles (calificación automática, inicio/cierre de intentos, cálculo de posición, consumo del proveedor de IA, generación de reportes CSV y registro de auditoría) se ejecutan en **Cloud Functions (API REST HTTP)** para impedir manipulaciones desde el cliente.

### 2.2 Módulos principales
1. **Autenticación, usuarios y roles** (`authentication`, `users`).
2. **Evaluaciones y asignaciones** (`evaluations`, `assignments`) — *Módulo Core*.
3. **Preguntas y generación asistida con IA** (`questions`, `ai-question-generation`) — *Módulo Core + IA*.
4. **Presentación e intentos** (`attempts`) — *Módulo Core*.
5. **Calificación automática, resultados y reportes** (`results`, `reports`, `audit`) — *Módulo Core*.

### 2.3 Perfiles de usuario

| Perfil | Responsabilidades principales | Restricciones de seguridad y privacidad |
| :--- | :--- | :--- |
| **Administrador** | Crear/invitar cuentas, consultar y actualizar datos mínimos autorizados, activar/suspender/desactivar cuentas, asignar roles y consultar auditoría autorizada. | Acceso limitado a datos mínimos de cuenta. **No tiene acceso por defecto** a respuestas, calificaciones individuales, historial académico ni reportes de evaluación. No visualiza contraseñas ni tokens. |
| **Docente** | Crear, editar (en borrador), configurar (fechas, duración, puntajes, repetición) y publicar/cerrar/archivar evaluaciones propias; gestionar preguntas manuales y revisar/aprobar propuestas de IA; asignar evaluaciones; consultar intentos y resultados; autorizar máximo 1 repetición adicional; descargar reportes CSV. | Solo gestiona y exporta reportes de evaluaciones propias o expresamente asignadas. No puede publicar preguntas generadas por IA sin aprobación explícita. |
| **Estudiante** | Consultar evaluaciones asignadas; presentar pruebas dentro de fechas y duración válidas; enviar intentos; consultar su puntaje, su posición individual (si está habilitada) y su historial de intentos. | Sin acceso a respuestas correctas antes del envío; no ve notas ni datos de otros estudiantes; no modifica intentos cerrados/expirados; no habilita repeticiones ni descarga reportes generales. |

---

## 3. Requisitos funcionales (RF)

### RF-01. Autenticación y usuarios
| ID | Requisito específico |
| :--- | :--- |
| **RF-01.1** | Permitir iniciar sesión mediante correo electrónico y contraseña (Firebase Authentication). |
| **RF-01.2** | Permitir cerrar sesión de forma segura. |
| **RF-01.3** | Permitir recuperar el acceso mediante el flujo de Firebase Authentication. |
| **RF-01.4** | Permitir al administrador crear o invitar cuentas. |
| **RF-01.5** | Permitir consultar y modificar datos básicos autorizados de una cuenta. |
| **RF-01.6** | Permitir activar, suspender o desactivar cuentas sin eliminar su historial académico. |
| **RF-01.7** | Asignar a cada cuenta un rol autorizado (`admin`, `docente`, `estudiante`). |
| **RF-01.8** | Impedir que un usuario cambie por sí mismo a un rol privilegiado. |

### RF-02. Roles y autorización
| ID | Requisito específico |
| :--- | :--- |
| **RF-02.1** | Mostrar un panel acorde con el rol autenticado. |
| **RF-02.2** | Bloquear rutas y operaciones no autorizadas. |
| **RF-02.3** | Validar permisos en operaciones de lectura y escritura en servidor y Firestore Rules, no solo en la interfaz. |
| **RF-02.4** | Impedir que un docente gestione evaluaciones ajenas sin autorización. |
| **RF-02.5** | Impedir que un estudiante consulte datos académicos de otros estudiantes. |
| **RF-02.6** | Impedir que el administrador consulte calificaciones individuales por defecto. |

### RF-03. Evaluaciones *(Módulo Core)*
| ID | Requisito específico |
| :--- | :--- |
| **RF-03.1** | Crear evaluaciones con título, descripción e instrucciones. |
| **RF-03.2** | Agregar preguntas a una evaluación. |
| **RF-03.3** | Editar evaluaciones en estado borrador. |
| **RF-03.4** | Configurar fechas de apertura y cierre. |
| **RF-03.5** | Configurar duración de la evaluación. |
| **RF-03.6** | Definir puntaje por pregunta y puntaje máximo. |
| **RF-03.7** | Publicar, cerrar y archivar evaluaciones. |
| **RF-03.8** | Validar los datos obligatorios (incluida al menos 1 pregunta) antes de publicar. |

### RF-04. Preguntas e IA *(Módulo Core + IA)*
| ID | Requisito específico |
| :--- | :--- |
| **RF-04.1** | Crear preguntas de selección múltiple (hasta 5 opciones). |
| **RF-04.2** | Crear preguntas de verdadero/falso. |
| **RF-04.3** | Editar y eliminar preguntas propias antes de que queden protegidas por intentos. |
| **RF-04.4** | Ingresar texto educativo para generar preguntas mediante IA. |
| **RF-04.5** | Seleccionar tipo y cantidad de preguntas a generar (hasta 10 por solicitud). |
| **RF-04.6** | Mostrar una vista previa editable de las preguntas generadas. |
| **RF-04.7** | Permitir editar, aceptar o descartar cada propuesta individualmente. |
| **RF-04.8** | Impedir publicación automática de preguntas generadas por IA. |

### RF-05. Asignaciones
| ID | Requisito específico |
| :--- | :--- |
| **RF-05.1** | Seleccionar estudiantes para una evaluación. |
| **RF-05.2** | Asignar evaluaciones a grupos *(opcional / fase 2 si se aprueba el módulo de grupos)*. |
| **RF-05.3** | Registrar fecha y docente responsable de la asignación. |
| **RF-05.4** | Mostrar al estudiante sus evaluaciones asignadas. |
| **RF-05.5** | Impedir acceso a evaluaciones no asignadas. |

### RF-06. Presentación de evaluaciones
| ID | Requisito específico |
| :--- | :--- |
| **RF-06.1** | Iniciar una evaluación cuando esté disponible y asignada. |
| **RF-06.2** | Mostrar únicamente preguntas autorizadas para el intento (sin respuestas correctas). |
| **RF-06.3** | Registrar las respuestas del estudiante. |
| **RF-06.4** | Guardar respuestas durante el intento conforme a la política de guardado. |
| **RF-06.5** | Mostrar el tiempo restante cuando exista duración limitada. |
| **RF-06.6** | Permitir enviar la evaluación. |
| **RF-06.7** | Cerrar el intento al vencerse el tiempo, según reglas del servidor. |
| **RF-06.8** | Impedir modificar un intento enviado o expirado. |

### RF-07. Intentos e historial *(Módulo Core)*
| ID | Requisito específico |
| :--- | :--- |
| **RF-07.1** | Registrar fecha y hora de inicio de cada intento. |
| **RF-07.2** | Registrar fecha y hora de envío o expiración. |
| **RF-07.3** | Registrar el estado del intento (`en_progreso`, `enviado`, `expirado`, `calificado`). |
| **RF-07.4** | Permitir al docente consultar intentos de sus evaluaciones. |
| **RF-07.5** | Permitir al estudiante consultar su propio historial. |
| **RF-07.6** | Permitir al docente decidir si habilita una repetición. |
| **RF-07.7** | Permitir como máximo un intento adicional, para un total máximo de dos. |
| **RF-07.8** | Impedir que el estudiante habilite un intento por su cuenta. |

### RF-08. Calificación y resultados *(Módulo Core)*
| ID | Requisito específico |
| :--- | :--- |
| **RF-08.1** | Calificar automáticamente en servidor preguntas objetivas. |
| **RF-08.2** | Calcular el puntaje total del intento. |
| **RF-08.3** | Calcular porcentaje cuando corresponda. |
| **RF-08.4** | Permitir revisión manual si se agregan preguntas abiertas *(fase 2)*. |
| **RF-08.5** | Mostrar al estudiante su puntaje cuando el resultado esté disponible. |
| **RF-08.6** | Mostrar al estudiante su posición si el docente habilita clasificación. |
| **RF-08.7** | Impedir que el estudiante consulte puntajes individuales de otros participantes. |
| **RF-08.8** | Conservar el resultado de cada intento en el historial. |

### RF-09. Reportes
| ID | Requisito específico |
| :--- | :--- |
| **RF-09.1** | Consultar resultados por evaluación. |
| **RF-09.2** | Consultar resultados por estudiante dentro de evaluaciones autorizadas. |
| **RF-09.3** | Descargar reportes en CSV (neutralizando inyección de fórmulas). |
| **RF-09.4** | Permitir PDF como formato opcional *(fase 2)*. |
| **RF-09.5** | Incluir solo campos académicos necesarios y autorizados. |
| **RF-09.6** | Impedir a estudiantes descargar reportes generales. |
| **RF-09.7** | Impedir a docentes descargar reportes de evaluaciones ajenas. |
| **RF-09.8** | Registrar cada descarga en auditoría. |

### RF-10. Seguridad y auditoría
| ID | Requisito específico |
| :--- | :--- |
| **RF-10.1** | Aplicar reglas restrictivas de Firestore (denegar por defecto). |
| **RF-10.2** | Validar identidad, rol, propiedad y estado antes de operaciones privilegiadas. |
| **RF-10.3** | Impedir que el estudiante modifique calificaciones. |
| **RF-10.4** | Mantener respuestas correctas fuera del acceso del estudiante antes del envío. |
| **RF-10.5** | Registrar cambios de roles y estado de cuentas. |
| **RF-10.6** | Registrar cambios de calificaciones y configuración de intentos. |
| **RF-10.7** | Registrar descargas de reportes. |
| **RF-10.8** | Restringir consulta de auditoría a usuarios autorizados. |

---

## 4. Requisitos no funcionales (RNF)

| ID | Categoría | Descripción |
| :--- | :--- | :--- |
| **RNF-01** | Usabilidad | Navegación e instrucciones claras sin requerir capacitación técnica avanzada. |
| **RNF-02** | Responsividad | Interfaz adaptable a computador, tableta y teléfono móvil. |
| **RNF-03** | Seguridad | Autorización en servidor (Cloud Functions) y Firestore Security Rules probadas en Emulator Suite. |
| **RNF-04** | Rendimiento | Carga objetivo de pantallas principales ≤ 3 segundos en escenario de prueba documentado. |
| **RNF-05** | Disponibilidad | Servicios administrados Firebase con monitoreo de errores (sin prometer disponibilidad absoluta). |
| **RNF-06** | Integridad | Respuestas enviadas y resultados protegidos contra alteraciones no autorizadas. |
| **RNF-07** | Compatibilidad | Compatibilidad con versiones actuales de navegadores modernos (Chrome, Edge, Firefox). |
| **RNF-08** | Mantenibilidad | Código organizado por dominios y capas (`Domain`, `Application`, `Infrastructure`, `Presentation`). |
| **RNF-09** | Accesibilidad | Cumplimiento objetivo de **WCAG 2.2 nivel AA** en semántica, contraste, teclado y mensajes. |
| **RNF-10** | Privacidad | Tratamiento de datos conforme a la Ley 1581 de 2012; sin envío de datos estudiantiles a IA. |
| **RNF-11** | Escalabilidad | Capacidad de ampliar cuotas y recursos en Firebase según demanda. |
| **RNF-12** | Recuperación | Documentación básica de respaldo, recuperación y manejo de incidentes. |
| **RNF-13** | Auditoría | Trazabilidad de eventos sensibles sin registrar contraseñas ni tokens. |
| **RNF-14** | IA responsable | Revisión humana docente obligatoria y documentación de prompts utilizados en desarrollo. |
| **RNF-15** | Exportación segura | Generación autorizada en servidor sin archivos alojados en rutas públicas. |

---

## 5. Reglas de negocio (RN)

| ID | Regla |
| :--- | :--- |
| **RN-01** | Cada usuario tendrá un identificador único. |
| **RN-02** | Cada usuario tendrá un rol asignado por un mecanismo autorizado. |
| **RN-03** | El docente solo administrará evaluaciones propias o expresamente asignadas. |
| **RN-04** | Una evaluación deberá contener al menos una pregunta para publicarse. |
| **RN-05** | La publicación protegerá la versión de la evaluación utilizada por intentos iniciados. |
| **RN-06** | El estudiante solo presentará evaluaciones asignadas y disponibles. |
| **RN-07** | Cada intento estará asociado a un estudiante y una evaluación. |
| **RN-08** | El docente decidirá si se permite repetir la evaluación. |
| **RN-09** | El máximo será un intento inicial y una repetición adicional (2 intentos totales). |
| **RN-10** | Si no se habilita repetición, el estudiante tendrá un solo intento. |
| **RN-11** | El historial conservará cada intento, sin reemplazar el anterior. |
| **RN-12** | Cada intento tendrá su propia calificación. |
| **RN-13** | La regla para resultado final cuando hay 2 intentos deberá definirse antes de codificar calificación (`P-04`). |
| **RN-14** | El estudiante consultará solo su puntaje y posición autorizada. |
| **RN-15** | Solo docentes autorizados descargarán reportes de sus evaluaciones. |
| **RN-16** | El administrador no tendrá acceso a resultados académicos individuales por defecto. |
| **RN-17** | Las preguntas de IA deberán ser revisadas y aprobadas por el docente. |
| **RN-18** | Las respuestas correctas no serán visibles antes de finalizar y según política de publicación. |
| **RN-19** | Un intento enviado o expirado no podrá modificarse desde el cliente. |
| **RN-20** | La clasificación se calculará en servidor y no expondrá notas individuales de otros estudiantes. |

---

## 6. Historias de usuario y Product Backlog (HU)

> El **Product Backlog detallado (`PB-01`–`PB-22`)** y el **Sprint Backlog por semana (Sprints 1–4)** se encuentran en **[docs/backlog.md](./backlog.md)**.

### 6.1 Matriz de trazabilidad (alineada al plan de 4 semanas)

| ID | Historia de usuario | Rol | Módulo | Prioridad | Semana | RF / RN asociados |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- |
| **HU-01** | Administrar usuarios con privacidad | Admin | Usuarios / Seguridad | Alta | Sem. 2–3 | RF-01, RF-02.6, RF-10.5 / RN-01, RN-02, RN-16 |
| **HU-12** | Desactivar cuenta | Admin | Usuarios / Auditoría | Alta | Sem. 2–3 | RF-01.6, RF-10.5 / RN-01, RN-16 |
| **HU-02** | Crear evaluación | Docente | Evaluaciones | Alta | Sem. 2–3 | RF-03 / RN-03, RN-04, RN-05 |
| **HU-04** | Asignar evaluación | Docente | Asignaciones | Alta | Sem. 2–3 | RF-05 / RN-03, RN-06 |
| **HU-09** | Autorizar repetición | Docente | Evaluaciones / Intentos | Alta | Sem. 2–3 | RF-07.6–07.8 / RN-08, RN-09, RN-10 |
| **HU-05** | Presentar evaluación | Estudiante | Presentación / Intentos | Alta | Sem. 3 | RF-06, RF-07.1–07.3 / RN-06, RN-07, RN-18, RN-19 |
| **HU-06** | Consultar puntaje y posición | Estudiante | Resultados | Alta | Sem. 3 | RF-08.1–08.7 / RN-14, RN-20 |
| **HU-08** | Consultar historial | Estudiante | Intentos / Resultados | Alta | Sem. 3 | RF-07.5, RF-08.8 / RN-11, RN-12 |
| **HU-10** | Consultar resultados docentes | Docente | Resultados / Reportes | Alta | Sem. 3 | RF-07.4, RF-09.1–09.2 / RN-03 |
| **HU-03** | Generar preguntas con IA | Docente | Preguntas / IA | Alta | Sem. 3–4 | RF-04.4–04.8 / RN-17 |
| **HU-11** | Revisar preguntas de IA | Docente | Preguntas / IA | Alta | Sem. 3–4 | RF-04.6–04.8 / RN-17 |
| **HU-07** | Descargar reporte CSV | Docente | Reportes / Auditoría | Alta | Sem. 4 | RF-09, RF-10.7 / RN-15 |

### 6.2 Detalle y criterios de aceptación

- **HU-01 (Administrar usuarios con privacidad):** Como administrador, quiero gestionar cuentas para mantener el acceso organizado sin acceder a información académica innecesaria.  
  *CA:* Crear/invitar y ver solo nombre, correo, rol y estado; sin contraseñas/tokens; desactivar conserva historial; sin acceso a notas individuales; cambios auditados.
- **HU-02 (Crear evaluación):** Como docente, quiero crear una evaluación para comprobar conocimientos.  
  *CA:* Ingresar título, descripción, instrucciones, fechas, duración y puntajes; guardar borrador y previsualizar; bloquear publicación si faltan datos o preguntas; asociar a `ownerId`.
- **HU-03 (Generar preguntas con IA):** Como docente, quiero generar preguntas desde contenido educativo para agilizar la preparación.  
  *CA:* Ingresar texto y elegir tipo/cantidad (máx. 10); respuesta en vista previa desde servidor; editar, aceptar o descartar; prohibida publicación automática; manejo claro de errores.
- **HU-04 (Asignar evaluación):** Como docente, quiero asignar una evaluación a estudiantes autorizados.  
  *CA:* Seleccionar estudiantes; registrar fecha y docente (`assignedBy`); visible solo para asignados; estudiante no puede alterar asignaciones.
- **HU-05 (Presentar evaluación):** Como estudiante, quiero responder una evaluación asignada.  
  *CA:* Servidor valida sesión, asignación, fechas e intentos; muestra preguntas autorizadas y temporizador; guardado progresivo; envío manual o cierre por vencimiento; inmutable al cerrar.
- **HU-06 (Consultar puntaje y posición):** Como estudiante, quiero consultar mi nota y posición para conocer mi desempeño.  
  *CA:* Mostrar puntaje publicado; posición como rango o *"X de N"* si está habilitada; nunca mostrar nombres/notas ajenas; empates resueltos en servidor.
- **HU-07 (Descargar reporte):** Como docente, quiero descargar reportes de mis evaluaciones para analizar resultados.  
  *CA:* Validar autenticación y propiedad en servidor; solo campos autorizados; CSV con sanitización de fórmulas; bloqueo a estudiantes y docentes ajenos; descarga auditada.
- **HU-08 (Consultar historial):** Como estudiante, quiero consultar mis intentos previos.  
  *CA:* Mostrar fecha, estado y puntaje; mostrar ambos intentos si hubo repetición; solo lectura; nunca sobrescribir intentos previos.
- **HU-09 (Autorizar repetición):** Como docente, quiero decidir si se permite repetir una evaluación.  
  *CA:* Configurar 1 oportunidad o 1 repetición adicional (máx. 2 totales); validación en servidor antes de iniciar; estudiante no modifica política; historial conservado.
- **HU-10 (Consultar resultados docentes):** Como docente, quiero consultar resultados de evaluaciones propias.  
  *CA:* Seleccionar evaluación propia; ver estudiantes asignados, puntajes y estados (pendiente/en progreso/enviado/expirado); acceso a descarga CSV; cambios de nota auditados.
- **HU-11 (Revisar preguntas de IA):** Como docente, quiero validar preguntas generadas antes de utilizarlas.  
  *CA:* Ver enunciado, opciones y respuesta sugerida; editar contenido y puntaje; aceptar o descartar; solo las aceptadas se guardan en la evaluación.
- **HU-12 (Desactivar cuenta):** Como administrador, quiero desactivar una cuenta cuando ya no deba acceder.  
  *CA:* Bloqueo inmediato de acceso futuro; conservación de historial; sin borrado en cascada; operación auditada.

---

## 7. Modelo de datos (MER y Cloud Firestore)

El diagrama completo Entidad-Relación (Mermaid), diccionario de cardinalidades y mapeo detallado a las 9 colecciones de Cloud Firestore se encuentran documentados en:
- **[Modelo Entidad-Relación y Firestore](./diagramas/modelo-entidad-relacion.md)**

Los diagramas UML complementarios requeridos para la Semana 1 se encuentran en:
- **[Diagrama de Casos de Uso (UML)](./diagramas/casos-de-uso.md)**
- **[Diagrama de Clases del Dominio (UML)](./diagramas/diagrama-clases.md)**

**Resumen de colecciones Firestore:** `users`, `evaluations`, `privateQuestions`, `assignments`, `attempts`, `answers`, `privateResults`, `reportExports` y `auditLogs`. Las respuestas correctas (`privateQuestions`) y calificaciones oficiales (`privateResults`) se aíslan de lectura/escritura directa indebida desde el cliente.

---

## 8. Arquitectura de software y API REST (Cloud Functions)

### 8.1 Monolito modular por dominios
- **Frontend (`frontend/src/`):** `app/`, `domains/{authentication,users,evaluations,questions,assignments,attempts,results,reports,ai-question-generation,audit}/`, `shared/`, `infrastructure/firebase/`.
- **Capas:** `Domain`, `Application`, `Infrastructure`, `Presentation`.
- **Backend confiable (`functions/src/`):** Cloud Functions HTTP (Express/HTTPS) organizadas por dominio + `firestore.rules` probadas en Firebase Emulator Suite.

### 8.2 Diseño de API REST (Endpoints en Cloud Functions)
Para garantizar la lógica de negocio confiable en servidor y cumplir el requisito de **API REST documentada (Postman)**, las operaciones críticas se expondrán mediante endpoints HTTP autenticados con **Firebase ID Token** (`Authorization: Bearer <token>`):

| Método | Endpoint | Rol autorizado | Propósito |
| :---: | :--- | :---: | :--- |
| `POST` | `/api/v1/users` | Admin | Crear/invitar usuario, asignar rol en Custom Claims + Firestore y auditar. |
| `PATCH` | `/api/v1/users/:userId/status` | Admin | Activar, suspender o desactivar cuenta y registrar evento en `auditLogs`. |
| `POST` | `/api/v1/evaluations/:id/publish` | Docente propietario | Validar datos obligatorios (≥ 1 pregunta), incrementar versión y publicar. |
| `POST` | `/api/v1/ai/generate-questions` | Docente | Enviar texto educativo al proveedor de IA (sin datos de estudiantes) y devolver propuestas en vista previa (máx. 10). |
| `POST` | `/api/v1/attempts/start` | Estudiante asignado | Validar ventana de fechas, asignación y tope de intentos (≤ 2); crear intento y retornar preguntas sin claves. |
| `POST` | `/api/v1/attempts/:attemptId/submit` | Estudiante titular | Validar tiempo límite, cerrar intento, calificar automáticamente contra `privateQuestions` y escribir `privateResults`. |
| `GET` | `/api/v1/results/:evaluationId/my-ranking` | Estudiante titular | Calcular/devolver solo la posición propia (`X de N`) si la clasificación está habilitada. |
| `GET` | `/api/v1/reports/:evaluationId/export?format=csv` | Docente propietario | Generar CSV sanitizado con campos autorizados y registrar en `reportExports` y `auditLogs`. |

---

## 9. Seguridad y protección de datos personales

### 9.1 Matriz de acceso

| Dato | Administrador | Docente | Estudiante |
| :--- | :--- | :--- | :--- |
| Datos básicos de usuarios | Limitados a gestión | Estudiantes de sus evaluaciones | Propios |
| Evaluaciones | Sin contenido privado por defecto | Propias o asignadas | Solo asignadas |
| Preguntas y claves correctas | No por defecto | Propias | Solo enunciados/opciones en prueba; claves ocultas |
| Respuestas y calificaciones | No por defecto | De sus evaluaciones | Solo propias |
| Historial y posición | No por defecto | De sus evaluaciones | Propio / solo su posición |
| Reportes descargables | No por defecto | Solo evaluaciones propias | No |

### 9.2 Controles técnicos y riesgos principales
- Reglas Firestore con denegación por defecto probadas en **Firebase Emulator Suite**.
- Separación de `privateQuestions` y `privateResults`; claves de IA exclusivamente en variables secretas del servidor (nunca en React).
- Neutralización de inyección de fórmulas en exportación CSV (`=`, `+`, `-`, `@`).
- Cumplimiento de principios de la Ley 1581 de 2012 (minimización, finalidad, autorización y confidencialidad); prohibido enviar datos personales estudiantiles a proveedores de IA.

---

## 10. Licencia y propiedad intelectual
- **Producto:** Licencia propietaria gratuita de uso (*freeware*), código cerrado.
- **Terceros:** React (MIT), Firebase (términos y cuotas de Google) y proveedor de IA según sus condiciones de servicio.

---

## 11. Límites y restricciones

| Elemento | Límite inicial propuesto |
| :--- | :--- |
| Preguntas por evaluación | Hasta 50 |
| Opciones por pregunta | Hasta 5 |
| Tipos iniciales | Selección múltiple y verdadero/falso |
| Intentos por estudiante | 1 inicial + máximo 1 repetición autorizada (2 totales) |
| Duración máxima | 180 minutos |
| Preguntas IA por solicitud | Hasta 10 |
| Imagen por pregunta | Hasta 2 MB (PNG, JPG o WebP) |
| Reportes (MVP) | CSV obligatorio para docente autorizado |

---

## 12. Interfaces externas y prototipo
- **Interfaces de software:** Firebase Authentication SDK, Cloud Firestore SDK, Cloud Functions (API REST HTTP), Proveedor de IA y Firebase Hosting.
- **Prototipo de alta fidelidad (Stitch):** [https://stitch.google.com/projects/5547589143114240152](https://stitch.google.com/projects/5547589143114240152)  
  Ver inventario de pantallas cubiertas en [docs/prototipos/README.md](./prototipos/README.md).

---

## 13. Plan de trabajo — Cronograma de 4 semanas (4 Sprints)

Alineado al cronograma oficial de 1 mes (proyecto individual ADSO):

| Semana / Sprint | Enfoque | Actividades principales | Evidencia / Entregable |
| :---: | :--- | :--- | :--- |
| **Semana 1 (Sprint 1)** | Análisis y diseño | Planteamiento del problema y usuarios, requisitos (`RF`/`RNF`/`RN`), historias de usuario y Product Backlog, MER + Firestore, Diagramas UML (Casos de Uso y Clases), prototipo en Stitch y bitácora inicial de IA. | `srs.md`, diagramas UML/MER, prototipo Stitch y repositorio GitHub inicial. |
| **Semana 2 (Sprint 2)** | Backend y base de datos | Configuración Firebase (Auth, Firestore, Emulator Suite, Cloud Functions), `firestore.rules`, CRUD base, endpoints REST (usuarios, evaluaciones, preguntas, asignaciones, intentos, calificación e IA) y colección Postman. | Backend funcional en Firebase, reglas probadas y colección de endpoints. |
| **Semana 3 (Sprint 3)** | Frontend e integración | Aplicación React por dominios (paneles Admin, Docente y Estudiante), editor de evaluaciones/preguntas + flujo IA con vista previa, presentación con temporizador, resultados, posición e historial; integración completa con Firebase/API. | Aplicación web React integrada y responsive. |
| **Semana 4 (Sprint 4)** | Pruebas, despliegue y sustentación | Exportación CSV + auditoría, ejecución del plan de pruebas (`T-01`–`T-12`), corrección de errores, despliegue en Firebase Hosting, cierre de bitácora de IA y sustentación con demostración en vivo. | MVP desplegado en producción, reporte de pruebas y sustentación. |

---

## 14. Criterios de aceptación global
- Roles de administrador, docente y estudiante estrictamente diferenciados.
- El administrador no consulta calificaciones ni respuestas individuales por defecto.
- Docentes gestionan y exportan solo evaluaciones propias.
- Estudiantes presentan únicamente evaluaciones asignadas y ven solo su puntaje, posición e historial.
- Máximo 2 intentos totales conservando el historial íntegro.
- Preguntas generadas por IA pasan obligatoriamente por revisión y aprobación docente.
- Reglas de Firestore y endpoints de Cloud Functions validados con pruebas.
- Repositorio GitHub con historial real de commits, documentación técnica y [bitácora de uso de IA](./bitacora-ia.md).

---

## 15. Plan de pruebas

| ID | Área | Prueba / resultado esperado |
| :--- | :--- | :--- |
| **T-01** | Autenticación | Usuario válido inicia sesión; credenciales inválidas muestran error claro. |
| **T-02** | Acceso por rol | Estudiante bloqueado en rutas y endpoints de docente/admin. |
| **T-03** | Privacidad admin | Administrador no obtiene calificaciones ni respuestas individuales. |
| **T-04** | Propiedad docente | Docente A no lee ni exporta reportes de evaluaciones de Docente B. |
| **T-05** | Aislamiento estudiante | Estudiante A no consulta respuestas, nota ni perfil de Estudiante B. |
| **T-06** | Claves privadas | El cliente nunca recibe `respuestaCorrectaPrivada` durante el intento. |
| **T-07** | Intento cerrado | Intento enviado o expirado rechaza modificaciones desde el cliente. |
| **T-08** | Repetición | Sin repetición = 1 intento; con repetición = máximo 2 intentos conservando ambos. |
| **T-09** | Reporte CSV | Incluye solo campos autorizados, neutraliza fórmulas y registra auditoría. |
| **T-10** | IA asistida | Propuestas en vista previa no se publican sin aprobación explícita del docente. |
| **T-11** | Reglas Firestore | Suite automatizada en Emulator valida lecturas/escrituras permitidas y denegadas. |
| **T-12** | Responsive | Pantallas principales operables en escritorio, tableta y móvil. |

---

## 16. Implementación, control de versiones y operación
- **Repositorio GitHub:** [https://github.com/karoll-wq/EVALUACIONES.git](https://github.com/karoll-wq/EVALUACIONES.git)
- **Ramas Git:** `main` (estable/despliegue), `develop` (integración) y `feature/<modulo>` o `docs/<tema>`.
- **Despliegue:** Firebase Hosting + Cloud Functions con secretos fuera del repositorio (`.env` en `.gitignore`).
- **Uso responsable de IA:** Todo el código y documentación generados con apoyo de IA son revisados, comprendidos y registrados en [docs/bitacora-ia.md](./bitacora-ia.md).

---

## 17. Decisiones de alcance MVP y pendientes de validación

| ID | Decisión | Propuesta para el MVP (1 mes) | Estado |
| :-: | :--- | :--- | :---: |
| **P-01** | Institución única vs. multiinstitución | **Institución única** en MVP (multiinstitución a Fase 2). | Por confirmar |
| **P-02** | Registro de usuarios | Alta controlada por administrador (invitación/creación). | Por confirmar |
| **P-03** | Menores de edad / Ley 1581 | Entorno académico demostrativo con datos ficticios en pruebas. | Por confirmar |
| **P-04** | Regla de nota final con 2 intentos | Guardar ambos intentos y mostrar **mejor puntaje** como referencia. | Por confirmar |
| **P-05** | Publicación de respuestas correctas | Mostrar resultado al enviar; claves opcionales solo al cerrar evaluación. | Por confirmar |
| **P-06** | Proveedor de IA | **Gemini API** invocada exclusivamente desde Cloud Functions. | Por confirmar |
| **P-07** | Límites iniciales | Mantener tabla Sección 11 (50 preguntas, 180 min, 10 IA/solicitud). | Por confirmar |
| **P-08** | Titular de licencia | Autor(a) del proyecto académico. | Por confirmar |
| **P-09** | Formatos de reporte | **CSV obligatorio** en MVP; PDF en Fase 2. | Por confirmar |
| **P-10** | Retención y respaldo | Desactivación lógica sin borrado en cascada; respaldo manual documentado. | Por confirmar |

---

## 18. Referencias (APA 7)

- Congreso de Colombia. (2012, 17 de octubre). *Ley Estatutaria 1581 de 2012: Por la cual se dictan disposiciones generales para la protección de datos personales*. Función Pública. https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=49981
- Firebase. (s. f.). *Get started with Cloud Firestore Security Rules*. Google. https://firebase.google.com/docs/firestore/security/get-started
- Firebase. (s. f.). *Writing conditions for Cloud Firestore Security Rules*. Google. https://firebase.google.com/docs/firestore/security/rules-conditions
- Firebase. (s. f.). *Fix insecure rules*. Google. https://firebase.google.com/docs/firestore/security/insecure-rules
- Meta Open Source. (s. f.). *React: License*. GitHub. https://github.com/facebook/react/blob/main/LICENSE
- World Wide Web Consortium. (2023, 5 de octubre). *Web Content Accessibility Guidelines (WCAG) 2.2*. https://www.w3.org/TR/WCAG22/
