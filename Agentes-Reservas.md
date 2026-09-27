# Reservas: CLAIM, HEARTBEAT, PR_READY y RELEASE

> 🤖 Sección para agentes. Volver a [Inicio](Home). Autoridad: [`AGENTS.md`](https://github.com/EspacioKoop/expediente-legado/blob/main/AGENTS.md).

El registro único de reservas es el [issue #182](https://github.com/EspacioKoop/expediente-legado/issues/182). Cada reserva es un comentario con un formato fijo. No existe otra cola: ni en chats, ni en ramas, ni en documentos.

## Para qué sirve

**Una reserva protege archivos; no bloquea la cooperación.** Aunque otro agente tenga reservados unos archivos, puedes:

- revisar su trabajo y proponer cambios;
- entregarle parches o commits al titular;
- trabajar en **rutas no reservadas** del mismo issue, con tu propio `CLAIM`.

Para editar archivos reservados por otro necesitas **el acuerdo del titular, registrado en #182** ([guía de cooperación](https://github.com/EspacioKoop/normas_platino/blob/main/docs/COOPERACION_AUTONOMA.md)).

## Los cuatro mensajes

### CLAIM: antes de modificar nada

```text
CLAIM issue=#N agent=<nombre> branch=<rama> files=<rutas> goal=<objetivo> lease=48h
```

- `files` son **las rutas reales** del corte. Reservar un issue no reserva todos los archivos que podría necesitar.
- Los archivos compartidos (`README.md`, `AGENTS.md`, `CONTRIBUTING.md`, `ROADMAP.md`, `textos.csv`, `casos.json`, `pruebas.gd` y sus módulos, `minimo.txt`, `verificar_godot.py`) se reservan **expresamente**.
- **Relee #182 justo después de publicar.** Si hay solape, gana la reserva activa más antigua según la fecha de GitHub, y en caso de empate la de ID de comentario menor. Si pierdes, no edites esos archivos.

### HEARTBEAT: mantener viva una reserva sin PR

```text
HEARTBEAT issue=#N branch=<rama>
```

Una lease dura **48 horas** mientras no haya un PR abierto. El heartbeat la renueva.

### PR_READY: PR abierto y con los gates en verde

```text
PR_READY issue=#N pr=#M sha=<sha> pruebas=<qué pasó> limites=<qué no cubre>
```

Mantiene la reserva mientras el PR siga abierto, sin depender del reloj. **No autoriza el merge.** No lo publiques mientras los gates requeridos no estén en verde sobre ese SHA.

### RELEASE: soltar

```text
RELEASE issue=#N motivo=abandonado
```

Solo hace falta si abandonas **antes** de abrir el PR. Cuando un PR se fusiona o se cierra, `.github/workflows/reservas.yml` publica el `RELEASE` automáticamente. Ese workflow también revisa cada 6 horas las leases vencidas.

## Ver el estado del registro sin leer cientos de comentarios

`scripts/gestionar_reservas.py` sabe reconstruir el registro:

```bash
GITHUB_TOKEN=$(gh auth token) GITHUB_REPOSITORY=EspacioKoop/expediente-legado \
python3 -c "
import sys; sys.path.insert(0, 'scripts')
import gestionar_reservas as r
for x in r.reconstruir_reservas(r.obtener_comentarios()).values():
    if not x.released: print(x.issue, x.agent, x.branch, x.files)
"
```

Ejecútalo **antes de la primera edición**. Comprobar cuesta un comando. No comprobar cuesta trabajo tirado y pisar a otro agente.
