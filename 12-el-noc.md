---
titulo: "El NOC por dentro: turnos, procedimientos y comunicación"
curso: "NMS: la gestión de red"
posicion: "Capítulo 12 de 13"
url: https://aaramirez.github.io/nms/12-el-noc.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El NOC por dentro: turnos, procedimientos y comunicación

*A las 00:14 de un miércoles, una retroexcavadora deja sin servicio a doce mil clientes. Este capítulo sigue esa noche minuto a minuto para mostrar cómo se organiza un NOC: quién vigila, quién coordina, quién diagnostica, quién avisa y cómo se aprende después sin buscar culpables.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/nms/12-el-noc.html.

Miércoles, 00:14:03. En una avenida de la ciudad, una empresa constructora trabaja de noche para no cortar el tránsito. Una retroexcavadora baja la pala un metro más de lo previsto y parte un cable de fibra. Por ese cable van los dos enlaces que unen la central Sur de Fibra Ejemplo con el centro de datos, uno hacia `CORE-1` y otro hacia `CORE-2`. En un segundo, los unos doce mil clientes de la central Sur se quedan sin Internet y sin teléfono.

A seis kilómetros de ahí, en el **NOC** (*Network Operations Center*, centro de operaciones de red), la pantalla grande se pone roja. En dos minutos llegan al NMS 3.214 eventos. Los equipos de la central Sur no se rompieron: siguen encendidos, pero nadie puede llegar a ellos. Lo que pase en las próximas cuatro horas depende menos de la tecnología que de cómo está organizado ese cuarto: quién está despierto, qué procedimiento tiene a mano, a quién llama, quién le habla al centro de atención y quién toma las decisiones.

Los capítulos anteriores explicaron las piezas: la correlación que reduce los 3.214 eventos a una causa (capítulo 7), las notificaciones que despiertan a la persona correcta (capítulo 8) y el ticket que reúne las llamadas de los clientes (capítulo 11). Este capítulo junta todo y sigue la noche de punta a punta. Si quieres el panorama general del NOC antes de entrar al detalle, el [capítulo 31 de «Cómo funciona un telco»](https://aaramirez.github.io/telco/31-el-noc.html) lo presenta en una lectura corta.

> **Imagínalo así.** Piensa en la central de bomberos de una ciudad. Hay operadores que atienden las llamadas día y noche, cada uno con un protocolo para cada tipo de emergencia. Cuando el incendio es grande, llega un jefe que **no apaga el fuego**: coordina. Decide qué unidades entran, quién habla con la prensa y cuándo se pide refuerzo. Los bomberos que están en la manguera no tienen que pensar en la prensa. Y al día siguiente se reúnen a revisar qué pasó, no para buscar al culpable, sino para que el próximo incendio salga mejor.

## Niveles, turnos de 24 horas y relevo

Un NOC se organiza por **niveles** (*tiers*): cada nivel resuelve lo que puede y pasa al siguiente lo que no. Los nombres varían entre operadores, pero la idea es la misma:

- **Nivel 1** (*Tier 1*, N1): los operadores que vigilan las pantallas las 24 horas. Reconocen las alarmas, siguen los procedimientos escritos, hacen las pruebas básicas, abren y actualizan tickets y avisan. Daniela, la operadora del turno de noche, es N1.
- **Nivel 2** (N2): ingenieros del NOC que saben más de cada tecnología. Diagnostican lo que el procedimiento no cubre y pueden tocar configuraciones con permiso.
- **Nivel 3** (N3): los especialistas de ingeniería: transporte, core, acceso, energía. Fuera de horario están de **guardia** (*on-call*) desde su casa, como Rodrigo esta semana, guardia de transporte.
- **Nivel 4**: el fabricante del equipo, con su propio soporte y sus propios plazos.

El NOC no duerme, así que se organiza en **turnos** (*shifts*). En Fibra Ejemplo son dos turnos de doce horas, de 07:00 a 19:00 y de 19:00 a 07:00, cubiertos por cuatro equipos que rotan para que nadie trabaje siempre de noche. Por eso Daniela estaba en el NOC el lunes a las 21:40, cuando se saturó el enlace de la `OLT-NORTE-3`, y está ahora, el miércoles a medianoche. Arriba de los turnos hay una **jefa de turno** que responde por lo que pasa en el NOC. En los incidentes mayores, fuera de su horario, también está de guardia: Beatriz, esta semana.

*Diagrama: **Niveles y turnos del NOC.** A la izquierda, una escalera de cuatro niveles: N1 vigila y sigue procedimientos, N2 diagnostica, N3 son los especialistas de guardia y N4 el fabricante; las flechas hacia arriba son escalamientos y llevan el tiempo típico de cada paso. A la derecha, un reloj de 24 horas partido en dos turnos de doce, de día y de noche, con el relevo de quince minutos marcado a las 07:00 y a las 19:00. Debajo del reloj, los cuatro problemas de la semana puestos en su hora: tres caen en el turno de noche.* ([ver el diagrama](https://aaramirez.github.io/nms/12-el-noc.html#12-diagrama-1))

### El relevo

El momento más frágil de un turno es el cambio. Lo que una persona sabe y no escribió se pierde cuando se va a dormir. Por eso el **relevo** (*handover*) tiene reglas: los turnos se superponen quince minutos, y el que sale entrega por escrito, con el que entra al lado, una lista corta:

- **Incidentes abiertos**: qué pasa, quién lo tiene, cuál es el siguiente paso y a qué hora es la próxima actualización.
- **Lo que se está vigilando**: algo que no es incidente todavía, como el enlace de la `OLT-NORTE-3`, que vuelve a subir cada noche.
- **Trabajos programados**: las ventanas de mantenimiento del turno que empieza.
- **Lo raro**: lo que no encaja en ninguna categoría y conviene mirar.

El relevo del miércoles a las 07:00 fue largo: el incidente estaba resuelto, pero quedaban la reunión de análisis por agendar, el aviso a los clientes por SMS a las 07:00 y las fibras restantes del cable, que la cuadrilla terminó de empalmar a las 06:30.

## Procedimientos escritos (*runbooks*)

A las 00:15, Daniela tiene delante una alarma crítica que la correlación marcó como causa: «central Sur aislada: caídos los dos enlaces hacia el centro de datos». No tiene que inventar qué hacer. Abre el **procedimiento** que corresponde a esa alarma, lo que en la industria se llama ***runbook*** («libro de corrida»): una guía paso a paso, escrita de antemano, para una situación conocida.

Un buen runbook es corto y concreto. El de «central aislada» de Fibra Ejemplo dice, resumido:

1. Reconoce la alarma en el NMS para que el sistema sepa que alguien la tiene.
2. Comprueba que no es una ventana de mantenimiento programada.
3. Haz ping desde `CORE-1` y desde `CORE-2` hacia la `AGR-SUR-1`. Si ninguna responde, la central está aislada.
4. Mira en el **RADIUS** (*Remote Authentication Dial-In User Service*, el servidor que autoriza a cada cliente) si dejaron de llegar los registros de los BNG de la central: si dejaron de llegar, los clientes están afectados.
5. Si los dos enlaces cayeron a la vez y hay clientes afectados, **es un incidente mayor**: llama a la jefa de turno de guardia y confirma que la guardia de transporte recibió el aviso.
6. Avisa al supervisor del centro de atención con el texto de la plantilla A.
7. Anota cada paso en el ticket con su hora.

Tres cosas hacen bueno a un runbook. **Está atado a la alarma**: el NMS muestra el enlace al procedimiento junto a la alarma, y nadie lo busca en una carpeta a medianoche. **Dice cuándo parar**: «si los dos enlaces cayeron a la vez, escala», en vez de dejar al operador probando solo. Y **se corrige después de cada uso**: si un paso no sirvió o faltó otro, se cambia esa misma semana.

Algunos pasos de un runbook son tan mecánicos que una máquina los puede hacer: el ping desde los dos routers, la consulta al RADIUS, el aviso a atención. Ese es el camino hacia las respuestas automáticas del capítulo 13.

## El incidente mayor: quién coordina, quién diagnostica y quién comunica

Un **incidente mayor** (*major incident*) es el que afecta a muchos clientes o a un servicio crítico, y se maneja con reglas especiales: más gente, roles definidos y comunicación a horario. Declararlo es una decisión, y conviene tomarla temprano. Un incidente mayor que se declara de más se cierra en media hora sin daño; uno que no se declara a tiempo pierde la primera hora, que es la más valiosa.

La regla central viene de los bomberos, que la ordenaron en los años setenta en el **sistema de comando de incidentes**: **separar los roles**. Si la misma persona diagnostica, coordina y atiende el teléfono, hace las tres cosas mal. Los nombres cambian entre empresas; en Fibra Ejemplo son cuatro:

- **Coordinación** (*incident commander*, comandante del incidente): Beatriz. No toca equipos. Decide quién hace qué, pide refuerzos, aprueba lo que se comunica y lleva el reloj de las actualizaciones.
- **Diagnóstico y reparación** (*operations lead*, líder técnico): Rodrigo, con la cuadrilla y los especialistas que haga falta llamar. Su único trabajo es encontrar la causa y devolver el servicio.
- **Comunicación** (*communications lead*): en un incidente chico, la misma coordinadora; en uno grande, otra persona. Escribe los avisos para el centro de atención, la página de estado y los clientes empresa.
- **Registro** (*scribe*, escriba): Daniela. Anota en el ticket cada hallazgo, cada decisión y cada hora, y sigue vigilando el resto de la red, que esa noche también existe.

*Diagrama: **Los roles del incidente mayor.** En el centro, Beatriz en la coordinación. A su alrededor, tres roles unidos a ella: diagnóstico (Rodrigo, con la cuadrilla de planta externa y el especialista que haga falta), comunicación (los avisos al centro de atención, la página de estado y los clientes empresa) y registro (Daniela, que escribe la línea de tiempo y vigila el resto de la red). Afuera del círculo, quienes reciben información pero no deciden: la gerencia, el centro de atención y los clientes. Cada flecha dice qué viaja por ella: órdenes hacia adentro, avisos hacia afuera.* ([ver el diagrama](https://aaramirez.github.io/nms/12-el-noc.html#12-diagrama-2))

Todos los participantes se juntan en un **puente** (*bridge*): una videollamada o una sala de chat abierta mientras dure el incidente, más el ticket como registro oficial. La regla del puente es simple: se habla para informar un hallazgo o pedir una decisión, y la coordinadora resume cada media hora.

### Práctica (en el navegador): Los roles de un incidente en una guía pública

PagerDuty, una empresa que vende herramientas de guardias, publica gratis la guía de respuesta a incidentes que usa su propio equipo. Vas a leer cómo reparte los roles.

1. Abre [la página de roles de la guía](https://response.pagerduty.com/before/different_roles/) y busca el *Incident Commander*, el *Scribe*, el *Subject Matter Expert* y los *Liaison*.
2. Para cada uno, anota en una frase qué hace y qué **no** hace.
3. Abre [la guía del comandante del incidente](https://response.pagerduty.com/training/incident_commander/) y busca qué dice sobre si el comandante debe arreglar el problema él mismo.

**Qué observar:** los roles son casi los mismos de Fibra Ejemplo con otros nombres: el *Incident Commander* es Beatriz, el *Subject Matter Expert* es Rodrigo, el *Scribe* es Daniela y los *Liaison* son la comunicación hacia adentro y hacia afuera. La guía insiste en que el comandante no diagnostica: si se pone a arreglar, nadie coordina. Está pensada para servicios de software, pero la lógica es la misma en una red.

### La noche del miércoles, minuto a minuto

Así se vio la noche en el ticket `INC-24117`, que Daniela fue escribiendo:

| Hora | Qué pasó |
|---|---|
| 00:14 | Se corta el cable de los dos enlaces de la central Sur (primeros avisos a las 00:14:03). 3.214 eventos en dos minutos. |
| 00:15 | La correlación reduce 302 alarmas a una causa: central Sur aislada, con 300 alarmas colgando. |
| 00:16 | El NMS abre el ticket `INC-24117` y avisa a Rodrigo y a Beatriz. |
| 00:17 | Daniela reconoce la alarma y abre el runbook. |
| 00:21 | Daniela confirma: los dos enlaces caídos, sin registros de los BNG de la central Sur en el RADIUS. |
| 00:22 | Beatriz declara el incidente mayor y abre el puente. |
| 00:25 | Rodrigo se conecta desde su casa. |
| 00:30 | Aviso al centro de atención, mensaje grabado para los clientes de la zona y página de estado. Próxima actualización: 01:00. |
| 00:40 | Rodrigo: los dos enlaces cayeron en el mismo segundo, así que el corte es físico y en un tramo común. Pide una orden de trabajo para la cuadrilla de planta externa de guardia. |
| 01:00 | Actualización: causa identificada, cuadrilla en camino. |
| 01:10 | La cuadrilla mide con OTDR desde la central Sur: corte del cable a 4,8 km, donde está la obra vial. |
| 01:20 | La cuadrilla llega a la obra y confirma el cable cortado. |
| 01:30 | Actualización: restablecimiento estimado a las 04:30. Próxima actualización: 02:30. |
| 02:30 | Actualización: empalme en curso, se mantiene el estimado. |
| 03:41 | Las fibras de la troncal quedan empalmadas. Los enlaces suben y las sesiones de los clientes vuelven a los BNG. |
| 04:05 | Rodrigo confirma tráfico y sesiones normales. Aviso de restablecimiento en la página de estado y en la app. |
| 04:10 | Beatriz cierra el incidente mayor. El ticket padre y sus hijos pasan a resueltos. |
| 07:00 | SMS de servicio restablecido a los clientes que llamaron, a una hora en que no despierta a nadie. |

*Diagrama: **El incidente mayor del miércoles.** Seis participantes arriba: el NMS, Daniela, Beatriz, Rodrigo, la cuadrilla y el centro de atención con los clientes; el tiempo corre hacia abajo, de 00:14 a 04:10. ① El NMS correlaciona y avisa. ② Daniela reconoce y confirma con el runbook. ③ Beatriz declara el incidente mayor y abre el puente. ④ Rodrigo diagnostica un corte físico en un tramo común y ⑤ pide la cuadrilla. ⑥ Beatriz avisa al centro de atención y a los clientes, con actualizaciones cada hora. ⑦ La cuadrilla ubica el corte con el OTDR y ⑧ empalma. ⑨ El NMS ve los enlaces arriba, Rodrigo confirma y ⑩ Beatriz cierra y se avisa a todos. A la derecha, las fases: detectar, movilizar, diagnosticar, reparar y cerrar, con su duración.* ([ver el diagrama](https://aaramirez.github.io/nms/12-el-noc.html#12-diagrama-3))

Ahora te toca a ti. En el laboratorio tomas las decisiones de esa noche; cada una mueve el reloj, las llamadas al centro de atención y los minutos sin servicio.

> **Laboratorio interactivo: Una noche en el NOC**
>
> Maneja el corte troncal del miércoles de punta a punta. En cada paso eliges qué hacer: cómo leer la tormenta, si declarar el incidente mayor, a quién llamar, qué comunicar y cuándo cerrar. Mira el reloj, los clientes afectados y las llamadas que entran. Al final, compara tu noche con la del ticket.
>
> Los tiempos y las llamadas son de ejemplo, con unos 12.000 clientes sin servicio. La noche del ticket terminó con el servicio de vuelta a las 03:41 y unas cien llamadas.
>
> Se usa en la página: https://aaramirez.github.io/nms/12-el-noc.html#12-lab-1

## Avisar a atención al cliente y a los clientes antes de que llamen

A las 00:30, dieciséis minutos después del corte, el centro de atención ya sabía. No es un detalle: cada cliente que llama sin que el agente sepa nada es una conversación de diez minutos sobre reiniciar el router. Cada cliente que escucha un mensaje grabado («hay una falla en su zona, estamos trabajando, el servicio volverá lo antes posible») es una llamada que no llega a un agente.

La comunicación de un incidente mayor tiene **audiencias** distintas, y a cada una le corresponde un mensaje distinto:

- **El centro de atención**: el ticket padre visible en la pantalla de cada agente (capítulo 11), más un texto corto que puedan leer al cliente. Sin siglas: «corte de fibra en la zona Sur», no «aislamiento de la `AGR-SUR-1`».
- **Los clientes de la zona**: el mensaje grabado de la central telefónica, la página de estado y la app. Cómo se arman esos canales es tema de [Cómo funciona un call center](https://aaramirez.github.io/call-center/temario.html).
- **Los clientes empresa**: las 38 empresas de la central Sur con SLA reciben un aviso directo de su ejecutivo, porque tienen contrato y quieren saberlo antes que nadie.
- **La gerencia**: un resumen con impacto (clientes, servicios), causa y hora estimada, sin detalle técnico.

Y dos reglas que valen para todas. **Avisar pronto, aunque no se sepa todo**: «estamos investigando» a los diez minutos vale más que la causa exacta a la hora. Y **no prometer lo que no se sabe**: Beatriz no dio una hora hasta las 01:30, cuando la cuadrilla ya había visto el corte; antes, solo prometió la hora de la **próxima actualización**, y la cumplió. Una promesa de hora que no se cumple cuesta más llamadas que no haber dado ninguna.

Una decisión de esa noche muestra que avisar también es elegir el canal. A las 00:30 se podía mandar un SMS a los doce mil clientes de la central Sur. Beatriz eligió no hacerlo: a medianoche, la mayoría dormía y un mensaje los habría despertado para contarles algo que solo iban a notar a la mañana. Usó la página de estado y el mensaje grabado, que llegan a quien busca, y dejó el SMS de restablecimiento para las 07:00.

## Mantenimiento planificado y ventanas

No toda interrupción es una falla. A veces el operador necesita cortar algo para mejorarlo: el cambio `CHG-1187` del capítulo 11, el segundo enlace de subida de la `OLT-NORTE-3`, obliga a mover el enlace actual por unos minutos. Para eso existen las **ventanas de mantenimiento** (*maintenance windows*): horarios acordados, casi siempre de madrugada, en los que se permite hacer cambios con impacto.

El ciclo de un cambio con ventana tiene pasos fijos:

1. **Planificar**: qué se hace, paso a paso, con un plan de **vuelta atrás** (*rollback*) por si algo sale mal y una hora límite para decidir si se vuelve atrás.
2. **Aprobar**: un comité de cambios, o el responsable que corresponda, revisa el riesgo y el plan. En ITIL ese comité se llama **CAB** (*Change Advisory Board*, comité asesor de cambios).
3. **Avisar**: a los clientes empresa con días de anticipación y al centro de atención, para que sepan qué responder.
4. **Silenciar**: el NMS silencia las alarmas esperadas de esos equipos durante la ventana, con hora de fin (capítulo 6), para que no tapen una falla real ni despierten a nadie.
5. **Ejecutar y verificar**: se hace el cambio y se comprueba con datos que todo volvió: enlaces arriba, tráfico normal, sesiones en su lugar.
6. **Cerrar o volver atrás**: si la verificación falla y se llega a la hora límite, se aplica la vuelta atrás sin discutir.

*Diagrama: **Un cambio con ventana de mantenimiento.** Cinco participantes: ingeniería, el comité de cambios, el NMS, el NOC y el centro de atención; el tiempo corre hacia abajo. ① Ingeniería presenta el `CHG-1187` con su plan y su vuelta atrás. ② El comité lo aprueba para el martes siguiente de 01:00 a 04:00. ③ Se avisa al centro de atención y a los clientes empresa. ④ Al abrir la ventana, el NOC silencia en el NMS las alarmas de la `OLT-NORTE-3` y la `AGR-NORTE-1`, con hora de fin. ⑤ Ingeniería conecta el segundo enlace. ⑥ El NMS muestra los dos enlaces arriba y el tráfico repartido. ⑦ El NOC levanta el silencio y cierra el cambio. Una rama punteada muestra la vuelta atrás si la verificación falla antes de las 03:30.* ([ver el diagrama](https://aaramirez.github.io/nms/12-el-noc.html#12-diagrama-4))

El silencio es el punto donde más se equivoca un NOC. Un silencio sin hora de fin se olvida, y la próxima falla real de ese equipo pasa sin aviso. Un silencio demasiado amplio, por ejemplo de toda la central en vez de dos equipos, tapa fallas que no tienen nada que ver. Por eso se silencia lo justo, por el tiempo justo, y el relevo lo menciona.

## El análisis posterior sin culpables

El viernes a las 10:00, Beatriz reunió a todos los que participaron en el incidente del miércoles. La reunión tiene un nombre: **análisis posterior** (*postmortem* o *post-incident review*), y una regla que la define: es **sin culpables** (*blameless*).

Sin culpables no quiere decir que nadie se equivocó. Quiere decir que la pregunta no es «¿quién fue?» sino «¿qué hizo posible que pasara, y qué hizo que tardara lo que tardó?». La razón es práctica: si contar un error trae castigo, la gente deja de contarlos, y la organización deja de aprender. Un operador que admite «tardé diez minutos porque no encontraba el runbook» le está regalando al NOC una mejora; si lo sancionan, el próximo se calla.

El documento del análisis tiene una estructura fija:

- **Resumen**: qué pasó, a quién afectó y cuánto duró, en tres líneas.
- **Línea de tiempo**: la tabla del ticket, completada con lo que cada persona recuerda.
- **Qué salió bien**: la correlación redujo la tormenta en un minuto, la comunicación salió a los dieciséis minutos, la hora prometida se cumplió.
- **Qué salió mal y por qué**: no alcanza con «se cortó la fibra». Se pregunta por qué cada vez, hasta llegar a algo que se pueda cambiar.
- **Acciones**: cada una con responsable y fecha.

La pregunta clave del miércoles fue: ¿por qué un solo golpe cortó **los dos** enlaces, si la central Sur tenía dos justamente para eso? La respuesta salió del mapa de la planta: los dos enlaces, el que va a `CORE-1` y el que va a `CORE-2`, usan fibras distintas, pero del **mismo cable**. Había redundancia de equipos, no de camino. En los planos de hace años figuraba una segunda ruta por otra calle que nunca se construyó. Nadie lo había revisado desde entonces.

Las acciones fueron tres. Un problema, el `PRB-0412`, para revisar si otras centrales tienen el mismo defecto. Un cambio, el `CHG-1215`, para tender un segundo cable por otra calle, de modo que cada enlace tenga su propio camino. Y una mejora del runbook: agregar el paso «si los dos enlaces cayeron en el mismo segundo, pide la cuadrilla de inmediato», que esa noche Rodrigo dedujo a los 26 minutos y que la próxima vez se puede hacer a los 10. Nadie preguntó quién aprobó los planos hace años.

### Práctica (en el navegador): Lee un análisis posterior de verdad

El libro de Google sobre **SRE** (*Site Reliability Engineering*, ingeniería de confiabilidad de sitios), la disciplina de operar servicios grandes, publica gratis un análisis posterior de ejemplo, con el formato que usan sus equipos.

1. Abre [el análisis posterior de ejemplo](https://sre.google/sre-book/example-postmortem/) y lee el resumen, el impacto y la causa raíz.
2. Busca la línea de tiempo y anota la hora en que empezó el problema, la hora en que alguien lo detectó y la hora en que se resolvió.
3. Mira la sección de lecciones (*Lessons Learned*): qué salió bien, qué salió mal y dónde tuvieron suerte.
4. Abre [el capítulo sobre la cultura del análisis posterior](https://sre.google/sre-book/postmortem-culture/) y busca qué dicen sobre culpar a las personas.

**Qué observar:** el documento tiene la misma estructura que el del miércoles: resumen, línea de tiempo, qué salió bien, qué salió mal y acciones con responsable. Con las tres horas de la línea de tiempo ya puedes calcular cuánto se tardó en detectar y en resolver, que son los indicadores de la sección siguiente. La sección «dónde tuvimos suerte» es una buena idea para copiar: lo que salió bien por casualidad también es un riesgo.

## Indicadores: tiempo hasta detectar, reconocer y resolver

¿Cómo se sabe si un NOC trabaja bien? No por cuántas alarmas atiende, sino por cuánto tarda en cada etapa de un incidente. Tres indicadores, medidos sobre todos los incidentes de un período, lo resumen:

- **MTTD** (*Mean Time To Detect*, tiempo medio hasta detectar): desde que empieza la falla hasta que el NMS, o alguien, la detecta. Mide la vigilancia: los umbrales, la correlación, la cobertura del monitoreo.
- **MTTA** (*Mean Time To Acknowledge*, tiempo medio hasta reconocer): desde la alarma hasta que una persona dice «lo tengo». Mide la atención: las notificaciones, las guardias, la carga del turno.
- **MTTR** (*Mean Time To Resolve*, tiempo medio hasta resolver): desde que empieza la falla hasta que el servicio vuelve. Mide todo lo demás: el diagnóstico, el escalamiento, la reparación. La R a veces significa reparar, restablecer o recuperar, y cada operador define dónde empieza y dónde termina el reloj. Lo importante es que la definición quede escrita y no cambie entre un mes y otro.

*Diagrama: **Los tres relojes del miércoles.** Una línea de tiempo de 00:14 a 04:10 con cuatro marcas: la falla a las 00:14, la alarma a las 00:15, el reconocimiento de Daniela a las 00:17 y el restablecimiento a las 03:41. Debajo, tres barras: la del MTTD, de un minuto, entre la falla y la alarma; la del MTTA, de dos minutos, entre la alarma y el reconocimiento; y la del MTTR, de 207 minutos, desde la falla hasta el restablecimiento, partida en sus tramos: movilizar, diagnosticar, llegar al lugar y empalmar. El tramo más largo es el empalme.* ([ver el diagrama](https://aaramirez.github.io/nms/12-el-noc.html#12-diagrama-5))

El miércoles dio un MTTD de 1 minuto, un MTTA de 2 minutos y un MTTR de 207 minutos. Multiplicado por unos doce mil clientes, son casi dos millones y medio de **minutos-cliente** sin servicio: una medida que pesa a la vez la duración y el tamaño, y que permite comparar un corte grande y corto con uno chico y largo.

Un incidente solo dice poco. Los indicadores sirven cuando se miran sobre un mes y se **separan**: por turno, por tipo de falla, por cómo se detectó. Ahí aparecen los patrones. Un MTTA que de día es de tres minutos y de noche de quince dice que el turno de noche está corto de gente. Un MTTD alto en las fallas que se detectaron por una llamada dice que hay algo que el NMS no vigila. Y un promedio puede engañar: un solo incidente de ocho horas, como el apagón del viernes que esperó a la empresa eléctrica, puede subir el MTTR del mes más que todos los demás juntos. Por eso se mira también la **mediana**, el valor del medio, y se separan las causas externas.

> **Laboratorio interactivo: Calcula los indicadores**
>
> Doce incidentes de un mes, con la hora de la falla, la detección, el reconocimiento y el restablecimiento. Mira el MTTD, el MTTA y el MTTR del mes. Filtra por turno y por cómo se detectó cada falla, cambia entre promedio y mediana, y excluye las causas externas. Encuentra en qué etapa se pierde más tiempo.
>
> Escala de las barras: los primeros 60 minutos se dibujan más anchos para que se vean la detección y el reconocimiento; el resto se comprime.
>
> Se usa en la página: https://aaramirez.github.io/nms/12-el-noc.html#12-lab-2

> **Un caso real.** Un operador FTTH de la región medía solo el MTTR, y cada mes lo veía subir. La primera reacción fue pedir más cuadrillas. Cuando separó el MTTR en sus tramos, encontró que la reparación en campo no había cambiado: lo que crecía era el tiempo entre la alarma y el reconocimiento en el turno de noche, donde una sola persona cubría el NOC y las llamadas internas. La solución no fueron cuadrillas, sino una segunda persona de noche y una regla de escalamiento automático a los quince minutos sin reconocer. El MTTR bajó en dos meses sin sumar un técnico.

> **En la práctica.** Si trabajas en atención al cliente, en un incidente mayor lo que necesitas del NOC es un texto que puedas leer y la hora de la próxima actualización; pídelo si no llega. Si trabajas en ingeniería y te toca guardia, lee los runbooks de tu área antes de tu semana, no durante la primera alarma. Si coordinas un equipo, separa los roles aunque sean pocos: la persona que diagnostica no debería ser la que contesta el teléfono. Y si diriges el área, mira los indicadores separados por turno y por cómo se detectó la falla: el promedio del mes esconde dónde se pierde el tiempo.

Lo que te llevas de este capítulo cabe en una frase: **en un incidente mayor, coordinar y comunicar importa tanto como diagnosticar.** La noche del miércoles se resolvió con un empalme, pero se ganó antes: con un runbook que decía cuándo escalar, una coordinadora que no tocó equipos, un centro de atención que supo a los dieciséis minutos y una promesa de hora que se cumplió. Y se ganará de nuevo el viernes siguiente, en una reunión donde nadie buscó un culpable y todos buscaron por qué.

### Pruébate

- **¿Por qué el relevo de turno se hace por escrito y con superposición?**
  Respuesta: Porque lo que el que sale sabe y no escribió se pierde; la lista escrita (incidentes abiertos, lo que se vigila, los trabajos programados y lo raro) y los minutos compartidos permiten que el que entra siga sin empezar de cero.
- **¿Qué hace bueno a un runbook?**
  Respuesta: Que esté atado a la alarma (se abre desde ella), que diga cuándo parar y escalar, y que se corrija después de cada uso.
- **En el incidente del miércoles, ¿por qué Beatriz no diagnostica?**
  Respuesta: Porque coordina: si se pusiera a diagnosticar, nadie decidiría quién hace qué, ni llevaría el reloj de las actualizaciones, ni aprobaría lo que se comunica.
- **¿Por qué Beatriz no dio una hora de solución hasta las 01:30?**
  Respuesta: Porque antes no se sabía dónde estaba el corte; prometió solo la hora de la próxima actualización, que sí podía cumplir. Una hora prometida e incumplida genera más llamadas que no dar ninguna.
- **El miércoles, ¿cuánto valen el MTTD, el MTTA y el MTTR?**
  Respuesta: MTTD 1 minuto (00:14 a 00:15), MTTA 2 minutos (00:15 a 00:17) y MTTR 207 minutos (00:14 a 03:41).
- **¿Qué quiere decir que el análisis posterior sea «sin culpables»?**
  Respuesta: Que busca qué hizo posible la falla y qué la alargó, no a quién castigar; así la gente cuenta sus errores y la organización aprende. En el miércoles llevó a encontrar que los dos enlaces viajaban por el mismo cable.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué secciones define el sistema de comando de incidentes (ICS) de los servicios de emergencia además del comandante, y cuáles tienen un equivalente en un NOC?
   Pista: busca «Incident Command System FEMA».
2. ¿Cómo mide un OTDR la distancia hasta un corte de fibra?
   Pista: busca «OTDR retrodispersión de Rayleigh».
3. ¿Qué es un grupo de enlaces con riesgo compartido (SRLG) y cómo se usa al diseñar rutas de respaldo?
   Pista: busca «shared risk link group».
4. ¿Qué mide el MTBF y cómo se combina con el MTTR para calcular la disponibilidad?
   Pista: busca «disponibilidad MTBF MTTR fórmula».
5. ¿Qué es la técnica de los «cinco porqués» y qué críticas tiene en el análisis de incidentes?
   Pista: busca «5 whys root cause analysis limitations».

### Para saber más

- [El NOC: monitoreo, alarmas e incidentes, capítulo 31 de Cómo funciona un telco](https://aaramirez.github.io/telco/31-el-noc.html) · lectura
- [Cuando se corta la fibra, capítulo 45 de Cómo funciona un telco](https://aaramirez.github.io/telco/45-cuando-se-corta-la-fibra.html) · lectura
- [Managing Incidents, del libro de SRE de Google (inglés)](https://sre.google/sre-book/managing-incidents/) · lectura
- [Guía de respuesta a incidentes de PagerDuty (inglés)](https://response.pagerduty.com/) · referencia
- [Proceso de análisis posterior de PagerDuty (inglés)](https://response.pagerduty.com/after/post_mortem_process/) · referencia
