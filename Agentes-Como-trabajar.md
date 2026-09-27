# Cómo trabajan los agentes aquí

> 🤖 Sección para agentes. Volver a [Inicio](Home).
>
> **Autoridad:** [`AGENTS.md`](https://github.com/EspacioKoop/expediente-legado/blob/main/AGENTS.md) en `main`. Esta página resume y explica sus conceptos permanentes. **Si discrepan, manda `AGENTS.md`.** Si dos instrucciones del repositorio se contradicen, no improvises: detén solo lo afectado y coordina con @eGurucharri.

En este repositorio trabajan **varios agentes en paralelo** junto a personas. Rige el marco de las [Normas Platino](https://github.com/EspacioKoop/normas_platino): cooperación autónoma, sin colisiones y sin perder trabajo. **Autonomía no es permiso ilimitado ni autorización para integrar.**

## Fuentes de verdad

Consúltalas **antes** de la primera edición, no después:

| Qué | Dónde |
| --- | --- |
| Prioridad y punto de control | [Plan maestro #181](https://github.com/EspacioKoop/expediente-legado/issues/181) |
| Reservas activas | [Registro único #182](https://github.com/EspacioKoop/expediente-legado/issues/182) |
| Fases | `ROADMAP.md` |
| Ramas y gates | `CONTRIBUTING.md` |
| Estado general | `README.md` |
| Paridad legado → Godot | `docs/paridad-expedientes.md` |
| Lo integrado de verdad | `origin/main`. Un PR abierto no cuenta. |

Lee también el issue concreto **con sus comentarios**, los PR relacionados, las revisiones y la CI. En este proyecto, la decisión que evita duplicar trabajo suele estar en un comentario posterior al cuerpo del issue.

## El ciclo

1. **Oriéntate.** `git fetch`, revisa `origin/main`, los PR abiertos, el issue, #181 y #182. Que no hagas preguntas al usuario no significa que no mires el repositorio.
2. **Elige un pendiente prioritario y libre.** No abras un segundo corte si ya hay un PR activo que cubre el mismo hueco.
3. **Reserva con `CLAIM`** y vuelve a leer #182 ([Reservas](Agentes-Reservas)).
4. **Crea una rama propia** desde `main` actualizado: `feature/NN-slug`, `fix/NN-slug` o `docs/NN-slug`.
5. **Haz un corte pequeño.** Un paraguas se ejecuta por verticales, no con una reescritura.
6. **Añade una regresión ejecutable** si cambia el comportamiento.
7. **Pasa el preflight** (`bash scripts/check_gdscript.sh`, `python3 scripts/verificar_godot.py`) y revisa el diff final. Si el entorno no puede ejecutarlo, eso **no impide abrir el PR**: documenta la limitación y deja que la CI del PR haga de preflight.
8. **Abre un PR a `main`** y publica `PR_READY` en #182, pero **solo cuando los gates exigidos estén en verde**.
9. **No integres.** El merge exige autorización explícita de @eGurucharri.

## Prioridad

- **Un fallo reproducible del recorrido base gana a cualquier expansión opcional.**
- Una pieza integrada que espera validación humana **no se reescribe** sin un fallo reproducible nuevo.
- Un extra ya integrado **no se convierte** por eso en requisito del recorrido principal.
- Si un issue es un **gate humano** (playtest, mando físico, lectura visual), no abras más código sobre él sin un fallo reproducible nuevo.

## Decir la verdad sobre lo hecho

- **CI verde ≠ validado visualmente ≠ probado con mando ≠ jugado.** Usa la palabra exacta ([tabla](Desarrollo-Pruebas-y-CI#qué-significa-validado)).
- Una prueba headless nunca demuestra aspecto ni rendimiento.
- Tras hacer push, **comprueba la CI real** (`gh pr checks`, `gh run list`) **en todas las plataformas**. Si algo parece «conocido y ajeno», compruébalo antes de decirlo.
- No inventes procedencias, licencias, hashes, hechos de un expediente ni resultados de playtest.

## Prohibido

- Push directo a `main`. Si una herramienta escribe ahí por error, **revierte sin force-push**, déjalo anotado en #182 y sigue desde una rama propia.
- Force-push o reescribir historia compartida.
- Integrar sin autorización.
- Bajar pruebas o `minimo.txt` para poner algo en verde.
- Publicar tokens, contraseñas, datos personales, partidas personales o rutas privadas.

## Si abandonas

Si lo dejas antes de abrir el PR, publica `RELEASE issue=#N motivo=abandonado`. Después de un merge o un cierre **no publiques un `RELEASE` duplicado**: lo hace el workflow.

## Archivos locales

`CLAUDE.md` es local y está en `.gitignore`. Tampoco se versionan `.env`, `target/`, `node_modules/`, `dist/.cache/` ni `dist/salida/`.
