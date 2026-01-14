# Estrategia de Diseño UX/UI - Sistema de Gestión de Horarios

Este documento define las directrices de diseño para la interfaz de usuario, asegurando que la gestión de los datos definidos en el [Diccionario de Datos](https://github.com/tato1599/servicio-social-isc/wiki/Arquitectura-de-Datos#diccionario-de-datos) sea intuitiva, rápida y libre de errores humanos.

---

## 1. Principios de Diseño
* **Visibilidad de Conflictos:** El sistema debe alertar proactivamente si un `teacher_id` o `classroom_id` tiene colisiones de tiempo (`start_time`, `end_time`).
* **Jerarquía de Información:** Priorizar la visualización por departamento, pero manteniendo la transparencia en el uso de edificios compartidos.
* **Reducción de Carga Cognitiva:** Uso de selectores inteligentes para filtrar `subjects` por `semester`.

---

## 2. Flujos de Usuario (User Flows)

### A. Configuración Inicial (Setup)
1. **Infraestructura:** El administrador registra `buildings` y sus respectivos `classrooms`.
2. **Carga Académica:** El coordinador de cada `department_id` registra `teachers` y `subjects`.

### B. Creación de Horarios (Core Flow)
1. El usuario selecciona un curso existente de la tabla `courses`.
2. El sistema muestra la disponibilidad del maestro vinculado (`teacher_id`).
3. El usuario elige un `classroom_id` y define el `day_of_week` y rango de horas.
4. El sistema valida contra la tabla `schedules` y guarda el registro.

---

## 3. Componentes de la Interfaz (UI Elements)

### 3.1. Dashboard de Conflictos
Panel lateral que muestra alertas en tiempo real:
* **Conflicto de Salón:** Si el salón $X$ está ocupado el lunes a las 08:00.
* **Conflicto de Docente:** Si el docente $Y$ ya tiene un curso asignado en ese horario.

### 3.2. Calendario de Gestión (The Grid)
Una matriz visual donde:
* **Eje X:** Días de la semana (`day_of_week`: 1-6).
* **Eje Y:** Tiempo (`start_time` - `end_time`) en bloques de 1 hora.
* **Celdas:** Cada bloque mostrará el `subject.name`, el `teacher.name` y el `group_code`.

### 3.3. Formularios Inteligentes
* **Selector de Materias:** Filtrado automático por `department_id` del usuario logueado.
* **Validación de Capacidad:** Mostrar un indicador visual si el número esperado de alumnos supera la `capacity` del `classroom_id` seleccionado.

---

## 4. Mapa de Colores y Estados
Para facilitar la lectura rápida de la programación académica:

| Estado | Color | Significado |
| :--- | :--- | :--- |
| **Normal** | Azul / Gris | Clase programada sin conflictos. |
| **Conflicto** | Rojo | Traslape de horario o espacio. |
| **Seleccionado** | Amarillo | Bloque en edición actual. |
| **Sugerencia** | Verde | Espacio disponible recomendado por el sistema. |

---

## 5. Prototipado de Pantallas Sugeridas

1.  **Vista de Lista de Cursos:** Un resumen de la tabla `courses` indicando cuáles ya tienen horario asignado y cuáles están pendientes.
2.  **Vista de Ocupación por Edificio:** Una vista administrativa para ver cómo se están utilizando los `buildings` en tiempo real.
3.  **Perfil de Coordinador:** Basado en `users`, permite gestionar la `profile_photo_path` y ver estadísticas del departamento.

---

## 6. Pantallas de diseño (Prototipo)

![dashboard](https://github.com/tato1599/servicio-social-isc/blob/main/assets/dashboard.png)

*Última actualización: Enero 2026*