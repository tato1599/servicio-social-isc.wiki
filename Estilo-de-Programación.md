# Estilo de Programación: Reglas de Código (PSR) para Laravel

Para garantizar la mantenibilidad del sistema de gestión de horarios y facilitar la colaboración entre los compañeros del servicio social, seguimos los estándares **PSR-12** y las convenciones oficiales de **Laravel**.

---

## 1. Nomenclatura (Naming Conventions)

Seguir estas reglas es vital para que el código sea predecible y fácil de leer.

| Elemento | Convención | Ejemplo |
| :--- | :--- | :--- |
| **Modelos** | PascalCase (Singular) | `Classroom`, `Schedule`, `Subject` |
| **Controladores** | PascalCase + sufijo `Controller` | `CourseController`, `TeacherController` |
| **Migraciones** | snake_case (Descriptivo) | `2026_01_16_create_buildings_table` |
| **Métodos** | camelCase | `checkScheduleConflict()`, `getAvailableRooms()` |
| **Variables** | camelCase | `$currentDepartment`, `$startTime` |
| **Tablas DB** | snake_case (Plural) | `departments`, `schedules` |
| **Vistas (Blade)** | kebab-case | `edit-schedule.blade.php` |

---

## 2. Reglas de Desarrollo en Laravel

### 2.1. Lógica de Negocio (Fat Models, Skinny Controllers)
* **Controladores:** Su única función es recibir la petición, llamar a la lógica y devolver una respuesta.
* **Services/Actions:** La lógica compleja (como el algoritmo de validación para evitar traslapes de horarios entre `start_time` y `end_time`) debe ir en clases de servicio separadas.

### 2.2. Uso de Eloquent
Se debe priorizar el uso del ORM sobre consultas SQL puras para mantener la seguridad (SQL Injection) y legibilidad.
* **Bien:** `Schedule::where('day_of_week', 1)->with('classroom')->get();`
* **Mal:** `DB::select("SELECT * FROM schedules WHERE...");`

### 2.3. Tipado Estricto (Type Hinting)
Siempre que sea posible, define el tipo de dato que reciben y devuelven tus funciones para evitar errores de ejecución:

```php
public function isRoomAvailable(int $classroomId, string $time): bool 
{
    // Lógica de validación
}