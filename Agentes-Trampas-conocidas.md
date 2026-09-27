# Trampas técnicas conocidas

> 🤖 Sección para agentes. Volver a [Inicio](Home). Cada una de estas ya ha provocado un fallo real. La lista canónica y actualizada está en [`AGENTS.md` → Trampas conocidas](https://github.com/EspacioKoop/expediente-legado/blob/main/AGENTS.md#trampas-conocidas).

## Nombres y estructura

- **La fase de la calle se llama `trayecto`.** `fase == "calle"` nunca se cumple y deja muerto un código que parece correcto.
- **Cadena `dia_*`:** las capacidades se integran por herencia **transitiva**. No escribas tests que exijan herencia directa.
- **La calle real no es la del catálogo.** Los controladores del día añaden decenas de ventanas y elementos. Prueba sobre el espacio montado del trayecto, no sobre la definición del catálogo.
- **Los controladores hijos se montan desde `_process`.** Algo que depende de ellos puede llegar un frame tarde: insiste hasta que exista, no encadenes con la suposición de que ya está.

## GDScript y herramientas

- **`gdformat` reescribe el layout**, por ejemplo partiendo `Objeto.metodo(...)` en varias líneas. No ates tests al texto exacto.
- **`static var` no es una constante**: `gdlint` exige nombre de variable, no MAYÚSCULAS.
- **`PackedVector2Array(...)` dentro de un `const`**: Godot 4.7 no acepta todas las construcciones dinámicas. Usa estado estático de solo lectura.
- **`.uid`**: el repositorio versiona el `.uid` de cada guion. Si creas un `.gd`, incluye el suyo.
- **Si el preflight local te reformatea un `.gd`**, conserva ese formato antes de seguir validando o de hacer commit.

## Texto e idioma

- **`textos.csv`**: el bloque `ARCHIVO_*` no puede perderse en una reordenación. Inserta sin dar por hecho que el archivo entero está ordenado.
- **`tr()` depende del idioma del sistema.** Fija `set_locale("es")` en las pruebas. Para reproducir fallos, usa `LANG=en_US`.
- **Existe `casos.en.json`.** Si una frase disparadora o una carta oculta no tiene su variante inglesa, esa mecánica queda muerta en inglés.
- **No escribas texto visible fijo** en GDScript. Usa claves de traducción.

## Entrada

Usa las acciones semánticas y `PreferenciasSiga`. No fijes `E`, `Escape` ni botones concretos del mando en sistemas nuevos.

## Render y headless

- **Captura y mide en una GPU real** (`DISPLAY=:0`). xvfb/llvmpipe falsea tanto el aspecto como el rendimiento.
- **Un `MultiMesh` en headless no devuelve sus datos**: guarda una copia en CPU o la regresión fallará aunque el código esté bien.
- **Sombras que parecen encendidas y no se ven:** el shader PSX común (`arte/psx.gdshader`) usa `render_mode vertex_lighting`, y la luz por vértice descarta las sombras. Además, `SHADOW_DUAL_PARABOLOID` no se dibuja en Forward+. Si un espacio necesita sombras, usa la variante por píxel (`"luz_por_pixel": true` en `espacios_catalogo.gd`) y compara con un render A/B en GPU real.
- **Un material asignado por superficie a un `.glb` importado** puede liberarse y dar `material is null`. Retén una referencia (por ejemplo, con `set_meta`).

## Assets

- **No crees un puntero LFS** si no puedes subir el objeto al almacén LFS.
- **Comprueba la licencia en el binario descargado**, no en la ficha de la web.

## Emulador GB/GBC

- **Probar una ROM propia en PyBoy no basta.** Hay comportamientos (por ejemplo, un DMA lanzado desde VBlank) que pasan en PyBoy y bloquean los controles en el núcleo real del juego. Valida en el núcleo `siga98_gb`.

## Plataformas y entorno

- **Un gate local en verde no dice nada de Windows.** Revisa todas las plataformas de la CI.
- **PEP 668**: en las distros actuales, `pip` contra el Python del sistema falla. Usa un venv, como ya hacen los scripts del repositorio.

## Audio

`Sonido` (efectos puntuales), `Musica` (momentos dramáticos) y el ambiente continuo son responsabilidades separadas. No las mezcles para arreglar un sonido concreto.
