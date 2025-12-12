# Metodología de Gestión de Issues

## 1. Introducción
Este documento define el proceso formal para la gestión de tareas en el repositorio `track-hub-2`. El objetivo es estandarizar el flujo de trabajo, asegurar la trazabilidad de los cambios y mantener la calidad del código mediante el uso de Integración Continua (CI).

---

## 2. Definición de Tareas
Todos los elementos de trabajo se gestionarán a través de las **Issues** de GitHub. A continuación se define su taxonomía.

### 2.1. Templates
Se utilizarán las **Templates** configuradas en el repositorio para categorizar las tareas según su naturaleza:

*   **Bug Report**: Para reportar errores o comportamientos inesperados.
*   **Feature Request**: Para nuevas funcionalidades, mejoras del sistema o documentación.

### 2.2. Issue Type
Las categorías de tipo definidas son:
*   **Bug**: Problema o comportamiento inesperado.
*   **Feature**: Solicitud, idea o nueva funcionalidad.
*   **Task**: Una tarea específica de mantenimiento o gestión.

### 2.3. Labels
Se utilizarán `Labels` para indicar diferentes aspectos de las tareas y facilitar su filtrado. Algunos ejemplos son: `bugfix`, `documentation`, `feature`, `testing`.

### 2.4. Estados del Ciclo de Vida
Las tareas pasarán por los siguientes estados, reflejados en las columnas del **GitHub Project**:

1.  **Backlog**: Tareas creadas y pendientes de comenzar.
2.  **In Progress**: Tareas que se están desarrollando activamente.
3.  **Done**: Tareas completadas y mergeadas en la rama de desarrollo o principal.

### 2.5. Roles
*   **Autor**: Quien crea la issue (puede ser cualquier miembro del equipo).
*   **Asignado (Assignee)**: Responsable de ejecutar la tarea técnica.

---

## 3. Flujo de Trabajo (Workflow)
El equipo seguirá el siguiente procedimiento secuencial para abordar cualquier tarea.

### Paso 1: Creación de la Tarea
Toda unidad de trabajo debe nacer como una Issue en GitHub.
1.  Navegar a la pestaña **Issues** > **New Issue**.
2.  Seleccionar la **Template** adecuada (Bug Report o Feature Request).
3.  Cumplimentar la descripción detallada.
4.  Asignar las etiquetas (`Label`) correspondientes.

### Paso 2: Selección y Branching
Cuando un desarrollador esté listo para comenzar una tarea:
1.  Asignarse la Issue a sí mismo en GitHub ("Assignees") si no se asignó durante la creación.
2.  Mover la tarjeta del estado **Backlog** a **In Progress** en el Project Board.
3.  Crear una rama en el repositorio remoto a partir de la rama `trunk`. La nomenclatura de la rama debe seguir el formato:
    *   `feature/nombre-descriptivo-tarea`
    *   `bugfix/nombre-del-fallo`
    *   `hotfix/nombre-del-parche`

### Paso 3: Desarrollo Local
1.  Hacer **checkout** de la rama creada en el entorno local.
2.  Realizar el trabajo técnico necesario.
3.  **Commits**:
    *   Deben seguir la especificación **Conventional Commits** (ej: `feat: añadir login`, `fix: corregir error de cálculo`).
    *   **Pre-commit**: Antes de cada commit, es obligatorio ejecutar los hooks de pre-commit para asegurar que el código pasa los linters y tests básicos, garantizando el flujo correcto de CI:
        ```
        pre-commit run --all-files
        ```

### Paso 4: Integración y Resolución de Conflictos
Una vez finalizado el desarrollo en local:
1.  Traer los últimos cambios de la rama `trunk` remota a tu entorno local:
    ```
    git pull origin trunk
    ```
2.  Si hay conflictos o la rama se ha quedado desactualizada, realizar un **rebase** interactivo o merge para integrar los cambios de `trunk` en tu rama de trabajo (`feature/...`).
3.  Resolver conflictos si existen.
4.  Moverse a la rama `trunk` local y fusionar la rama de trabajo (**merge**).
5.  Subir los cambios a remoto:
    ```
    git push origin trunk
    ```

### Paso 5: Finalización
Si la integración continua (CI) en GitHub Actions finaliza exitosamente tras el push:
1.  Mover la Issue a la columna **Done** en el Project.
2.  Cerrar la Issue.
3.  Borrar la rama de trabajo (`feature/...`) tanto local como remotamente para mantener limpio el repositorio.
