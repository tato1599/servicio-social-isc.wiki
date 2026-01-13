# Especificación de Requerimientos

Esta página define las necesidades funcionales y los flujos de interacción del **Sistema de Gestión de Horarios**. El objetivo primordial es transformar las peticiones académicas de los departamentos en una programación física optimizada y libre de conflictos.

## Objetivo del Sistema
Automatizar la asignación de espacios físicos (salones y laboratorios) basándose en la demanda de grupos, la disponibilidad docente y las restricciones de infraestructura, centralizando la toma de decisiones para garantizar la integridad institucional.

---

## Casos de Uso General

El siguiente diagrama detalla las facultades de cada rol dentro de la plataforma y cómo interactúan con las funciones del motor de horarios.

![casos de uso](https://github.com/tato1599/servicio-social-isc/blob/main/assets/casosdeuso.png)
> *Figura 1: Diagrama de Casos de Uso definiendo los límites de acceso por rol.*

---

## Roles y Actores

Para asegurar un flujo de trabajo ordenado, el sistema define tres niveles de acceso claramente diferenciados:

### 1. Administrador Central (Planeación / Sistemas)
Es el "dueño" del proceso técnico de asignación.
* **Responsabilidades:** Configurar el catálogo global de infraestructura, ejecutar el motor de asignación automática, resolver conflictos manuales y publicar el horario oficial.

### 2. Coordinador de Departamento
Actúa como el **solicitante de recursos**.
* **Responsabilidades:** Cargar la plantilla de materias y docentes de su área, subir la demanda de grupos (vía Excel o manual) y consultar la asignación final de su departamento para validación.

### 3. Maestro (Usuario Final)
Es el **consumidor** de la información mediante su portal personal (Jetstream).
* **Responsabilidades:** Consultar su horario individual, identificar la ubicación física de sus sesiones y exportar su carga académica en formato PDF.

---

## Reglas de Negocio Críticas

El éxito del software depende del cumplimiento estricto de las siguientes validaciones:

* **Exclusividad de Salón:** Ningún salón puede albergar dos grupos en el mismo bloque horario.
* **Integridad Docente:** Un maestro no puede estar asignado a dos espacios físicos simultáneamente.
* **Aptitud de Espacio:** Las materias técnicas deben priorizar salones con el equipamiento necesario (Laboratorios).
* **Capacidad Garantizada:** El número de alumnos proyectado no debe exceder la capacidad física del aula asignada.