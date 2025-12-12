## 1. Introducción

Este diario deja constancia de las reuniones mantenidas por el equipo así como de las decisiones más importantes que se han adoptado durante el desarrollo del proyecto.

* **Nombre del proyecto:** track-hub-2
* **Curso académico:** 2025/2026
* **Asignatura:** Evolución y Gestión de la Configuración

---

## 2. Miembros del Equipo

| Nombre | Rol Principal | GitHub User |
| :--- | :--- | :--- |
| **Borrego González, Adolfo** | Coordinador, Desarrollador | [adolfoborrego](https://github.com/adolfoborrego) |
| **Muñoz Pérez, Roberto** | Desarrollador | [robmunnper](https://github.com/robmunnper) |
| **Sánchez Carmona, Germán** | Coordinador, Desarrollador | [germansanchezz](https://github.com/germansanchezz) |

---

## 3. Resumen Total de Reuniones

| Concepto | Valor |
| :--- | :---: |
| **Total de reuniones** | 10 |
| **Reuniones presenciales** | 8 |
| **Reuniones virtuales** | 2 |
| **Tiempo total en reuniones presenciales** | 20 horas |
| **Tiempo total en reuniones virtuales** | 2 horas |

---

## 4. Actas de las Reuniones con Decisiones Importantes

A continuación se detallan las actas de las reuniones en las que se adoptaron decisiones relevantes para el proyecto.

---

### ACTA 2025-01

**Asistentes:**
*   Borrego González, Adolfo
*   Muñoz Pérez, Roberto
*   Sánchez Carmona, Germán

**Asistentes que ya no forman parte del equipo:**
*   Egido Carnerero, José
*   Salas Muñoz, Jesús

**Decisiones adoptadas:**

* **Acuerdo 2025-01-01:** Se redactó el Acta Fundacional con el consentimiento de todos los asistentes. Este documento establece los aspectos organizativos del equipo, incluyendo los procedimientos para la gestión de conflictos. El acta fue firmada por todos los miembros del equipo.

---

### ACTA 2025-02

**Asistentes:**
*   Borrego González, Adolfo
*   Sánchez Carmona, Germán

**Decisiones adoptadas:**

* **Acuerdo 2025-02-01:** Se aprobó el uso de **Render** como plataforma de despliegue. Aunque esta plataforma fue propuesta en las prácticas de la asignatura, su adopción se justifica por la dificultad de implementar alternativas viables para el ciclo de Despliegue Continuo (CD) y la ausencia de un servidor propio disponible.

* **Acuerdo 2025-02-02:** Se decidió implementar un **mecanismo adicional de persistencia de datos** ante los redespliegues en Render. Dado que el plan gratuito de esta plataforma no proporciona almacenamiento persistente, se desarrollará una solución que permita mantener la integridad de los datos sin incurrir en costes adicionales. Esta medida aproximará la aplicación a un servicio de producción real.

* **Acuerdo 2025-02-03:** Se aprobó la implementación de los siguientes puntos para la evolución de uvlhub en track-hub:
  - Sistema completo de versionado semántico (vX.Y.Z: X = major, Y = minor, Z = patch), lo que supone **tres Work Items (WIs) adicionales**.
  - Integración de una librería de visualización de archivos GPX, dado que estos representan rutas GPS y su visualización directa en la aplicación mejorará la experiencia del usuario.

---

### ACTA 2025-03

**Asistentes:**
*   Borrego González, Adolfo
*   Sánchez Carmona, Germán

**Asistentes del equipo track-hub-1:**
*   Ramírez Gil, Adrián
*   Rodríguez Calderón, Antonio

**Decisiones adoptadas:**

* **Acuerdo 2025-03-01:** Se estableció un **plan de integración de componentes entre track-hub-1 y track-hub-2**. Dado que ambos repositorios son independientes y no es posible realizar Pull Requests directamente entre ellos, se acordó utilizar la estrategia de **cherry-pick de commits** para integrar los cambios necesarios:
  - El equipo de track-hub-2 integrará el ciclo CI y la solución de Fakenodo desarrollados por track-hub-1.
  - El equipo de track-hub-1 integrará el ciclo CD y la evolución de uvlhub a track-hub (incluida la visualización GPX).

---

### ACTA 2025-04

**Asistentes:**
*   Borrego González, Adolfo
*   Muñoz Pérez, Roberto
*   Sánchez Carmona, Germán

**Profesor presente:**
*   Romero Organvídez, David

**Decisiones adoptadas:**

* **Acuerdo 2025-04-01:** Tras constatar la **nula participación durante tres meses** de tres miembros del equipo original que habían firmado el Acta Fundacional, se celebró una reunión formal con el tutor del equipo, siguiendo los procedimientos establecidos en la sección de Gestión de Conflictos del Acta Fundacional. Como resultado de esta reunión, se acordó que estos miembros dejarían de formar parte del equipo y se limitaría su acceso al repositorio del proyecto. El control y propiedad del proyecto recae exclusivamente en los tres miembros activos del equipo que se detallan en la sección 2 de este documento.

---
