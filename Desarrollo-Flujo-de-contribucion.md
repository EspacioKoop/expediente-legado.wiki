# Flujo de contribución

> 🛠️ Sección para desarrolladores. Volver a [Inicio](Home). La norma completa está en [CONTRIBUTING.md](https://github.com/EspacioKoop/expediente-legado/blob/main/CONTRIBUTING.md); esto es un resumen.

El proyecto sigue las [Normas Platino](https://github.com/EspacioKoop/normas_platino): varias personas y agentes cooperan sin pisarse ni perder trabajo. La meta no es hacer muchos cambios a la vez, sino avanzar **sin afirmar más de lo que se ha probado**.

## La regla de oro

**Nunca se trabaja directamente sobre `main`.** Todo cambio entra por rama y Pull Request, y solo se integra con **autorización explícita de @eGurucharri**. Tampoco se reescribe historia compartida (nada de force-push).

## Paso a paso

1. **Ponte al día.** Mira `main`, el issue, *sus comentarios* (muchas decisiones están ahí, no en el cuerpo), los PR relacionados, el [plan maestro #181](https://github.com/EspacioKoop/expediente-legado/issues/181) y las [reservas #182](https://github.com/EspacioKoop/expediente-legado/issues/182).
2. **Reserva** las rutas que vas a tocar con un `CLAIM` en #182 (ver [Reservas](Agentes-Reservas)). Es obligatorio para los archivos compartidos y para los agentes.
3. **Crea una rama** desde `main` actualizado:
   - `feature/NN-slug` para funcionalidad;
   - `fix/NN-slug` para correcciones;
   - `docs/NN-slug` para documentación.

   `NN` es el número del issue. Si no hay issue, créalo antes.
4. **Haz un cambio pequeño.** Un issue paraguas se resuelve por partes, no con una reescritura total.
5. **Añade pruebas** si cambia el comportamiento.
6. **Pasa los gates** ([Pruebas y CI](Desarrollo-Pruebas-y-CI)).
7. **Abre el PR contra `main`** y explica qué cubre y qué deja fuera.
8. **Espera a la CI y a la revisión.** Que el PR esté listo no autoriza el merge.

Usa `Closes #N` solo si el PR resuelve el issue entero. Si es una entrega parcial, usa `Refs #N` y explica lo que falta.

## Commits

En español, con prefijo y el número del issue:

```text
feat: relacionar folios desde el visor (#286)
fix: usar la fase real trayecto en la calle (#277)
docs: actualizar el punto de control (#354)
```

## Archivos compartidos

Estos archivos los toca mucha gente y se reservan expresamente:

- `README.md`, `AGENTS.md`, `CONTRIBUTING.md`, `ROADMAP.md`;
- `godot/datos/textos.csv`, `godot/datos/casos.json`;
- `godot/pruebas/pruebas.gd`, los módulos que invoca y `godot/pruebas/minimo.txt`;
- `scripts/verificar_godot.py`.

Reservar un issue **no** da derecho a tocar todos los archivos que ese issue podría necesitar.

## Dónde va cada tipo de documentación

| Si cambia… | Actualiza… |
| --- | --- |
| Estado, arquitectura o instalación | `README.md` |
| Reglas para agentes, reservas o trampas | `AGENTS.md` |
| Ramas, gates o revisión | `CONTRIBUTING.md` |
| Fases de fondo | `ROADMAP.md` |
| La prioridad vigente | #181 |
| La paridad legado → Godot de SIGA | `docs/paridad-expedientes.md` |
| Un concepto permanente explicado para humanos o agentes | esta wiki |

No copies la lista de issues en los documentos. Enlaza el issue dueño y separa siempre **lo integrado**, **lo que falta por validar** y **las propuestas**.

## Convenciones de código

- Comentarios y nombres **en español**, como el código que ya existe.
- Explica el *por qué* cuando no sea obvio. No narres la línea siguiente.
- GDScript con **tabuladores**, en el orden de definiciones que acepta `gdlint`. Una `static var` es una variable: no se nombra en MAYÚSCULAS.
- Si Godot genera el `.uid` de un guion nuevo, versiónalo junto al guion.
- Java: sin Mockito. Los dobles usan `java.lang.reflect.Proxy`. Checkstyle, PMD y SpotBugs son gates, no sugerencias.

## Prohibido en cualquier caso

- Bajar pruebas para poner algo en verde.
- Publicar tokens, contraseñas, datos personales, partidas personales o rutas privadas.
- Inventar procedencias, licencias, hashes, hechos de un expediente o resultados de playtest.
