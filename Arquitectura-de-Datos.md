# Arquitectura de Datos
Esta sección describe la estructura de la base de datos y la lógica de persistencia del sistema. El diseño está orientado a soportar múltiples departamentos de manera aislada, compartiendo una infraestructura común de edificios y salones.

# Modelo Entidad-Relación (Prototipo)

![Modelo E-R del Sistema](https://github.com/tato1599/servicio-social-isc/blob/main/assets/Db.png)

# Estructura DBML (Definición)

Utilizamos el estándar DBML (Database Markup Language) para definir las relaciones. Este código puede ser importado en herramientas como dbdiagram.io para generar esquemas visuales actualizados.

```

// --- Sistema de Gestión de Horarios Multi-Departamento ---

Table users {
  id integer [primary key]
  name varchar
  email varchar [unique]
  password varchar
  department_id integer [ref: > departments.id] // Para saber a qué depto pertenece el coordinador
  profile_photo_path varchar
  created_at timestamp
}

Table departments {
  id integer [primary key]
  name varchar // Ej: Ingeniería en Sistemas
  code varchar [unique] // Ej: ISC
  created_at timestamp
}

Table teachers {
  id integer [primary key]
  name varchar
  department_id integer [ref: > departments.id]
  created_at timestamp
}

Table buildings {
  id integer [primary key]
  name varchar // Ej: Edificio 700, Edificio Administrativo
}

Table classrooms {
  id integer [primary key]
  name varchar // Ej: 701, 106
  capacity integer
  building_id integer [ref: > buildings.id]
}

Table subjects {
  id integer [primary key]
  code varchar [unique] // Ej: 2EA, 4EF
  name varchar
  semester integer
  department_id integer [ref: > departments.id]
}

// Un curso es la materia asignada a un maestro y un grupo
Table courses {
  id integer [primary key]
  subject_id integer [ref: > subjects.id]
  teacher_id integer [ref: > teachers.id]
  group_code varchar // Ej: 'A', 'B'
  period varchar // Ej: 'Aug-Dec 2026'
}

// Los horarios detallan cuándo y dónde ocurre cada curso
Table schedules {
  id integer [primary key]
  course_id integer [ref: > courses.id]
  classroom_id integer [ref: > classrooms.id]
  day_of_week integer [note: '1: Mon, 6: Sat']
  start_time time
  end_time time
}

```

# Diccionario de Datos

Este documento detalla la estructura, tipos de datos y propósitos de cada tabla dentro del sistema de gestión de horarios multi-departamento.

---

## 1. Módulo de Organización

### Tabla: `departments` (Departamentos)
Almacena las divisiones académicas que gestionan sus propios recursos y materias.

| Campo | Tipo | Nulidad | Descripción |
| :--- | :--- | :--- | :--- |
| `id` | Integer (PK) | NOT NULL | Identificador único del departamento. |
| `name` | Varchar | NOT NULL | Nombre completo (Ej: Ingeniería en Sistemas Computacionales). |
| `code` | Varchar | UNIQUE | Siglas o clave corta (Ej: ISC, II, LADE). |
| `created_at` | Timestamp | NULL | Registro de creación (Laravel standard). |

### Tabla: `users` (Usuarios / Coordinadores)
Gestión de accesos mediante **Jetstream**, vinculados a un departamento específico.

| Campo | Tipo | Nulidad | Descripción |
| :--- | :--- | :--- | :--- |
| `id` | Integer (PK) | NOT NULL | ID del usuario. |
| `name` | Varchar | NOT NULL | Nombre del coordinador. |
| `email` | Varchar | UNIQUE | Correo institucional (usado para login). |
| `password` | Varchar | NOT NULL | Hash de la contraseña. |
| `department_id` | Integer (FK) | NOT NULL | Referencia al departamento que gestiona. |
| `profile_photo_path`| Varchar | NULL | Ruta de la imagen de perfil (Jetstream). |

---

## 2. Módulo de Infraestructura

### Tabla: `buildings` (Edificios)
Nivel jerárquico superior para la ubicación física dentro del campus.

| Campo | Tipo | Nulidad | Descripción |
| :--- | :--- | :--- | :--- |
| `id` | Integer (PK) | NOT NULL | ID del edificio. |
| `name` | Varchar | NOT NULL | Nombre o número (Ej: Edificio 700). |

### Tabla: `classrooms` (Salones)
Espacios físicos donde se imparten las sesiones académicas.

| Campo | Tipo | Nulidad | Descripción |
| :--- | :--- | :--- | :--- |
| `id` | Integer (PK) | NOT NULL | ID del salón. |
| `name` | Varchar | NOT NULL | Nombre o número del aula (Ej: 701, Aula Modelo). |
| `capacity` | Integer | NOT NULL | Capacidad máxima de alumnos. |
| `building_id` | Integer (FK) | NOT NULL | Referencia al edificio donde se ubica. |

---

## 3. Módulo Académico

### Tabla: `teachers` (Maestros)
Catálogo de docentes adscritos a los departamentos.

| Campo | Tipo | Nulidad | Descripción |
| :--- | :--- | :--- | :--- |
| `id` | Integer (PK) | NOT NULL | ID del maestro. |
| `name` | Varchar | NOT NULL | Nombre completo del docente. |
| `department_id` | Integer (FK) | NOT NULL | Departamento al que pertenece. |

### Tabla: `subjects` (Materias)
Catálogo de asignaturas vigentes en los planes de estudio.

| Campo | Tipo | Nulidad | Descripción |
| :--- | :--- | :--- | :--- |
| `id` | Integer (PK) | NOT NULL | ID de la materia. |
| `code` | Varchar | UNIQUE | Clave de la asignatura (Ej: 2EA). |
| `name` | Varchar | NOT NULL | Nombre de la materia. |
| `semester` | Integer | NOT NULL | Semestre al que pertenece. |
| `department_id` | Integer (FK) | NOT NULL | Departamento que imparte la materia. |

---

## 4. Módulo de Programación (Core)

### Tabla: `courses` (Cursos / Grupos)
Representa la asignación de una materia a un maestro y un grupo específico.

| Campo | Tipo | Nulidad | Descripción |
| :--- | :--- | :--- | :--- |
| `id` | Integer (PK) | NOT NULL | ID de la instancia de clase. |
| `subject_id` | Integer (FK) | NOT NULL | Materia vinculada. |
| `teacher_id` | Integer (FK) | NOT NULL | Maestro vinculado. |
| `group_code` | Varchar | NOT NULL | Identificador de grupo (Ej: A, B). |
| `period` | Varchar | NOT NULL | Ciclo escolar (Ej: AD2024). |

### Tabla: `schedules` (Horarios)
Define el tiempo y lugar exacto de cada sesión de los cursos. **Tabla clave para validación de conflictos.**

| Campo | Tipo | Nulidad | Descripción |
| :--- | :--- | :--- | :--- |
| `id` | Integer (PK) | NOT NULL | ID del registro de horario. |
| `course_id` | Integer (FK) | NOT NULL | Referencia al curso (Materia-Maestro-Grupo). |
| `classroom_id` | Integer (FK) | NOT NULL | Salón asignado. |
| `day_of_week` | Integer | NOT NULL | 1 (Lunes) a 6 (Sábado). |
| `start_time` | Time | NOT NULL | Hora de inicio. |
| `end_time` | Time | NOT NULL | Hora de fin. |