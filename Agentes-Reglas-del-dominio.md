# Reglas del dominio que no se negocian

> 🤖 Sección para agentes. Volver a [Inicio](Home). Son las invariantes de diseño del juego. Romper una hace el cambio incorrecto **aunque la CI esté en verde**.

## Investigación

- **No inventar hechos.** Relacionar, anotar, examinar anexos, reconstruir, analizar o falsificar copias y las recompensas oníricas **solo consumen datos catalogados** que el jugador ya conoce.
- **No hay un culpable correcto automático.** Ninguna mecánica lo señala. La nómina paga por cerrar, no por acertar, y pagar por acertar desmontaría la sátira.
- **La reconstrucción es un punto de vista.** Una escena 3D representa lo que afirma **una fuente**. Pueden convivir versiones incompatibles, y la contradicción tiene que aparecer al comparar, no en un rótulo que la resuelva.
- **La evidencia original no se reescribe.** Las copias intervenidas son copias.
- **No convertir SIGA en una lista de tareas.** Se premia leer, relacionar y recordar, no hacer clic en todo.

## Decisiones e ideología

- **La corrección depende de la situación, no de la ideología.** Cada eje es útil en tantas situaciones como los demás, y hay una prueba que lo exige. Sin esa invariante, el juego estaría diciendo qué ideología es la buena.
- **No hay «alineación» global.** Los efectos culturales, ideológicos o religiosos se activan con **acciones observables**, no con afinidades ocultas.
- **No etiquetar al jugador.** Los finales y epílogos tienen que describir trayectorias, no juzgar identidades.

## Capas culturales

Tarot, mitologías, ideologías, religión y literatura **pueden cruzarse**, pero cada una conserva **su contrato y su fuente de verdad**. Los `docs/paridad-*.md` marcan sus fronteras. Si una auditoría dice que algo «no existía», se puede crear, pero **no presentarlo como algo portado del legado**.

## Progreso y persistencia

- **Una sola fuente de verdad** para pistas, historias, economía y sueño. Una UI que necesite mostrar algo lo lee de ahí; no lo duplica.
- **`Partida` persiste; no es un bus** de comunicación entre pantallas.
- `Partida.guardar()` devuelve éxito o fallo, y **hay que comprobarlo**.
- Si un hallazgo tiene que persistir, se **guarda antes** de una cinemática que se pueda saltar. Saltarla o verla entera llevan al mismo estado.
- Las consecuencias (desorden de archivo, huellas de uso) **se derivan del estado que ya existe** y son reversibles. No crean otra persistencia.

## Sueño

Progresa **por objetivos**. No se reintroduce una salida física invisible como requisito para terminarlo.

## Tiempo y economía

- El reloj de la jornada **solo avanza con acciones significativas** o cambios de fase. Observar o leer nunca castiga.
- Los horarios de servicios son ambientales: **no bloquean el progreso principal**.
- Hay topes deliberados (por ejemplo, como mucho una acción extra al día), porque sin ellos la economía se dispara. No los quites sin entender el motivo, que está en el comentario del código.

## Azar

Todo lo que se sortea sale de la **semilla de la partida**. La misma semilla da siempre la misma primera vuelta.

## Seguridad del mundo ficticio

El terminal SIGA, OS98 y sus «archivos» o «usuarios» son **simulados**. Nunca tocan la red, los procesos ni el sistema de archivos reales. El reporte F9 no lleva credenciales dentro del juego y no envía partidas, rutas ni logs.
