# Primeros pasos

> 🛠️ Sección para desarrolladores. Volver a [Inicio](Home).

## Qué hay en el repositorio

| Carpeta | Qué es |
| --- | --- |
| `godot/` | **El juego vivo.** Godot 4, GDScript. Aquí se hace todo lo nuevo. |
| `backend/` | La versión web original (Spring Boot). Es referencia histórica y ejecutable, en migración. Ver [Legado web](Desarrollo-Legado-web). |
| `docs/` | Decisiones, auditorías de paridad, investigación y evidencias. Su índice es `docs/README.md`. |
| `scripts/` | Verificadores, lanzadores de playtest y regresiones en Python. |
| `gbc/`, `godot/native/` | ROMs propias de Game Boy y la GDExtension del emulador. |
| `dist/` | Empaquetado standalone del legado web. |

## Clonar

Los binarios (texturas, mallas, audio, tipografías) van en **Git LFS**:

```bash
git lfs install
git clone https://github.com/EspacioKoop/expediente-legado.git
```

Si ya clonaste sin LFS: `git lfs install && git lfs pull`.

## Motor

Usa **exactamente la línea de Godot** que declara `.godot-version`. Con otra versión aparecen fallos de importación y de API que no vienen del código, y tapan los fallos reales. El proyecto usa el renderer **Forward+** y un viewport de referencia de **1920×1080**.

Para abrirlo, abre `godot/project.godot` en el editor. La escena principal es `res://escenas/inicio.tscn`.

## Preparar el entorno

Algunas pruebas arrancan el emulador GB/GBC, que es una GDExtension nativa, y necesitan las ROMs propias compiladas. Una sola orden, idempotente, lo deja todo listo:

```bash
bash scripts/preparar_entorno.sh
```

Sin esto, esas pruebas **se saltan avisando**. Con `SIGA98_EXIGIR_EXTENSION=1` el salto cuenta como fallo, que es como funciona la CI.

## Comprobar que todo va

```bash
bash scripts/check_gdscript.sh      # gdformat + gdlint + suite Python
python3 scripts/verificar_godot.py  # importa, ejecuta la suite y recorre escenas reales
```

Más detalle en [Pruebas y CI](Desarrollo-Pruebas-y-CI).

## Jugar la build de `main` sin compilar

`bash scripts/playtest.sh` descarga y ejecuta la última alpha publicada. Ver [Instalar la alpha](Jugar-Instalar-la-alpha).

## Antes de tu primer cambio

Lee el [Flujo de contribución](Desarrollo-Flujo-de-contribucion). Aquí trabajan personas y agentes a la vez, y el proyecto tiene reglas para no pisarse: reservas, ramas propias y autorización de merge.
