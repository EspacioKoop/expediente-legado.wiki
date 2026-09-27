# Assets y licencias

> 🛠️ Sección para desarrolladores. Volver a [Inicio](Home).

## Toda pieza distribuible tiene procedencia

Cada asset de terceros que acabe en el juego (textura, malla, audio, tipografía, vídeo) se registra en **`godot/assets/procedencia.json`** con:

- autor;
- fuente;
- una **licencia compatible con la distribución comercial**;
- el `sha256` del archivo.

«Gratis» no es una licencia. Descargar algo sin coste no significa que se pueda distribuir. Si un pack trae su propio archivo de licencia, comprueba ese archivo **dentro del binario descargado**, no la ficha de la web. Las licencias de terceros que lo necesiten se copian en `docs/licencias/`.

**Nunca inventes una procedencia, una licencia ni un hash** para desbloquear la CI.

## Git LFS

Los binarios siguen las reglas de `.gitattributes` y se guardan en Git LFS.

- **No crees un puntero LFS si no puedes subir también el objeto** al almacén LFS, por ejemplo al subir archivos con la API de contenidos de GitHub. El repositorio quedaría apuntando a un archivo que no existe.
- Tras clonar sin LFS: `git lfs install && git lfs pull`.

## Qué hay en el inventario

- **CC0 y dominio público**: la mayor parte del atrezzo. Unos scripts de `scripts/` (`materializar_*`, `preparar_*`) adaptan los packs al estilo del juego.
- **MIT**: entre otros, los avatares Rocketbox de los personajes.
- **OFL-1.1**: tipografías.
- **Contenido propio** del proyecto, con su origen declarado en la ficha.

No entra nada con cláusulas no comerciales, sin licencia o con una procedencia que no se pueda comprobar. `procedencia.json` es la fuente de verdad. Esta lista solo resume lo que hay.

## Referencias culturales

Tarot, mitologías, religión, ideologías y literatura aparecen en el juego. Se toman **técnicas y motivos**, nunca contenido protegido copiado. Una referencia estudiada no significa que la mecánica esté implementada. El corpus de referencias y sus límites está en `docs/research/referencias-ludonarrativas.md`.

## Dirección visual

- Los espacios 3D usan un **shader PSX común** (con *dithering*). Los documentos, el visor y el HUD **quedan fuera** del shader: se leen siempre nítidos.
- Cada espacio tiene que reconocerse **sin HUD**. Una captura sola debe bastar para distinguir la oficina, la calle, la casa y el sueño por su arquitectura, luz, materiales y mobiliario.
- Las cinemáticas nuevas son **3D** sobre los espacios reales, con el reproductor común. No se crean cinemáticas nuevas en 2D.
