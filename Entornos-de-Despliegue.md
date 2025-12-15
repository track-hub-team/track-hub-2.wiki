## 1. Introducción
El proyecto cuenta con un sistema de Despliegue Continuo (CD) que mantiene dos entornos activos y accesibles públicamente alojados en la plataforma **Render**. Estos entornos permiten evaluar la funcionalidad del sistema en diferentes fases de desarrollo.

---

## 2. Instrucciones de Acceso (Importante)

El despliegue utiliza el plan gratuito de Render, lo que implica dos consideraciones críticas para la evaluación:

1.  **"Cold Start" (Arranque en frío)**: Los servicios entran en suspensión por inactividad. Al acceder a las URLs por primera vez, **es normal que la carga tarde entre 1 y 2 minutos** mientras el servidor se levanta. Por favor, tenga paciencia.
2.  **Dependencia de Fakenodo**: Para simular las respuestas de la API de Zenodo, utilizamos un microservicio propio ("Fakenodo"). **Es imprescindible "despertar" este servicio primero** para que el flujo de publicación funcione correctamente.

### Pasos para acceder:
1.  Abra primero: [https://fakenodo.onrender.com/health](https://fakenodo.onrender.com/health) y espere a que cargue.
2.  Una vez activo Fakenodo, acceda al entorno deseado (Staging o Producción) en los enlaces siguientes.

---

## 3. Enlaces a los Entornos

### 3.1. Entorno de Staging (Pruebas)
Este entorno refleja el estado actual de la rama `trunk`. Es donde se prueban las últimas funcionalidades integradas.
*   **URL**: [https://track-hub-2-staging.onrender.com](https://track-hub-2-staging.onrender.com)

### 3.2. Entorno de Producción
Este entorno refleja la última versión estable (Release) del proyecto.
*   **URL**: [https://track-hub-2.onrender.com](https://track-hub-2.onrender.com)

---

## 4. Nota sobre Persistencia y Almacenamiento
Debido a que el sistema de archivos en el plan gratuito de Render es efímero (se reinicia con cada despliegue o tras periodos de inactividad), no disponemos de discos de persistencia tradicionales.

Para solucionar esto, hemos implementado una estrategia de **`sync_uploads`**. Este mecanismo se encarga de gestionar la persistencia de los archivos subidos por los usuarios (uploads), asegurando que no se pierdan cuando el contenedor se recicla o se despliega una nueva versión.
