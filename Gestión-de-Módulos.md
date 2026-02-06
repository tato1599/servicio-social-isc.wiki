
# Gestión de Módulos

Esta sección describe la arquitectura modular del sistema, diseñada para separar las funcionalidades académicas de las administrativas o externas de manera eficiente.

## Lógica de Modularización

El sistema utiliza un patrón de diseño desacoplado donde cada funcionalidad se registra de forma independiente. Esto permite que el equipo de desarrollo del club pueda añadir herramientas sin interferir con el núcleo del sistema.

### Componentes de un Módulo

Cada módulo debe cumplir con cuatro pilares fundamentales para mantener el estándar de programación:

1. **Configuración Centralizada:** Registro en el archivo `config/sidebar.php`.
2. **Control de Acceso (Auth):** Definición de permisos mediante *Gates* de Laravel.
3. **Navegación Dinámica:** Uso de componentes Blade para renderizar el sidebar automáticamente.
4. **Estado Activo:** Lógica de detección de URL para feedback visual al usuario.

---

## Guía para añadir un nuevo módulo

Para implementar una nueva funcionalidad, se deben seguir estos pasos técnicos:

### 1. Registro en el Config

Añadir la entrada al array en `config/sidebar.php`. Este es el "punto único de verdad" para la navegación:

```php
[
            'title' => 'Dashboard',
            'icon' => 'home',
            'route' => 'dashboard',
            'active' => 'dashboard*',
            'can' => 'view dashboard',
],

```

### 2. Definición del Permiso

Configurar el nivel de acceso en `AppServiceProvider.php`. Esto asegura que solo los perfiles autorizados (como coordinadores o jefes) visualicen el módulo:

```php
Gate::define('view-dashboard', function ($user) {
    return $user->role === 'admin' || $user->role === 'coordinador';
});

```

---

## Estándares de Desarrollo de Módulos

Se deben seguir estas reglas al trabajar en módulos:

* **Componentización:** Toda la lógica de interfaz debe residir en componentes de Blade o Livewire.
* **Clean Code:** Seguir los estándares PSR definidos en la página de **Estilo de Programación** de esta Wiki.
* **Seguridad:** Ningún módulo debe ser accesible vía URL si el usuario no tiene el permiso correspondiente (`middleware('can:...')`).
