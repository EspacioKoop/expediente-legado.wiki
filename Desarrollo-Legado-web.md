# El legado web

> 🛠️ Sección para desarrolladores. Volver a [Inicio](Home).

SIGA-98 nació como **aplicación web** (Spring Boot + Thymeleaf) y se está reescribiendo en **Godot 4** para distribuirse sin servidor. El código web vive en `backend/`.

## Qué papel tiene hoy

- Es **referencia histórica**: de ahí salieron los casos (`DataSeeder` → `godot/datos/casos.json`) y buena parte de las reglas (hotspots, cartas ocultas, progreso), portadas con el nombre del test Java original en un comentario.
- Sigue siendo **ejecutable** y tiene su propia CI (`backend-legacy.yml`).
- **Todo lo nuevo va en Godot.** El backend no recibe funcionalidades de juego.

## Paridad

Los documentos `docs/paridad-*.md` responden a una pregunta concreta: *¿qué existía en el legado y cómo está representado ahora en Godot?* Cada comportamiento se clasifica como:

- **Portada**: existe en Godot con la misma función esencial.
- **Sustituida**: la función existe mediante una mecánica nueva documentada.
- **Pendiente**: existe en el legado o en los datos, pero aún no tiene una forma jugable equivalente.
- **Descartada**: se decidió explícitamente no portarla, y la decisión está enlazada.

Que exista un módulo o un campo de datos **no** basta para decir que algo está portado: hace falta un flujo jugable.

## Levantarlo

```bash
cp .env.example .env
docker compose up --build
```

- Aplicación: <http://localhost:1998>
- Adminer: <http://localhost:1999>

Las pruebas están en [Pruebas y CI](Desarrollo-Pruebas-y-CI). Los E2E de navegador (`*E2E`) quedan fuera del `mvn test` normal y se lanzan explícitamente contra la aplicación levantada.

## Stack

Java 25, Spring Boot 3, Spring Data JPA, Spring Security, Thymeleaf, Bootstrap 5, Vitest y Playwright. MySQL 8 en desarrollo y H2 en el standalone (`bash dist/empaquetar-alpha.sh`).

## Acceso a casos

Si tocas el backend, valida el acceso al caso **y** que cada entidad hija pertenezca a ese caso. Un `casoId` en la ruta no basta.
