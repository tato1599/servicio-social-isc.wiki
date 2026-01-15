# Guía de Commits: Convenciones del Proyecto

Para mantener un historial de Git limpio, trazable y fácil de entender para todos los colaboradores, seguimos el estándar de **Conventional Commits**.

## 1. Estructura del Mensaje
Cada commit debe seguir este formato:
`<tipo>(<alcance>): <descripción corta>`

* **Tipo:** La intención del cambio.
* **Alcance (Scope):** (Opcional) El módulo o tabla de la DB afectada.
* **Descripción:** Breve, en tiempo presente y comenzando en minúscula.

---

## 2. Tipos de Commit

| Tipo | Descripción | Ejemplo |
| :--- | :--- | :--- |
| **feat** | Una nueva característica o funcionalidad. | `feat(auth): implementar login con jetstream` |
| **fix** | Corrección de un error o bug. | `fix(schedules): corregir traslape en horas nocturnas` |
| **docs** | Cambios solo en la documentación (Wiki o README). | `docs(db): actualizar diccionario de datos` |
| **style** | Cambios de formato (espacios, comas) sin afectar lógica. | `style(ui): ajustar padding en tabla de horarios` |
| **refactor**| Código que no corrige un error ni añade funcionalidad. | `refactor(db): optimizar consulta de maestros por depto` |
| **test** | Añadir o corregir pruebas unitarias. | `test(courses): validar capacidad de salones` |
| **chore** | Tareas de mantenimiento (dependencias, archivos .gitignore). | `chore(deps): actualizar dependencias de laravel` |

---

## 3. Alcances Sugeridos (Scopes)
Dado que nuestro sistema está modularizado, intenta usar los siguientes alcances para identificar rápido el área afectada:
* `db`: Cambios en migraciones o esquemas DBML.
* `ui`: Cambios en la interfaz de usuario (Blade/CSS).
* `api`: Endpoints de datos.
* `auth`: Usuarios y permisos.
* `infra`: Relacionado con edificios y salones.
* `logic`: Algoritmos de validación de horarios.

---

## 4. Buenas Prácticas

1.  **Commits Atómicos:** Realiza commits pequeños que hagan una sola cosa. No mezcles "corregir login" y "crear tabla de edificios" en el mismo commit.
2.  **Mensajes Claros:** Evita mensajes genéricos como `fix stuff` o `cambios finales`.
3.  **Idioma:** Se recomienda el uso de **español** para la descripción (o inglés si se prefiere uniformidad técnica), pero siempre manteniendo la consistencia.

---

## 5. Ejemplos Reales del Proyecto

* `feat(db): crear tablas iniciales para infraestructura y academia`
* `fix(ui): corregir error de visualización en el calendario semanal`
* `docs(wiki): añadir guía de convenciones de git`
* `feat(logic): implementar validación de duplicados en tabla schedules`