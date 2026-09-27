# Arquitectura del juego

> 🛠️ Sección para desarrolladores. Volver a [Inicio](Home).

Esta página explica **ideas estables**. Cada guion documenta su propio *por qué* en la cabecera (`##`). Si algo de aquí choca con el código, manda el código.

## Principio: contratos pequeños, escenas finas

La lógica se escribe como **contratos puros**: `RefCounted` o funciones estáticas que reciben estado y devuelven estado, sin nodos ni disco. Se prueban sin abrir una escena. Las escenas y los controladores solo **conectan** esos contratos con lo que se ve.

Un ejemplo: `Jornada` no sabe qué hay en ninguna sala. `EspaciosCatalogo` sí lo sabe. `dia_app.gd` solo une una cosa con la otra.

La regla tiene una consecuencia: **un sistema nuevo consume el estado que ya existe; no crea otro**. No hay una segunda `Partida`, otro sistema de diálogo, otro emulador ni una «alineación» global paralela.

## Piezas centrales

| Pieza | Responsabilidad |
| --- | --- |
| `Jornada` (`guion/jornada.gd`) | Máquina de estados del día: fases, reloj, acciones, dinero, gato, alquiler. Solo eso. |
| `Partida` (`guion/partida.gd`) | Persistencia en `user://partida.json`: escritura atómica, versionado y apartar a `.roto` lo que no se puede leer. |
| `EspaciosCatalogo` | Qué se monta en cada fase. Añadir una fase es añadir una entrada, no tocar el motor. |
| `dia_app.gd` y la cadena `dia_*` | La pantalla que hila el día: monta el espacio de la fase, escucha sus salidas y avanza la jornada. |
| `HUDLayer` | Única jerarquía de interfaz: interacción, tutorial, diálogo y modales. |
| `EscritorioSiga` | Shell de ventanas de 1998 del puesto: foco, orden Z, barra de tareas. No sabe qué aplicaciones contiene. |
| `Prometeo` | La segunda capa: logros, tarot, vidas, ideología y duelo. Es lógica pura: no guarda nada. |
| `PreferenciasSiga` | Acciones semánticas, remapeo y preferencias. Nunca guarda partida. |
| `Azar` | Todo lo que se sortea sale de la **semilla de la partida**, nunca de `randi()` global. |

## Las fases

`Jornada.FASES` es `["archivo", "trayecto", "casa", "sueño"]`. La calle se llama **`trayecto`**. Un `fase == "calle"` nunca se cumple y deja muerto el código que dependa de él.

## La cadena `dia_*`

Muchas capacidades del día se añaden como una **cadena de herencia** de `dia_*_app.gd`, donde cada eslabón extiende al anterior. Otras son **controladores hijos** (`extends Node`) que se montan dentro del día. Por eso una capacidad puede heredarse de forma indirecta: una prueba debe comprobar el contrato, no que una clase herede directamente de otra.

## Datos, no código

- **Casos:** `godot/datos/casos.json`, con su variante en inglés `casos.en.json`. Salieron del `DataSeeder` del legado mediante `datos/extraer.mjs`.
- **Texto visible:** claves en `godot/datos/textos.csv`, que se leen con `tr()`. No se escriben cadenas visibles directamente en GDScript, salvo frases que deben coincidir literalmente con un documento.
- **Catálogos de sistemas:** JSON en `godot/datos/` (Prometeo, anexos, análisis documental, mitologías…).
- **La partida guarda ids y banderas**, nunca copias del texto de los catálogos.

## Entrada

Se usan siempre **acciones semánticas** (`interactuar`, `cancelar`, `inventario`, `mover_*`…) y `PreferenciasSiga`, nunca teclas fijas. `ui_accept` y `ui_cancel` son solo adaptadores para los `Control` nativos.

## Audio

Tres responsabilidades separadas:

- **`Sonido`**: efectos puntuales.
- **`Musica`**: momentos dramáticos.
- **Ambiente continuo**: capas por espacio, hora y estado.

`MezclaAudio` expone los tres buses al jugador. No resuelvas un sonido concreto mezclando responsabilidades.

## Investigación: nunca inventar hechos

Relacionar folios, anotar, examinar anexos, reconstruir escenas, analizar copias y las recompensas de los puzzles oníricos **solo consumen datos catalogados** que el jugador ya conoce. Ninguna mecánica señala al culpable. Las reconstrucciones 3D muestran **el punto de vista de una fuente**, no la verdad.

## Capas culturales

Tarot, mitologías, ideologías, religión y literatura pueden cruzarse, pero cada una conserva **su propio contrato y su fuente de verdad**. Sus efectos se activan por **acciones observables** del jugador, no por afinidades globales ocultas. Los límites de cada capa están en `docs/paridad-*.md`.

## Sueño

El sueño progresa **por objetivos** (`SuenoObjetivos`), con un límite de noche. No se vuelve a la salida física invisible como ruta normal.

## Cinemáticas

Las cinemáticas usan el **reproductor común** y planos 3D sobre los espacios reales. Si un hallazgo debe persistir, se guarda **antes** de la cinemática, y saltarla o verla entera llevan al mismo estado.

## Autoloads

Solo los servicios que de verdad son globales: menú, salida al inicio, mezcla de audio, el reportador F9, la consola de depuración y los gestores de literatura, arquetipos y combate. La lista actual está en `godot/project.godot`. Añadir uno más necesita un buen motivo.
