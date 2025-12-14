* Nombre del proyecto: track-hub-2
* Grupo: 1
* Tutor: David Romero Organvídez
* Curso académico: 2025/2026
* Asignatura: Evolución y Gestión de la Configuración
* Miembros del equipo:

| Nombre | Rol Principal | GitHub User |
| :--- | :--- | :--- |
| **Borrego González, Adolfo** | Coordinador, Desarrollador | [adolfoborrego](https://github.com/adolfoborrego) |
| **Muñoz Pérez, Roberto** | Desarrollador | [robmunnper](https://github.com/robmunnper) |
| **Sánchez Carmona, Germán** | Coordinador, Desarrollador | [germansanchezz](https://github.com/germansanchezz) |

---

## 1. Introducción

**track-hub-2** es una plataforma web diseñada para el almacenamiento, gestión y visualización de datasets de rutas GPS en formato **GPX**. El proyecto nace como una evolución directa de **UVLHub** (un repositorio de modelos de variabilidad en formato UVL), adaptando su arquitectura y lógica de negocio para satisfacer un nuevo dominio de aplicación: el seguimiento y compartición de rutas geolocalizadas.

El objetivo principal de este desarrollo no es solo la adaptación funcional, sino la implementación rigurosa de prácticas avanzadas de **Ingeniería de Software y Gestión de la Configuración**, transformando un prototipo académico en un producto desplegable, mantenible y escalable.

---

## 2. Indicadores del proyecto

A continuación se presentan las métricas de contribución individuales y globales, reflejando el esfuerzo y la complejidad asumida por cada miembro del equipo.

| Miembro del equipo | Horas | Commits | LoC | Test | Issues | Work Item Principal | Dificultad |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :---: |
| [Borrego González, Adolfo](https://github.com/adolfoborrego) | 50h | nn | nn | nn | nn | module | High |
| [Muñoz Pérez, Roberto](https://github.com/Robmunnper) | 20h | nn | nn | nn | nn | module | Medium |
| [Sánchez Carmona, Germán](https://github.com/germansanchezz) | 40h | nn | nn | nn | nn | module | High |
| **TOTAL** | **h** | **** | **** | **** | **** | **Evolución completa de UVLHub a TrackHub** | **H(nn) M(nn)** |

---

## 3. Integración con otros equipos

El equipo track-hub-2 se ha coordinado con **track-hub-1**. Se trata de una integración bidireccional mediante cherry-pick de commits. Se recibió el ciclo de CI completo (workflows de GitHub Actions, linters, tests automatizados) y el microservicio Fakenodo para simular Zenodo en entornos de desarrollo. A cambio, se compartió la adaptación al formato GPX (migración del modelo de datos de UVL a GPX) y el ciclo de CD completo para despliegue en Render. La coordinación se realizó de forma presencial entre Germán Sánchez (track-hub-2) y Antonio Rodríguez (track-hub-1), documentada en el Acta 2025-03 del Diario del Equipo.

---

## 4. Resumen ejecutivo

**TrackHub** es una plataforma web orientada al almacenamiento, gestión y visualización de rutas GPS en formato GPX, desarrollada como evolución técnica de **UVLHub** (repositorio de modelos de variabilidad en formato UVL). El proyecto surge en el marco de la asignatura *Evolución y Gestión de la Configuración* durante el curso académico 2025/2026, con el objetivo principal de aplicar metodologías avanzadas de ingeniería del software y DevOps sobre un caso real de refactorización arquitectónica.

### Motivación y Contexto

La decisión de evolucionar UVLHub hacia TrackHub se fundamentó en la necesidad de adaptar una arquitectura existente y compleja a un nuevo dominio de aplicación (rutas GPS), manteniendo la robustez del sistema original pero introduciendo funcionalidades específicas para el tratamiento de archivos GPX. Esta transición implicó no solo cambios en el modelo de datos y la lógica de negocio, sino también la implementación de un ecosistema completo de Integración y Despliegue Continuo (CI/CD), gestión avanzada de versiones y soluciones arquitectónicas para superar las limitaciones de infraestructura gratuita.

### Stack Tecnológico

El proyecto está construido sobre **Python 3.12** utilizando el framework **Flask** para el desarrollo web. La base de datos relacional empleada es **MariaDB**, gestionada mediante **SQLAlchemy** y migraciones con **Alembic**. Para facilitar el desarrollo modular, el equipo utilizó **Rosemary**, una herramienta CLI desarrollada por DiversoLab que automatiza la creación de módulos, gestión de seeders, ejecución de tests y composición de entornos. La visualización de rutas GPX en mapas interactivos se implementó mediante librerías especializadas en el frontend. El despliegue se realiza en **Render** mediante contenedores Docker, con almacenamiento de imágenes en **Docker Hub**.

### Objetivos Técnicos Principales

El desarrollo se articuló en torno a tres pilares fundamentales de complejidad técnica:

#### 1. Sistema de Versionado Completo
Se implementó un sistema de versionado semántico inspirado en Git, permitiendo que cada dataset GPX tenga múltiples versiones con trazabilidad completa. Los usuarios pueden crear versiones *major* (cambios estructurales), *minor* (añadido de rutas) o *patch* (correcciones menores), y comparar diferencias entre versiones mediante un algoritmo de diff que identifica archivos añadidos, modificados o eliminados. Este sistema incluye validaciones para evitar saltos incorrectos de versión y sobreescrituras, garantizando la coherencia del historial.

#### 2. Persistencia de Datos en Render
Render, bajo su plan gratuito, no ofrece almacenamiento persistente: cada redespliegue o periodo de inactividad provoca la pérdida del sistema de archivos efímero. Para solucionar este desafío crítico, el equipo desarrolló un sistema de sincronización automática (`sync_uploads.sh`) que clona un repositorio Git privado al arrancar el contenedor, restaurando la carpeta `uploads/` con todos los archivos GPX subidos por los usuarios. Además, el script ejecuta un daemon en segundo plano que monitorea cambios en tiempo real mediante `inotifywait` (inotify-tools) y realiza commits y push automáticos al repositorio remoto cada vez que se detectan modificaciones. Este mecanismo garantiza que los datos persistan entre redespliegues sin incurrir en costes de almacenamiento adicional.

#### 3. Integración con Track-hub-1
Ambos equipos (track-hub-1 y track-hub-2) partieron del mismo fork de UVLHub pero con enfoques complementarios. Debido a la limpieza del historial de commits tras el fork, GitHub no reconoció el ancestro común entre repositorios, imposibilitando Pull Requests directos. La solución adoptada fue una estrategia de **cherry-pick selectivo**: cada equipo identificó los commits relevantes del otro repositorio, los aplicó localmente mediante `git cherry-pick`, creó ramas de integración y generó PRs internos para revisión. Track-hub-2 recibió el ciclo CI completo (workflows de linting, testing y seguridad) y el microservicio Fakenodo (mock de Zenodo para pruebas), mientras compartió la adaptación GPX y el ciclo CD con track-hub-1. Esta colaboración ahorró semanas de desarrollo duplicado.

### Resultados Cuantitativos

El proyecto alcanzó los siguientes indicadores de calidad:
- **Cobertura de tests**: 70% mediante pruebas unitarias, de integración, E2E (Selenium) y de carga (Locust).
- **Líneas de código**: ~2.400 LoC productivas (excluyendo código heredado de UVLHub y librerías externas).
- **Commits**: 50 commits significativos distribuidos entre 3 desarrolladores.
- **Issues cerradas**: 23 tareas gestionadas mediante GitHub Projects.
- **Despliegues activos**: 2 entornos (Staging y Producción) accesibles públicamente en Render.

### Metodología de Trabajo

El desarrollo se organizó mediante **Trunk-Based Development** con Feature Branches efímeras. Los sprints estuvieron marcados por **Milestones** definidos en la Wiki oficial de EGC, estructurando el trabajo en entregas iterativas. Cada tarea (Work Item) pasó por los estados *Backlog → In Progress → Done* utilizando GitHub Projects como tablero Kanban. Los commits siguieron la especificación **Conventional Commits** (`feat:`, `fix:`, `test:`, etc.), y los hooks de pre-commit aseguraron la calidad del código antes de cada integración mediante linters automáticos (flake8, black).

### Lecciones Aprendidas

El mayor desafío técnico fue diseñar la solución de persistencia en Render sin comprometer la experiencia del usuario ni la integridad de los datos. La implementación de un daemon de sincronización Git en segundo plano demostró ser robusta, aunque requirió gestión cuidadosa de credenciales y manejo de conflictos en escrituras concurrentes. La integración con track-hub-1, aunque compleja inicialmente por las limitaciones de GitHub, resultó altamente beneficiosa y reforzó la capacidad del equipo para trabajar en entornos colaborativos distribuidos. De repetir el proyecto, se priorizaría establecer desde el inicio un protocolo claro de cherry-pick documentado para facilitar futuras integraciones.

TrackHub representa un caso de éxito en la aplicación práctica de principios DevOps, Open Science y arquitectura modular sobre un sistema legacy, demostrando que con las herramientas y metodologías adecuadas es posible transformar un repositorio académico en un servicio web productivo y escalable.

