# Proyectos Angular

Carpeta que contiene proyectos desarrollados con Angular y su backend correspondiente en Django.

## Proyectos

### 🔧 crud_escolar_api
API REST desarrollada con Django para gestionar un sistema escolar. Incluye endpoints para alumnos, maestros, eventos académicos y estadísticas.

**Tecnologías:** Django, MySQL, Django REST Framework

### 🛒 ProductStoreApp
Aplicación de tienda de productos desarrollada con Angular. Permite gestionar productos con un sistema de servicios y vistas organizadas.

**Tecnologías:** Angular 19, TypeScript, Angular Services

### 🏫 sistema-escolar-webapp
Aplicación web completa del sistema escolar desarrollada con Angular. Interfaz completa para gestión de alumnos, maestros, eventos y más.

**Tecnologías:** Angular 16, TypeScript, SCSS

## Estructura

```
angular/
├── crud_escolar_api/        # Backend Django
│   ├── crud_escolar_api/    # Configuración Django
│   ├── models.py            # Modelos de datos
│   ├── views/               # Vistas de la API
│   └── serializers.py       # Serializadores DRF
├── ProductStoreApp/         # Tienda de productos Angular
│   └── src/app/
│       ├── services/        # Servicios de productos
│       └── views/           # Vistas de la aplicación
└── sistema-escolar-webapp/  # Sistema escolar Angular
    └── src/app/
        ├── screens/         # Pantallas principales
        ├── services/        # Servicios
        └── partials/        # Componentes parciales
```

## Requisitos

- Node.js 14.x o superior (para Angular)
- Python 3.5+ (para Django)
- MySQL 5.7+ o MySQL 8.0+
- npm o yarn

