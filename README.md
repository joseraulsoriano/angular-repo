# angular_general — monorepo Angular (y backends relacionados)

Carpeta única con **varios proyectos** de front (Angular) y, donde aplica, APIs en Python/Django. Pensado para publicarse en **un solo repositorio** en GitHub.

## Nombre del repositorio en GitHub

En GitHub el nombre del repo **solo puede usar** letras, números, `.`, `-` y `_` (no admite `@`).

Equivalente práctico a `repo-angular-@angular_general`:

**`repo-angular-angular-general`**

(o `angular-general`, `universidad-angular-general`, etc., siempre sin `@`).

## Contenido

| Ruta | Tipo | Descripción breve |
|------|------|-------------------|
| `optativas/Ducati-Punto/ducati-app/` | Angular (solo front) | Ejercicio de réplica de diseño y **assets**; sin backend. |
| `optativas/front/campus-forum/` | Angular (front principal aquí) | Foro universitario; el **front** es lo prioritario. Backend de referencia en `optativas/back/`. |
| `angular/ProductStoreApp/` | Angular | Tienda de productos (servicios y vistas). |
| `angular/sistema-escolar-webapp/` | Angular | Webapp del sistema escolar (pantallas, servicios). |
| `angular/crud_escolar_api/` | Django | API REST del sistema escolar (MySQL / DRF). |

Cada subproyecto con `package.json` o `requirements.txt` tiene su propio README con detalles de ejecución.

## Requisitos generales

- **Node.js** (recomendado LTS 20+) para todas las apps Angular.
- **Python 3** + entorno virtual para los proyectos Django, según cada README.

## Publicar todo esto en un solo repo de GitHub

1. En GitHub: **New repository** → nombre por ejemplo `repo-angular-angular-general` (sin `@`).
2. En tu máquina, sitúate en esta carpeta (`angular_general`), no dentro de un subrepo suelto:

   ```bash
   cd angular_general
   ```

3. **Un solo historial Git**: si alguna subcarpeta ya tiene su propia carpeta `.git` (por ejemplo `optativas/.git`) y quieres que **todo** viva en el repo nuevo, haz copia de seguridad de ese subrepo y luego **elimina** esa carpeta `.git` anidada; si no, GitHub solo verá un submódulo vacío o un enlace roto.

   ```bash
   # Ejemplo (solo si entiendes que pierdes el historial local de esa subcarpeta aquí):
   # rm -rf optativas/.git
   ```

4. Inicializa o reutiliza Git en la **raíz** de `angular_general`:

   ```bash
   git init
   git add .
   git commit -m "Monorepo angular_general: front Ducati, CampusForum, ProductStore, sistema escolar y API"
   git branch -M main
   git remote add origin git@github.com:TU_USUARIO/repo-angular-angular-general.git
   git push -u origin main
   ```

5. Comprueba que la raíz tenga el `.gitignore` de este monorepo (evita subir `node_modules`, `dist`, `venv`, cachés de Angular, etc.).

## CI

En `.github/workflows/` hay un workflow que ejecuta `npm ci` y `npm run build` en cada aplicación Angular listada, para validar cambios en pull request y en `main`.
