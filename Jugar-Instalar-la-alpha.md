# Instalar la alpha

> 🎮 Sección para jugadores. Volver a [Inicio](Home).

El juego está en **alpha**: se puede jugar, pero está a medio hacer y se publica para que la gente lo pruebe. Cada vez que cambia la rama principal se publica una build nueva en un canal continuo de playtest.

- **Descargas:** [release `playtest-latest`](https://github.com/EspacioKoop/expediente-legado/releases/tag/playtest-latest)
- **Plataformas:** Windows y Linux (64 bits).
- No hace falta instalar Git, Godot ni nada más.

## Windows

1. Descarga `SIGA-98-Actualizador-Windows.zip` de la release.
2. Extrae **los dos archivos** que contiene en una carpeta.
3. Haz doble clic en `Actualizar-SIGA98.cmd`.

El actualizador descarga la build, comprueba su suma SHA-256 y arranca el juego. Se instala en `%LOCALAPPDATA%\SIGA98\playtest`. Cuando haya una build nueva, vuelve a hacer doble clic en el mismo archivo: solo descarga algo si la build ha cambiado.

## Linux

1. Descarga `Actualizar-SIGA98.sh` de la release.
2. Ejecútalo:

   ```bash
   bash Actualizar-SIGA98.sh
   ```

Opciones útiles: `--no-run` actualiza sin abrir el juego, `--force` vuelve a descargar aunque ya tengas la build y `--dir RUTA` elige otra carpeta de instalación.

También puedes descargar a mano `SIGA-98-playtest-windows.zip` o `SIGA-98-playtest-linux.zip` y descomprimirlos. En ese caso, comprueba el archivo con `SIGA-98-playtest-SHA256SUMS.txt`.

## ¿Qué build tengo?

Cada ZIP incluye un `BUILD-INFO.txt` con el commit exacto del que salió. La etiqueta `playtest-latest` es solo un nombre fijo para el canal y no identifica ninguna versión. Si reportas algo, el [reporte con F9](Jugar-Reportar-un-fallo) ya adjunta la build por ti.

## Partidas guardadas

El juego guarda la partida él solo antes de cada cambio de fase y cuando vuelves al menú de inicio. La partida es un único archivo, `partida.json`, en la carpeta de datos de usuario de Godot:

- **Linux:** `~/.local/share/godot/app_userdata/SIGA-98 · Expediente Legado/`
- **Windows:** `%APPDATA%\Godot\app_userdata\SIGA-98 · Expediente Legado\`

Si una partida no se puede leer, el juego **no la sobrescribe**: la aparta con extensión `.roto` y empieza una nueva al lado. Las preferencias (controles, volumen, filtros) van en un archivo aparte y no se pierden al empezar una partida nueva.

## Requisitos

El juego usa Godot 4 con el renderer Forward+, así que necesita una GPU con Vulkan. La resolución de referencia es 1920×1080. Todavía no hay requisitos mínimos oficiales. Si va lento en tu equipo, [repórtalo](Jugar-Reportar-un-fallo): esa información sirve.

## Lo que no es

El canal de playtest **no es una versión publicada**. Las versiones numeradas (`v*`) y una futura publicación en tiendas van aparte.
