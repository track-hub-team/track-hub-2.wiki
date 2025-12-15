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
| [Borrego González, Adolfo](https://github.com/adolfoborrego) | 50h | 31 | 10917++ 5732-- | 101 | 16 | [Differences between versions](https://github.com/EGCETSII/uvlhub/issues/87) | High |
| [Muñoz Pérez, Roberto](https://github.com/Robmunnper) | 20h | 22 | 2033++ 615-- | 22 | 7 | [Trending datasets](https://github.com/EGCETSII/uvlhub/issues/100) | Medium |
| [Sánchez Carmona, Germán](https://github.com/germansanchezz) | 40h | 13 | 883++ 352-- | 11 | 8 | [Automatic dataset recommendations](https://github.com/EGCETSII/uvlhub/issues/98) | High |
| **TOTAL** | **110h** | **66** | **13833++ 6699--** | **134** | **31** | **Evolución completa de UVLHub a TrackHub** | **H(2) M(1)** |

<img width="1116" height="612" alt="image" src="https://github.com/user-attachments/assets/d1b34ffa-6927-4e3b-8bce-09785c6e08c2" />

---

## 3. Integración con otros equipos

El equipo track-hub-2 se ha coordinado con **track-hub-1**. Se trata de una integración bidireccional mediante cherry-pick de commits. Se recibió el ciclo de CI completo (workflows de GitHub Actions, linters, tests automatizados) y el microservicio Fakenodo, un requisito obligatorio del proyecto que sustituye funcionalmente a Zenodo. A cambio, se compartió la adaptación al formato GPX (migración del modelo de datos de UVL a GPX) y el ciclo de CD completo para despliegue en Render. La coordinación se realizó de forma presencial entre Germán Sánchez (track-hub-2) y Antonio Rodríguez (track-hub-1), documentada en el Acta 2025-03 del Diario del Equipo.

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
Ambos equipos (track-hub-1 y track-hub-2) partieron del mismo fork de UVLHub pero con enfoques complementarios. Debido a la limpieza del historial de commits tras el fork, GitHub no reconoció el ancestro común entre repositorios, imposibilitando Pull Requests directos. La solución adoptada fue una estrategia de **cherry-pick selectivo**: cada equipo identificó los commits relevantes del otro repositorio, los aplicó localmente mediante `git cherry-pick`, creó ramas de integración y generó PRs internos para revisión. Track-hub-2 recibió el ciclo CI completo (workflows de linting, testing y seguridad) y el microservicio Fakenodo (requisito obligatorio del proyecto que reemplaza funcionalmente a Zenodo), mientras compartió la adaptación GPX y el ciclo CD con track-hub-1. Esta colaboración ahorró semanas de desarrollo duplicado.

### Resultados Cuantitativos

El proyecto alcanzó los siguientes indicadores de calidad:

- **Cobertura de tests**: 70% mediante pruebas unitarias, de integración, E2E (Selenium) y de carga (Locust), con un total de **134 tests implementados**.
- **Líneas de código**: **13.833 líneas añadidas** y **6.699 líneas eliminadas/refactorizadas** (excluyendo código heredado).
- **Commits**: **66 commits** significativos distribuidos entre 3 desarrolladores.
- **Issues cerradas**: **31 tareas** gestionadas mediante GitHub Projects.
- **Horas de desarrollo**: **110 horas** acumuladas entre documentación, desarrollo, testing y coordinación con track-hub-1.
- **Despliegues activos**: 2 entornos (Staging y Producción) accesibles públicamente en Render.

### Metodología de Trabajo

El desarrollo se organizó mediante **Trunk-Based Development** con Feature Branches efímeras. Los sprints estuvieron marcados por **Milestones** definidos en la Wiki oficial de EGC, estructurando el trabajo en entregas iterativas. Cada tarea (Work Item) pasó por los estados *Backlog → In Progress → Done* utilizando GitHub Projects como tablero Kanban. Los commits siguieron la especificación **Conventional Commits** (`feat:`, `fix:`, `test:`, etc.), y los hooks de pre-commit aseguraron la calidad del código antes de cada integración mediante linters automáticos (flake8, black).

### Lecciones Aprendidas

El verdadero desafío del proyecto no fue tanto la complejidad técnica de los componentes individuales, sino aprender a gestionar un desarrollo software en un **ciclo de vida continuo**. Pasar de un modelo de entregas puntuales a un flujo de trabajo donde cada commit debe pasar por validaciones automáticas (linters, tests, seguridad) y puede desencadenar despliegues en producción requirió un cambio de mentalidad significativo.

---

## 5. Descripción del Sistema

### Visión General

TrackHub es una plataforma web diseñada para el almacenamiento, gestión y visualización de rutas GPS en formato GPX, evolucionada desde la arquitectura de **UVLHub** (repositorio de modelos de variabilidad UVL). El sistema mantiene la compatibilidad con archivos UVL mediante herencia polimórfica, permitiendo que ambos tipos de datasets coexistan en la misma base de datos y compartan infraestructura común, pero con lógicas de negocio especializadas.

La aplicación está construida sobre **Python 3.12** y el framework **Flask**, utilizando **MariaDB** como sistema gestor de base de datos relacional. La arquitectura modular se gestiona mediante **Rosemary**, una herramienta CLI desarrollada por DiversoLab que facilita la creación de módulos, gestión de migraciones con Alembic, ejecución de tests y composición de entornos mediante docker-compose.

---

### Arquitectura Modular

El proyecto sigue un patrón arquitectónico modular estricto donde cada módulo es autónomo y encapsula sus propias rutas (Blueprint de Flask), servicios, repositorios, modelos, formularios, templates y tests. Los módulos principales son:

- **auth**: Autenticación de usuarios (login, registro, recuperación de contraseña).
- **profile**: Gestión de perfiles de usuario (edición de datos, configuración de cuenta).
- **dataset**: Núcleo del sistema. Gestiona la creación, edición, visualización y descarga de datasets (tanto GPX como UVL).
- **versioning**: Sistema de versionado semántico (vX.Y.Z) que permite crear múltiples versiones de un dataset y compararlas.
- **explore**: Motor de búsqueda y filtrado avanzado de datasets con soporte para búsquedas dinámicas por tipo, etiquetas, tipo de publicación y criterios específicos (distancia para GPX).
- **recommendation**: Algoritmo de recomendación que sugiere datasets relacionados basándose en autores compartidos, etiquetas y métricas de popularidad.
- **trending**: Módulo que identifica los datasets más populares según vistas y descargas en periodos configurables (día, semana, mes).
- **zenodo**: Integración con Zenodo/Fakenodo para la publicación de datasets y asignación de DOIs.
- **hubfile**: Gestión de archivos individuales dentro de datasets.
- **featuremodel**: Abstracción para representar modelos de características (UVL).
- **public**: Landing page y contenido estático.
- **team**: Gestión de equipos y colaboración (heredado de UVLHub, pendiente de evolución).
- **fakenodo**: Servicio HTTP funcional que implementa la API de Zenodo. Es un requisito obligatorio del proyecto y la solución arquitectónica estándar para la integración con repositorios de datos.

---

### Modelo de Datos Polimórfico

El sistema utiliza **Single Table Inheritance** (STI) de SQLAlchemy para gestionar múltiples tipos de datasets en una única tabla `data_set`. La clase base `BaseDataset` actúa como raíz polimórfica con un discriminador `dataset_kind` que determina el tipo concreto:

```
class BaseDataset(db.Model):
dataset_kind = db.Column(db.String(32), default="uvl")
# Campos comunes: user_id, ds_meta_data_id, created_at, versions...
```


Las subclases `UVLDataset` y `GPXDataset` heredan de `BaseDataset` y sobrescriben métodos clave:

- **`validate_upload(file_path)`**: Valida si el archivo cumple con el formato esperado (parsing XML para GPX, sintaxis UVL).
- **`specific_template()`**: Devuelve el nombre de la plantilla Jinja2 específica para renderizar el preview del dataset (mapa interactivo para GPX, árbol de features para UVL).
- **Métodos de cálculo**: `GPXDataset` implementa `calculate_total_distance()`, `calculate_total_elevation_gain()`, etc., mientras que `UVLDataset` calcula `total_features` y `total_constraints`.

Esta arquitectura permite que el código de alto nivel (vistas, servicios) trabaje con `BaseDataset` de forma genérica, delegando comportamientos específicos a las subclases mediante polimorfismo.

---

### Sistema de Versionado Semántico

El módulo `versioning` implementa un sistema completo de control de versiones basado en **Semantic Versioning** (MAJOR.MINOR.PATCH). Cada vez que un usuario edita un dataset (añade/elimina archivos, modifica metadatos), el sistema incrementa automáticamente el número de versión según reglas predefinidas:

- **MAJOR (X.0.0)**: Cambios estructurales significativos (eliminación de archivos, cambio de tipo de dataset).
- **MINOR (X.Y.0)**: Adición de nuevos archivos o rutas.
- **PATCH (X.Y.Z)**: Correcciones menores (edición de metadatos, reemplazo de archivos).

Cada versión se almacena en la tabla `dataset_version` con un snapshot JSON de los archivos (`files_snapshot`) que incluye checksums para detectar modificaciones. Las subclases `GPXDatasetVersion` y `UVLDatasetVersion` extienden el modelo base añadiendo estadísticas específicas (distancia total, desnivel para GPX; número de features/constraints para UVL).

#### Comparación de Versiones

El método `compare_with(other_version)` implementa un algoritmo de diff que identifica:

- **Archivos añadidos/eliminados/modificados** (comparando nombres y checksums).
- **Cambios en metadatos** (título, descripción).
- **Diferencias en estadísticas** (para GPX: distancia recorrida, desnivel; para UVL: features/constraints).

El resultado se serializa como JSON y se renderiza en la vista `versioning/compare.html` con una visualización tipo diff de GitHub.

---

### Motor de Búsqueda Dinámica (Explore)

El módulo `explore` proporciona un sistema de filtrado avanzado que acepta múltiples criterios simultáneos:

- **Búsqueda textual** en título y descripción.
- **Filtro por tipo de dataset** (GPX, UVL, todos).
- **Filtro por tipo de publicación** (artículo, preprint, tesis, etc.).
- **Filtro por etiquetas** (tags separados por comas).
- **Filtros específicos para GPX**: rango de distancia (min/max en km), tipo de actividad.
- **Ordenamiento**: más reciente, más popular (descargas), alfabético.

La búsqueda se implementa mediante QueryBuilder de SQLAlchemy con filtros dinámicos aplicados según los parámetros recibidos. Los resultados se paginan y se renderizan con una UI responsive que muestra cards con información resumida de cada dataset.

---

### Algoritmo de Recomendación

El sistema de recomendaciones (`RecommendationRepository.get_related_datasets()`) utiliza un scoring ponderado basado en:

- **Autores compartidos (+3 puntos)**: Coincidencia por nombre completo o ORCID.
- **Etiquetas compartidas (+2 puntos)**: Intersección de tags.
- **Popularidad (+1 punto normalizado)**: Descargas totales del dataset candidato.
- **Recencia (0..1 puntos)**: Decaimiento lineal con ventana de 180 días.

El algoritmo ejecuta una única query optimizada con JOINs y agrupa los candidatos, calcula el score para cada uno y devuelve los top-N ordenados. Se muestra en la página de detalle de cada dataset bajo el título "Datasets Relacionados".

---

### Módulo Trending

El módulo `trending` identifica los datasets más populares en un periodo configurable mediante agregaciones SQL:

- **Métricas soportadas**: vistas, descargas, score híbrido.
- **Periodos**: últimas 24 horas, última semana, último mes.
- **Score híbrido (v2)**: `(descargas_1d * 3) + (descargas_periodo * 2) + (vistas_1d * 1) + (vistas_periodo * 0.5)`.

Los resultados se cachean en una vista dedicada (`trending/index.html`) con un widget de "Top 10" que se actualiza periódicamente. Solo se consideran datasets publicados (con DOI).

---

### Integración con Zenodo/Fakenodo

El módulo `zenodo` implementa un cliente HTTP que abstrae la comunicación con la API REST de repositorios de datos científicos para:

1. Crear un **deposition** (draft).
2. Subir archivos del dataset.
3. Actualizar metadatos (autores, título, descripción, tipo de publicación).
4. Publicar el deposition y obtener un **DOI persistente**.

Como parte de los requisitos obligatorios del proyecto, se utiliza **Fakenodo**, un servicio HTTP funcional que implementa la lógica básica de un repositorio tipo Zenodo sin las restricciones de cuota, autenticación compleja o dependencia de servicios externos. **Fakenodo no es un mock de desarrollo, sino la solución arquitectónica estándar** propuesta para la integración con repositorios de datos en el proyecto UVLHub/TrackHub.

Fakenodo implementa la lógica básica de versionado de repositorios científicos:

- **Edición de metadatos sin cambios en archivos** → No genera nuevo DOI (mantiene el DOI existente).
- **Cambio/adición de archivos + publicación** → Genera un nuevo DOI y crea una nueva versión del dataset.

La configuración del servicio se gestiona mediante la variable de entorno `ZENODO_BASE_URL`, que puede apuntar a:
- `https://zenodo.org/api` (si se desea usar Zenodo real en producción).
- `https://fakenodo.onrender.com` (servicio compartido desplegado en Render, configuración estándar del proyecto).
- `http://localhost:5001` (instancia local de Fakenodo).

Este diseño cumple con el requisito obligatorio de crear un servicio que simule las respuestas básicas de una API tipo Zenodo sin intentar replicarla completamente, permitiendo el desarrollo completo de la funcionalidad de publicación de datasets sin dependencias externas.

---

### Persistencia en Render

Render (plan gratuito) no proporciona almacenamiento persistente. Para solucionar esto, el sistema ejecuta el script `sync_uploads.sh` en el entrypoint de Docker:

1. **Al inicio del contenedor**: Clona un repositorio Git privado que contiene la carpeta `uploads/` con todos los archivos GPX/UVL subidos por usuarios.
2. **En segundo plano**: Lanza un daemon con `inotifywait` que monitorea cambios en `uploads/` y realiza commits + push automáticos cada vez que se detecta una modificación (escritura, creación, eliminación).

Este mecanismo garantiza que los datos persistan entre redespliegues y periodos de inactividad sin incurrir en costes de almacenamiento adicional.

---

### Cambios Desarrollados sobre UVLHub

A continuación se enumeran explícitamente las evoluciones realizadas sobre la base de código original:

---

#### 1. Transformación UVLHub → TrackHub con Compatibilidad Polimórfica

Se refactorizó el modelo de datos para soportar múltiples tipos de datasets mediante herencia polimórfica. `BaseDataset` actúa como clase padre compartida, permitiendo que `GPXDataset` y `UVLDataset` coexistan en la misma tabla con comportamientos especializados.

---

#### 2. Sistema de Versionado Semántico Completo (vX.Y.Z)

Implementación desde cero de un módulo de versionado con soporte para:

- Creación automática de versiones en cada edición de dataset.
- Almacenamiento de snapshots de archivos con checksums.
- Versionado diferenciado para GPX (estadísticas de ruta) y UVL (métricas de features).

---

#### 3. Historial y Comparación de Versiones

Desarrollo de una interfaz de usuario y un algoritmo de diff que permite:

- Ver el historial completo de versiones de un dataset.
- Comparar dos versiones arbitrarias identificando archivos añadidos/modificados/eliminados y cambios en estadísticas específicas del tipo de dataset.

---

#### 4. Búsqueda Dinámica Avanzada (Explore)

Rediseño completo del módulo de exploración para soportar:

- Filtros múltiples simultáneos (tipo, etiquetas, publicación, distancia).
- Búsqueda textual en tiempo real.
- UI responsive con cards informativos.

---

#### 5. Módulo de Recomendaciones

Implementación de un algoritmo de scoring ponderado que sugiere datasets relacionados basándose en similitud de autores, tags, popularidad y recencia.

---

#### 6. Módulo Trending Datasets

Desarrollo de un sistema de métricas que identifica datasets populares mediante agregaciones SQL optimizadas con scoring híbrido configurable.

---

#### 7. Despliegue en Render con Persistencia

Diseño e implementación de un sistema de sincronización Git automática (`sync_uploads.sh`) que resuelve el problema de almacenamiento efímero en Render sin costes adicionales.

---

#### 8. Ciclo Completo de Despliegue Continuo (CD)

Configuración de workflows de GitHub Actions para:

- Build y push de imágenes Docker a Docker Hub.
- Despliegue automatizado en Render mediante deploy hooks.
- Separación de entornos Staging (push a trunk) y Producción (releases).

---

#### 9. Aumento de Cobertura de Tests

Implementación de suites de pruebas completas alcanzando un 70% de cobertura mediante:

- Tests unitarios (pytest) para servicios y repositorios.
- Tests de integración para flujos completos.
- Tests E2E con Selenium para validación de UI.
- Tests de carga con Locust para endpoints críticos.

---

#### 10. Integración con Fakenodo

Implementación del microservicio **Fakenodo** como requisito obligatorio del proyecto. Fakenodo es un **servicio HTTP funcional** (no un mock de testing) que sustituye a Zenodo como repositorio de datos científicos. El servicio, desarrollado colaborativamente con track-hub-1, implementa los endpoints mínimos de la API de Zenodo (crear registros, publicar, listar versiones) respetando su lógica de versionado: editar solo metadatos no genera nuevo DOI, pero modificar archivos y publicar sí genera una nueva versión con DOI único. 

Fakenodo fue desplegado en Render ([https://fakenodo.onrender.com](https://fakenodo.onrender.com)) como infraestructura compartida entre ambos equipos, configurándose mediante la variable de entorno `ZENODO_BASE_URL`. Esta solución cumple con el requisito de proporcionar un servicio configurable que permite desarrollar y operar TrackHub sin dependencias de la API oficial de Zenodo ni sus restricciones de cuota.

---

## 6. Visión Global del Proceso de Desarrollo

El desarrollo de TrackHub se ha estructurado siguiendo una metodología de **Integración y Despliegue Continuo (CI/CD)** con **Trunk-Based Development**, donde cada cambio debe pasar por un pipeline automatizado de validaciones antes de alcanzar producción. Este enfoque garantiza que el código en la rama principal (`trunk`) esté siempre en un estado desplegable, minimizando riesgos y acelerando el ciclo de entrega.

El flujo de trabajo completo se apoya en un ecosistema de herramientas integradas:

- **Git/GitHub**: Control de versiones distribuido y gestión de repositorio remoto.
- **GitHub Projects**: Tablero Kanban para gestión de Work Items (issues) con estados *Backlog*, *In Progress*, *Done*.
- **Rosemary CLI**: Herramienta de DiversoLab para scaffolding de módulos, ejecución de tests, gestión de migraciones y composición de entornos.
- **GitHub Actions**: Orquestador de pipelines CI/CD que ejecuta linters, tests, análisis de seguridad y despliegues automáticos.
- **Docker/Docker Hub**: Contenerización de la aplicación y registro de imágenes para despliegues reproducibles.
- **Render**: Plataforma PaaS para despliegue automático de contenedores en entornos Staging y Producción.
- **MariaDB**: Base de datos relacional gestionada por Filess.io con backups automáticos.
- **Pre-commit hooks**: Validaciones locales (flake8, black, isort) que se ejecutan antes de cada commit.

A continuación se describe el ciclo completo que sigue cualquier cambio desde su concepción hasta su puesta en producción, ilustrando cómo estas herramientas se integran en un flujo cohesivo y automatizado.

---

### Entorno de Desarrollo

El desarrollo de Track Hub se llevó a cabo sobre una estructura multiplataforma que permite trabajar en entornos locales, en contenedores Docker y en máquinas virtuales como vagrant, garantizando la reproducibilidad del entorno y facilitando la incorporación de nuevos compañeros al equipo.

#### Stack Tecnológico y Versiones

El proyecto está construido sobre **Python 3.12**, utilizando **Flask 3.1.1** como framework web principal. La persistencia de datos se gestiona mediante **SQLAlchemy 2.0.42** como ORM y **MariaDB/MySQL** como sistema gestor de base de datos relacional. Las migraciones de esquema se gestionan con **Alembic 1.16.4** y **Flask-Migrate 4.1.0**.

Para el procesamiento y validación de archivos GPX, se utiliza la librería **gpxpy 1.6.2**, mientras que el sistema de autenticación se apoya en **Flask-Login 0.6.3**, **Authlib 1.6.1** y **cryptography 45.0.5**. El frontend se sirve mediante **Jinja2 3.1.6** para el renderizado de templates, con soporte para formularios mediante **Flask-WTF 1.2.2** y **WTForms 3.2.1**.

La suite de testing incluye **pytest 8.4.1** con **pytest-cov 6.2.1** para cobertura de código, **Selenium 4.34.2** con **selenium-wire 5.1.0** para pruebas end-to-end, y **Locust 2.37.14** para tests de carga y rendimiento. El análisis estático de código se realiza con **flake8 7.3.0**, **black 25.1.0** para formateo automático, e **isort 6.0.1** para ordenación de imports.

Para el despliegue en producción, se utiliza **Gunicorn 23.0.0** como servidor WSGI detrás de **Nginx** (configurado en contenedores Docker). La integración con repositorios de datos se gestiona mediante un cliente HTTP personalizado que apunta a **Fakenodo** (similar a la API de Zenodo).

#### Configuración del Entorno Local

El proyecto ofrece múltiples opciones de configuración según las preferencias y el sistema operativo del desarrollador:

**1. Entorno Local sin Virtualización**

Para trabajar directamente sobre el sistema operativo host, se requiere:
- Python 3.12 instalado
- MariaDB/MySQL Server 8.0+
- Git 2.40+

Los pasos de instalación son:

```
# Clonar el repositorio
git clone https://github.com/track-hub-team/track-hub-2.git
cd track-hub-2

# Crear entorno virtual de Python
python3.12 -m venv venv
source venv/bin/activate  # En Windows: venv\Scripts\activate

# Instalar dependencias
pip install -r requirements.txt

# Configurar variables de entorno
cp .env.local.example .env

# Aplicar migraciones de base de datos
rosemary db:migrate

# Ejecutar seeders (opcional, datos de prueba)
rosemary db:seed

# Lanzar servidor de desarrollo
flask run
```

**Nota importante**: En entorno local, Fakenodo debe ejecutarse como un microservicio independiente en un proceso separado. Por defecto escucha en `http://localhost:5001` y debe estar activo antes de realizar operaciones de publicación de datasets.

```
# Acceder a la carpeta de Fakenodo
cd app/modules/fakenodo

# Ejecutar Fakenodo
python app.py
```

**2. Entorno con Docker**

Para desarrolladores que prefieren contenedores, el proyecto incluye configuraciones Docker Compose:

```
# Desarrollo local
docker compose -f docker/docker-compose.dev.yml up (-d)
```

Los archivos de configuración `.env.docker.example` deben copiarse a `.env` y ajustarse según el entorno (desarrollo/staging/producción). En este modo, Fakenodo se levanta automáticamente como parte de la composición de servicios y no requiere intervención manual.

**3. Entorno con Vagrant**

Para replicar exactamente el entorno de producción en una máquina virtual:

```
# Configurar variables de entorno
cp .env.vagrant.example .env

# Acceder a carpeta vagrant
cd vagrant

# Levantar VM con Vagrant
vagrant up

# Conectar a la VM
vagrant ssh

# El código se sincroniza automáticamente en /vagrant
```

La configuración de Vagrant está optimizada para desarrollo con Ubuntu 22.04 LTS y provisiona automáticamente todas las dependencias mediante scripts de shell ubicados en `vagrant/`. Fakenodo se levanta como parte del proceso de aprovisionamiento de la máquina virtual, por lo que está disponible inmediatamente tras el comando vagrant up.

#### Rosemary CLI: Herramienta de Gestión del Proyecto

El equipo utilizó **Rosemary**, una herramienta CLI que centraliza las operaciones más comunes del desarrollo. Los comandos principales son:

- `rosemary db:migrate`: Aplica migraciones pendientes de base de datos
- `rosemary db:reset`: Reinicia la base de datos (desarrollo)
- `rosemary db:seed`: Carga datos de prueba
- `rosemary module:new <nombre>`: Genera estructura completa de un módulo nuevo (modelo, servicio, repositorio, routes, templates, tests)
- `rosemary test`: Ejecuta tests unitarios con pytest
- `rosemary test:cov`: Genera reporte de cobertura
- `rosemary selenium`: Ejecuta tests E2E con Selenium
- `rosemary locust`: Lanza tests de carga

Rosemary abstrae la complejidad de gestionar múltiples entornos y facilita tareas repetitivas, siendo especialmente útil para la generación automática de módulos que respetan la arquitectura del proyecto.

#### Control de Calidad del Código

El proyecto integra **pre-commit** definidos en `.pre-commit-config.yaml` que se ejecutan automáticamente antes de cada commit:

- **black**: Formateo automático del código Python
- **isort**: Ordenación de imports
- **flake8**: Linting y detección de errores estilísticos
- **autoflake**: Eliminación de imports no utilizados
- **commitlint**: Validación de mensajes de commit según Conventional Commits

La instalación de hooks se realiza con:

```
pre-commit install
pre-commit install --hook-type commit-msg
```

Esto garantiza que todo el código integrado en trunk cumpla con los estándares de calidad definidos por el equipo.

---

### Ejercicio de Propuesta de Cambio

Para ilustrar el proceso completo de evolución y gestión de la configuración del proyecto, se propone el siguiente ejercicio práctico:

`Requisito`: Cambiar el título de la sección "Latest Datasets" por "Newest Datasets" en la página principal (`app/modules/public/templates/public/index.html`) para mejorar la consistencia terminológica de la aplicación.

Este cambio, aunque simple, debe seguir el flujo completo de gestión de issues, creación de feature branch, implementación, commit con Conventional Commits, pull request, revisión de código, merge a trunk y despliegue automático en Staging y Producción.

Para una descripción detallada paso a paso de cómo realizar este cambio, incluyendo comandos exactos y políticas de branching, consultar el documento **[Metodología de Gestión de Issues](https://github.com/track-hub-team/track-hub-2/wiki/Metodología-de-Gestión-de-Issues)** en la Wiki del proyecto.

---

### Conclusiones y Trabajo Futuro

#### Conclusiones

El desarrollo de TrackHub ha demostrado que es posible transformar una aplicación académica (UVLHub) en un producto desplegable y mantenible mediante la aplicación rigurosa de principios de Ingeniería de Software y DevOps. Las principales conclusiones del proyecto son:

**1. Arquitectura Polimórfica Escalable**

La decisión de implementar herencia polimórfica mediante Single Table Inheritance ha resultado exitosa, permitiendo que GPX y UVL coexistan sin duplicar infraestructura. Esta arquitectura facilita la incorporación de nuevos tipos de datasets (imágenes, datos tabulares, modelos 3D) sin modificar la lógica central del sistema.

**2. CI/CD como Garante de Calidad**

La implementación de pipelines automatizados ha elevado significativamente la calidad del código. El 70% de cobertura de tests, combinado con linters y análisis de seguridad automáticos, ha permitido detectar bugs antes de llegar a producción. La cultura de "si no pasa CI, no se mergea" se ha consolidado como práctica estándar del equipo.

**3. Persistencia Sin Coste en Infraestructura Gratuita**

La solución de sincronización Git automática (`sync_uploads.sh`) ha resuelto de forma elegante el problema de almacenamiento efímero en Render. Este patrón es replicable en otros proyectos con restricciones similares y demuestra que limitaciones técnicas pueden convertirse en oportunidades de innovación arquitectónica.

**4. Colaboración Inter-Equipos Efectiva**

La integración con track-hub-1 mediante cherry-pick, aunque inicialmente compleja, resultó en un aprendizaje valioso sobre gestión de dependencias entre repositorios y coordinación distribuida. El modelo de "integración por componentes" (CI de un equipo, CD del otro, Fakenodo compartido) maximizó la eficiencia sin generar dependencias bloqueantes.

**5. Versionado Semántico como Ventaja Competitiva**

El sistema de versionado completo (vX.Y.Z) con comparación de versiones es una funcionalidad diferenciadora que ningún otro repositorio de rutas GPS implementa actualmente. Esta característica posiciona a TrackHub como una plataforma orientada a investigadores y comunidades que requieren trazabilidad exhaustiva de sus datos.

---

#### Trabajo Futuro

Para el curso 2026/2027, se proponen las siguientes mejoras prioritarias basadas en issues identificadas en el repositorio del proyecto base (EGCETSII/uvlhub):

**1. Visualización Avanzada de Rutas GPX**

Implementar mapas interactivos con Leaflet.js que muestren el perfil de elevación en tiempo real al pasar el cursor sobre la ruta. Añadir superposición de capas (satélite, topográfico, callejero) y marcadores de puntos de interés (POIs). Desarrollar heatmaps de actividad por zona geográfica para identificar rutas populares.

**2. Sistema de Comunidades y Colaboración**

Implementar el sistema de comunidades propuesto en las issues #99 (Exploration by communities) y #92 (Following users and communities). Permitir que grupos de usuarios compartan datasets privados, con funcionalidad de curador que aprueba inclusiones (#78). Sistema de notificaciones por email cuando una ruta es aceptada en una comunidad (#80). Esta funcionalidad consolidaría a TrackHub como plataforma colaborativa para grupos de investigación y clubes deportivos.

**3. Exportación Multi-Formato**

Soporte de exportación a formatos adicionales: KML (Google Earth), FIT (Garmin), TCX (Strava). Desarrollar API REST pública con autenticación mediante API keys (#96) para que aplicaciones externas consuman datasets. Implementar rate limiting para controlar el uso de recursos.

**4. Almacenamiento Escalable**

Migrar de sincronización Git a un bucket S3-compatible (AWS S3, DigitalOcean Spaces, Cloudflare R2) para manejar datasets de gran tamaño (>1GB). Implementar compresión automática de archivos GPX y caché de previsualizaciones. Esta mejora eliminaría la dependencia de Git LFS y permitiría escalar sin límites de almacenamiento.

**5. Funcionalidades Adicionales de Valor**

Basándose en las issues del repositorio upstream, se identifican como prioritarias:
- **Contador de descargas** (#105): Métrica de popularidad que incentiva la contribución de rutas de calidad.
- **Sistema de comentarios** (#101): Feedback colaborativo para mejorar la descripción y calidad de rutas.
- **Trending datasets** (#100): Sección destacada con rutas más descargadas/populares de la última semana.
- **Recomendaciones automáticas** (#98): Algoritmo de sugerencia de rutas similares basado en ubicación, dificultad y tipo de actividad.

Estas mejoras consolidarían a TrackHub como la plataforma de referencia para gestión académica y comunitaria de rutas GPS, manteniendo el compromiso con Open Science y la calidad del software.







