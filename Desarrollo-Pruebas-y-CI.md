# Pruebas y CI

> 🛠️ Sección para desarrolladores. Volver a [Inicio](Home).

## Las pruebas canónicas

Desde la raíz del repositorio:

```bash
bash scripts/check_gdscript.sh
python3 scripts/verificar_godot.py
```

- **`check_gdscript.sh`** ejecuta `gdformat`, `gdlint`, la suite Python (`scripts/test_*.py`) y un `gdformat --check` final. En local **formatea** tu código. En CI solo **comprueba**, así que el GDScript tiene que llegar ya formateado. La versión canónica es `gdtoolkit==4.3.4`, y el script la instala en un venv propio si no la encuentra.
- **`verificar_godot.py`** importa los recursos, ejecuta la suite de Godot (`godot/pruebas/pruebas.gd`), recorre escenas reales y arranca el juego con datos temporales. Falla si hay errores aunque Godot termine con código 0.

Para el legado web, desde `backend/`:

```bash
mvn test
mvn checkstyle:check pmd:check spotbugs:check
npm test
```

## El mínimo de la suite

`godot/pruebas/minimo.txt` fija un número mínimo de comprobaciones. **No se baja para que una entrega pase.** Si de verdad hay que reducirlo, el PR explica qué comprobaciones desaparecen y por qué.

## Cómo escribir pruebas que no se rompan solas

- **Prueba el contrato, no la forma.** `gdformat` puede partir una llamada en varias líneas. Un test que busque ese texto exacto fallará sin que el código haya cambiado.
- Si un test de Python tiene que inspeccionar GDScript, usa una expresión regular que tolere espacios y saltos de línea. Mejor aún, prueba el comportamiento.
- No exijas **herencia directa** cuando basta con la transitiva (ver la cadena `dia_*` en [Arquitectura](Desarrollo-Arquitectura)).
- `tr()` depende del idioma del sistema. En las pruebas, fija el idioma (`set_locale("es")`) o el resultado dependerá de la máquina.
- Los `MultiMesh` en headless no devuelven sus datos: guarda una copia en CPU si la prueba los necesita.
- Todo cambio de comportamiento lleva una **regresión ejecutable** proporcional al riesgo. Inspeccionar el texto del código puede complementar la prueba, pero no sustituirla.

## CI

- **`ci.yml`** ejecuta los gates sobre cada PR con `SIGA98_EXIGIR_EXTENSION=1`, así que una GDExtension ausente cuenta como fallo, no como salto.
- **`alpha-playtest.yml`** exporta Windows y Linux y actualiza la release continua `playtest-latest` desde `main`.
- **`reservas.yml`** mantiene el registro de reservas #182 (ver [Reservas](Agentes-Reservas)).
- **`evidencia-*.yml`** y los `*-visual-gate-*.yml` generan capturas y medidas reproducibles para validaciones concretas.

La referencia final es **el workflow sobre el SHA del PR**, no una ejecución local anterior. Comprueba también que pasan **todas las plataformas**: un verde en Linux no dice nada de Windows.

## Qué significa «validado»

Hay que decir exactamente qué se ha comprobado:

| Expresión | Significa | No significa |
| --- | --- | --- |
| **CI verde** | Han pasado las pruebas automáticas y los análisis. | Que el juego se entienda o sea divertido. |
| **Alpha exportada** | Se generó el artefacto. | Que alguien lo haya jugado. |
| **Validación visual** | Una persona miró el resultado real en una GPU real. | Que se viera en una captura headless o con xvfb. |
| **Mando físico** | Se probó con un mando de verdad. | Que se probara con eventos sintéticos. |
| **Playthrough** | Alguien jugó una partida de principio a fin. | Una batería de funciones sueltas. |

Muchos issues tienen **gates humanos**: criterios que solo puede cerrar una persona jugando. Una prueba automática nunca los cierra por sí sola.

## Capturas y rendimiento

Las capturas y medidas de rendimiento se hacen **en una GPU real** (`DISPLAY=:0`). El render por software de xvfb (llvmpipe) falsea tanto el aspecto como el rendimiento.
