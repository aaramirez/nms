---
titulo: "El ticket: del aviso a la solución"
curso: "NMS: la gestión de red"
posicion: "Capítulo 11 de 13"
url: https://aaramirez.github.io/nms/11-tickets.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El ticket: del aviso a la solución

*Una alarma dice que algo pasa; un ticket dice quién se ocupa, desde cuándo, con qué plazo y cómo terminó. Este capítulo sigue los tickets de la semana del NOC de Fibra Ejemplo, desde el que abre el NMS solo hasta el ticket padre que reúne cuarenta llamadas de un mismo corte.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/nms/11-tickets.html.

Miércoles, 00:22. Hace ocho minutos que una retroexcavadora cortó la fibra troncal que une la central Sur de Fibra Ejemplo con el centro de datos. El NMS ya redujo la tormenta de 3.214 eventos a una sola causa (el capítulo 7 cuenta cómo) y Daniela, la operadora del turno de noche, ya sabe qué pasó. Pero en el centro de atención el teléfono empieza a sonar. Un cliente de Los Pinos dice que se quedó sin Internet en medio de una película. Otro, dos calles más allá, dice lo mismo. Al cuarto de hora ya son quince.

Si cada agente abre un caso nuevo para cada llamada, el NOC recibe quince investigaciones de un problema que ya está investigando, y cada agente le pide a cada cliente que reinicie su router, que no tiene nada que ver. Si en cambio existe **un** expediente del corte, y cada llamada se cuelga de él, el agente ve en su pantalla «falla masiva en su zona» y el cliente cuelga en un minuto sabiendo qué pasa.

Ese expediente se llama **ticket**. Este capítulo explica qué es, cómo nace, cómo se agrupan los de un corte y cómo se cierra, con los tickets de la semana del NOC que recorre el curso.

## Incidente, problema y cambio, en palabras simples

> **Imagínalo así.** Piensa en la guardia de un hospital. Llega un paciente con fiebre: lo atienden, le bajan la fiebre y se va a casa. Eso es apagar el incendio. Si en una semana llegan treinta pacientes del mismo barrio con la misma fiebre, alguien tiene que preguntarse por qué: ¿el agua? Esa investigación no cura a nadie esa noche, pero evita los próximos treinta. Y si resulta que es el agua, la solución es cambiar una cañería, una obra que se planifica, se aprueba y se hace con cuidado para no dejar sin agua a todo el barrio.

Un **ticket** (*ticket*, también «caso» o «expediente») es un registro con número que dice qué pasó, a quién le pasó, quién lo tiene, en qué estado está, qué plazo tiene y qué se hizo. Todo lo que el NOC hace queda escrito en uno. La forma más usada de ordenarlos viene de **ITIL** (*Information Technology Infrastructure Library*, biblioteca de infraestructura de tecnologías de la información), un conjunto de buenas prácticas para operar servicios de tecnología. ITIL distingue tres clases de ticket, que son las tres partes de la analogía:

- **Incidente** (*incident*): una interrupción o una degradación del servicio que hay que **restablecer** cuanto antes. El paciente con fiebre. La meta es que el cliente vuelva a tener servicio, aunque la causa de fondo quede pendiente.
- **Problema** (*problem*): la **causa de fondo** de uno o varios incidentes, la que hay que encontrar para que no se repitan. La pregunta por el agua. La meta no es la rapidez sino que no vuelva a pasar.
- **Cambio** (*change*): una modificación planificada de la red o de un sistema: agregar un enlace, cambiar una tarjeta, actualizar el software de una OLT. La cañería nueva. La meta es hacerlo sin romper nada.

La semana del NOC de Fibra Ejemplo tiene los tres. El lunes a las 21:40, el enlace de subida de la `OLT-NORTE-3` hacia el router de agregación `AGR-NORTE-1` llega al 96 %: es un incidente de rendimiento, el `INC-24081`, que se mitiga esa noche moviendo parte del tráfico. Pero ingeniería ve que el enlace se llena todas las noches desde hace un mes: eso es un problema, el `PRB-0409`, cuya causa es simple, la OLT creció y su enlace no. La solución es un cambio, el `CHG-1187`: agregar un segundo enlace de subida en una ventana de mantenimiento (capítulo 12).

*Diagrama: **Incidente, problema y cambio.** Tres columnas de izquierda a derecha. A la izquierda, los incidentes del enlace saturado de la `OLT-NORTE-3`: varias noches seguidas con el mismo aviso, cada uno con su ticket que se restablece y se cierra. Al centro, el problema `PRB-0409`, que junta esos incidentes y pregunta por la causa: la OLT creció y su enlace de subida no. A la derecha, el cambio `CHG-1187`, el segundo enlace, que se planifica, se aprueba y se hace en una ventana. Debajo de cada columna, la pregunta que responde: «¿cómo vuelve el servicio?», «¿por qué pasa?» y «¿cómo lo arreglamos sin romper nada?».* ([ver el diagrama](https://aaramirez.github.io/nms/11-tickets.html#11-diagrama-1))

La distinción parece burocrática, pero cambia lo que se mide. Un incidente se mide por cuánto tardó en volver el servicio; un problema, por cuántos incidentes evitó; un cambio, por si salió bien a la primera. Un NOC que solo maneja incidentes vive apagando el mismo incendio todas las noches.

## Tickets automáticos desde una alarma

¿Quién abre el ticket? Puede abrirlo una persona: un agente de atención cuando llama un cliente, o un operador del NOC cuando ve algo raro. Pero la mayoría de los tickets del NOC los abre **el propio NMS**, sin que nadie escriba nada.

El mecanismo es una regla en el motor de alarmas: «si se activa una alarma de tal tipo y tal severidad, y sigue activa después de tantos minutos, abre un ticket en la mesa de ayuda». La **mesa de ayuda** (*service desk*) es el sistema donde viven los tickets. El NMS le habla por su **API** (*Application Programming Interface*, interfaz de programación de aplicaciones), la puerta que un programa ofrece para que otros programas le pidan cosas: le manda un pedido con el equipo, la alarma, la severidad y la hora, y la mesa le devuelve el número del ticket nuevo. El NMS guarda ese número junto a la alarma, para que la historia quede unida.

El viaje completo tiene más pasos de los que parece:

1. El NMS detecta la condición y activa la alarma (capítulo 6).
2. La correlación la marca como causa o como síntoma (capítulo 7). **Solo las causas abren ticket**; los síntomas se cuelgan de la causa.
3. La regla espera un rato corto, por ejemplo tres minutos, por si la alarma se despeja sola: un enlace que parpadea no merece un ticket.
4. El NMS pide el ticket a la mesa de ayuda por su API. Si ya hay un ticket abierto para la misma alarma, en vez de abrir otro **le agrega una nota**: es la deduplicación del capítulo 6, aplicada a los tickets.
5. La mesa de ayuda asigna el ticket a una cola (NOC, transmisión, energía) según el tipo de equipo, y notifica al guardia (capítulo 8).
6. Cuando la alarma se despeja, el NMS se lo dice a la mesa, que pasa el ticket a «resuelto». **No lo cierra solo**: alguien confirma que el servicio volvió y anota la causa.

*Diagrama: **Un ticket automático, de la alarma al cierre.** Cuatro participantes arriba: el equipo, el NMS, la mesa de ayuda y el NOC; el tiempo corre hacia abajo. ① El equipo deja de responder o manda un aviso. ② El NMS activa la alarma, la correlaciona y espera unos minutos. ③ El NMS pide el ticket por la API y ④ la mesa le devuelve su número. ⑤ La mesa asigna el ticket a la cola del NOC y avisa al guardia, que ⑥ lo reconoce. ⑦ Cuando la alarma se despeja, el NMS lo informa y ⑧ la mesa pasa el ticket a resuelto. ⑨ El operador confirma el servicio, anota la causa y cierra. A la derecha, las fases: detectar, registrar, atender y cerrar.* ([ver el diagrama](https://aaramirez.github.io/nms/11-tickets.html#11-diagrama-2))

No toda alarma merece ticket. El martes a las 14:05, la ONT de la casa 1203 manda su **último aviso** (*dying gasp*, «último aliento»), el mensaje que alcanza a enviar cuando se queda sin energía. Es un solo cliente, la causa casi seguro está dentro de su casa y el NOC no puede hacer nada. Abrir un ticket del NOC sería ruido. Lo útil es que el evento quede registrado **en la ficha del cliente**: si llama, el agente verá «último aviso a las 14:05, sin energía» y sabrá qué preguntar. Esa misma tarde el cliente llama: un interruptor de su casa había saltado. El agente abre un ticket individual, el `INC-24102`, lo resuelve por teléfono y lo cierra con la causa «energía en el domicilio».

La regla general: **el NMS abre tickets por lo que el operador tiene que hacer algo**, y deja registrado todo lo demás para que esté a mano cuando alguien pregunte.

> **Un caso real.** Un operador FTTH de la región conectó su NMS a la mesa de ayuda con una regla simple: toda alarma crítica abre un ticket. La primera noche de un corte de fibra abrió más de doscientos, uno por cada ONT sin luz, y el turno pasó la madrugada cerrándolos a mano en vez de atender el corte. La regla se cambió por dos: solo la alarma marcada como causa abre ticket, y las demás se agregan como notas al ticket de su causa. Desde entonces, un corte de un puerto PON abre un ticket, no doscientos.

## El ticket masivo y los tickets de los clientes que llaman

Volvamos a la madrugada del miércoles. El NMS abrió a las 00:16 el ticket `INC-24117`, «central Sur aislada: caídos los dos enlaces hacia el centro de datos». Es un **ticket masivo** (*major ticket* o *master ticket*, ticket padre): el que representa la causa y del que cuelgan todos los demás.

Los clientes no saben nada de eso. Llaman, y cada llamada entra por el centro de atención, donde un agente abre un ticket para registrarla: es un **ticket hijo** (*child ticket*). La clave es que ese ticket hijo no se investiga por su cuenta: se **vincula** al padre. Para eso, la pantalla del agente consulta la mesa de ayuda con el dato que identifica dónde está el cliente: su central, su OLT, su puerto PON. Si hay un ticket masivo abierto que cubre esa zona, se lo muestra.

Lucía, la agente de atención que toma una de esas llamadas, ve en su pantalla un recuadro rojo: «Falla masiva `INC-24117` en la central Sur, desde las 00:14. Causa probable: corte de fibra. Hora de solución: en evaluación. Próxima actualización: 01:00». No le pide al cliente que reinicie nada. Le dice qué pasó, que todavía no hay hora de solución y que recibirá un aviso cuando vuelva el servicio. Vincula el ticket hijo al padre y cuelga en un minuto.

*Diagrama: **Un corte, un ticket padre.** Arriba, el ticket masivo `INC-24117` de la central Sur, con su causa, su estado y la hora de la próxima actualización. De él cuelgan los tickets hijos de los clientes que llaman, cada uno con su hora y su central. A la izquierda, lo que pasa sin padre: cada llamada se vuelve una investigación separada que llega al NOC. A la derecha, lo que pasa con padre: cuando el padre se resuelve, los hijos se resuelven con él y cada cliente recibe el aviso. Abajo, tres llamadas de esa noche desde fuera de la central Sur: no se vinculan, porque su problema es otro.* ([ver el diagrama](https://aaramirez.github.io/nms/11-tickets.html#11-diagrama-3))

El ticket padre resuelve tres cosas a la vez:

- **El NOC investiga una vez.** Cuarenta llamadas son cuarenta registros, pero una sola investigación.
- **El cierre es en cascada.** Cuando el padre se resuelve, la mesa de ayuda resuelve todos sus hijos y dispara el aviso a cada cliente que llamó.
- **El impacto se mide.** La cantidad de hijos dice cuánto dolió la falla. Una caída a medianoche con cuarenta llamadas en media hora es grande; la misma caída sin llamadas quizá afectó a pocos.

Hay un riesgo: vincular de más. De las cuarenta llamadas de esa media hora, tres venían de otras centrales: una clienta de la central Norte con un problema de Wi-Fi, un cliente de la central Este al que se le había soltado un cable y otro de la central Oeste con la luz roja encendida en su ONT. Si el agente los cuelga del padre «porque hay una falla grande», nadie los atiende y, cuando el padre se cierre, recibirán un aviso de «servicio restablecido» de algo que nunca tuvieron. Por eso la vinculación se hace **por zona**, no por intuición: la pantalla compara la ubicación del cliente con la zona del ticket masivo.

La pantalla del agente, la central telefónica que avisa con un mensaje grabado y los demás canales son el tema de [Cómo funciona un call center](https://aaramirez.github.io/call-center/temario.html); aquí importa lo que ve el NOC.

> **Laboratorio interactivo: Ticket padre e hijos**
>
> Llegan cuarenta llamadas durante el corte del miércoles. Elige cómo trabaja la mesa: sin ticket padre, con padre y vinculación a mano, o con padre y vinculación automática por zona. Mueve el reloj de la noche y mira cuántas investigaciones llegan al NOC, cuánto tiempo gastan los agentes y qué ve Lucía en su pantalla cuando eliges una llamada. Fíjate en las tres llamadas que no son del corte.
>
> Los tiempos por llamada son de ejemplo: unos 8 minutos cuando el agente no sabe de la falla (pide reiniciar, prueba y abre un caso) y unos 2 minutos cuando la pantalla le muestra el ticket masivo.
>
> Se usa en la página: https://aaramirez.github.io/nms/11-tickets.html#11-lab-1

## Estados, prioridades y plazos

Un ticket no está «abierto» o «cerrado» sin más: pasa por estados, y cada estado dice quién tiene que mover la pelota. Los nombres cambian entre herramientas, pero casi todas usan estos:

| Estado | Qué significa | Quién tiene la pelota |
|---|---|---|
| Nuevo | Recién creado, nadie lo tomó | La cola del NOC |
| Asignado | Tiene un responsable | Esa persona |
| En curso | Alguien está trabajando en él | Esa persona |
| En espera | Falta algo que no depende del NOC: el cliente, un proveedor, la empresa eléctrica | Un tercero |
| Resuelto | El servicio volvió | El que confirma |
| Cerrado | Confirmado, con causa anotada; ya no se toca | Nadie |

*Diagrama: **El ciclo de vida de un ticket.** Seis estados en fila, de nuevo a cerrado, unidos por flechas: nuevo, asignado, en curso, resuelto y cerrado, con «en espera» colgando de «en curso» y volviendo a él. Sobre cada flecha, quién la mueve: la mesa al asignar, el técnico al empezar, el NMS cuando la alarma se despeja, el operador al confirmar. Una flecha punteada vuelve de «resuelto» a «en curso»: el ticket se reabre si el cliente dice que sigue sin servicio. Debajo, una barra con el reloj del plazo: corre en verde en los estados del NOC y se detiene, en gris, mientras el ticket está en espera.* ([ver el diagrama](https://aaramirez.github.io/nms/11-tickets.html#11-diagrama-4))

La **prioridad** dice qué se atiende primero. No se elige a ojo: se calcula con dos preguntas. **Impacto** (*impact*): ¿a cuántos clientes o servicios afecta? **Urgencia** (*urgency*): ¿qué tan rápido empeora, o qué tan crítico es lo afectado? La combinación da la prioridad, de P1 (la más alta) a P4. Un ejemplo de tabla, con plazos internos de un operador inventado:

| Prioridad | Ejemplo de la semana | Respuesta | Restablecer |
|---|---|---|---|
| P1 | La central Sur aislada (miércoles) | 15 min | 4 h |
| P2 | Un barrio sin energía, 340 ONT (viernes) | 30 min | 8 h |
| P3 | Un enlace al 96 % (lunes) | 2 h | 24 h |
| P4 | Un cliente sin servicio por su propia luz (martes) | 8 h | 72 h |

Esos plazos son el **acuerdo de nivel operativo** interno: lo que el NOC se compromete a cumplir. Un cliente empresa puede tener además un **SLA** (*Service Level Agreement*, acuerdo de nivel de servicio) por contrato. La Farmacia Las Acacias, por ejemplo, tiene reparación en 8 horas: si llama el jueves porque navega lento, su ticket hereda ese plazo aunque la tabla diga 24 horas para un P3. Manda el plazo más corto. El cálculo de la disponibilidad contractual y las penalidades es del OSS, en el capítulo [Gestión de servicio](https://aaramirez.github.io/oss/10-gestion-de-servicio.html) de su curso.

El reloj del plazo tiene una regla que genera muchas discusiones: **se detiene mientras el ticket está en espera de un tercero**. El viernes a las 19:30 se corta la luz en un barrio de la central Lago y 340 ONT de la `OLT-LAGO-2`, repartidas en 12 puertos PON, mandan su último aviso a la vez. El NOC abre el `INC-24166`, confirma con la empresa eléctrica que se quemó un transformador y pasa el ticket a «en espera». La luz vuelve a las 04:10 del sábado: más de ocho horas después. Si el reloj no se detuviera, el ticket vencería un plazo que el NOC no podía cumplir. Pero si se detiene sin control, cualquier ticket incómodo termina «en espera». Por eso cada pausa lleva su motivo y queda registrada.

> **Laboratorio interactivo: Reloj del plazo**
>
> Cinco tickets de la semana, cada uno con su prioridad y su historia. Cambia la prioridad de cada uno, decide si el reloj se detiene en espera y mueve la demora del turno: el tiempo que tarda el NOC en tomar un ticket una noche cargada. Mira qué tickets vencen su plazo y por cuánto.
>
> Plazos internos de ejemplo. Respuesta: P1 15 min, P2 30 min, P3 2 h, P4 8 h. Restablecer: P1 4 h, P2 8 h, P3 24 h, P4 72 h. Si el cliente tiene contrato, manda el plazo más corto.
>
> Se usa en la página: https://aaramirez.github.io/nms/11-tickets.html#11-lab-2

### Práctica (en la terminal): Lee tickets reales de un servicio público

Muchas empresas publican sus incidentes en una **página de estado** (*status page*), y esas páginas tienen una API que entrega los mismos datos en **JSON** (*JavaScript Object Notation*, notación de objetos de JavaScript), un formato de texto con campos con nombre. Vas a leer los últimos incidentes de GitHub como si fueran tickets: solo lees, no cambias nada. En macOS y Linux necesitas Python 3, que casi siempre viene instalado.

```
# Windows (PowerShell)
(Invoke-RestMethod https://www.githubstatus.com/api/v2/incidents.json).incidents | Select-Object -First 8 impact,status,created_at,resolved_at,name | Format-Table
(Invoke-RestMethod https://www.githubstatus.com/api/v2/incidents.json).incidents[0].incident_updates | Select-Object status,created_at,body | Format-List

# macOS y Linux
curl -s https://www.githubstatus.com/api/v2/incidents.json | python3 -c "import sys,json;[print(i['impact'],i['status'],i['created_at'],i['resolved_at'],i['name']) for i in json.load(sys.stdin)['incidents'][:8]]"
curl -s https://www.githubstatus.com/api/v2/incidents.json | python3 -c "import sys,json;[print(u['status'],u['created_at'],u['body'][:90]) for u in json.load(sys.stdin)['incidents'][0]['incident_updates']]"
```

1. El primer comando lista los últimos ocho incidentes: su impacto, su estado, cuándo se abrieron y cuándo se resolvieron. Calcula a ojo cuánto duró cada uno.
2. El segundo muestra la historia del más reciente: cada actualización con su estado y su hora, de la última a la primera.
3. Compara el impacto (`none`, `minor`, `major`, `critical`) con la duración: ¿los críticos duran más o menos que los menores?

**Qué observar:** cada incidente es un ticket: tiene número, impacto (su prioridad), estados con nombre (`investigating`, `identified`, `monitoring`, `resolved`) y una hora para cada cambio de estado. Con `created_at` y `resolved_at` ya puedes calcular cuánto tardó en resolverse, que es el indicador del capítulo 12. Los incidentes cambian todos los días, así que tu lista será distinta de la de otra persona. Lo que no vas a ver es la parte interna: a quién se asignó y qué ticket de problema se abrió después. Eso queda en la mesa de ayuda.

## Diagnosticar y escalar a campo

Con el ticket asignado, empieza el diagnóstico. El operador del NOC junta pruebas sin moverse de su silla: las alarmas del equipo y de sus vecinos en la topología (capítulo 2), las gráficas de tráfico y de potencia óptica (capítulo 9), los registros del equipo (capítulo 4) y, si hace falta, pruebas a distancia como un ping desde el router del core o una lectura de la OLT. Todo lo que encuentra va al ticket como nota, con su hora. Una nota buena dice qué se miró, qué se vio y qué se descarta: «ping desde `CORE-1` y `CORE-2` hacia `AGR-SUR-1`: sin respuesta por las dos rutas. Descartado un problema de un solo enlace».

Cuando el NOC no alcanza, **escala** (*escalation*). Hay dos direcciones:

- **Escalamiento funcional**: el ticket pasa a quien sabe más de ese tema. Del operador al ingeniero de guardia (Rodrigo, en el curso), de él al especialista de transmisión o al fabricante del equipo.
- **Escalamiento jerárquico**: se avisa a una jefatura porque el incidente es grande o lleva demasiado tiempo. Beatriz, la jefa de turno, recibe ese aviso en los incidentes mayores.

Cuando la causa está en la calle, hace falta una persona en el lugar: una fibra cortada, una caja abierta, una batería agotada en un gabinete. Ahí el ticket del NOC pide una **orden de trabajo** (*work order*): el pedido formal para que una cuadrilla vaya, con la dirección, lo que se sabe y lo que hay que llevar. La orden no la maneja el NOC: la crea y la sigue el OSS, que agenda, despacha y recibe el cierre del técnico. El NOC solo necesita dos cosas de ella: que el número de la orden quede en el ticket y que el ticket se entere cuando la orden se cierra. Los detalles del despacho están en el capítulo [Fuerza de campo](https://aaramirez.github.io/oss/09-fuerza-de-campo.html) del curso OSS y en [Gestión de servicio en campo](https://aaramirez.github.io/gestion-de-servicio-en-campo/temario.html).

*Diagrama: **Escalar a campo.** Cinco participantes: el NOC, la mesa de ayuda, el OSS, la cuadrilla y el NMS; el tiempo corre hacia abajo. ① El NOC concluye que la causa está en la calle y lo anota en el ticket. ② La mesa de ayuda pide una orden de trabajo al OSS con la ubicación y lo que se sabe. ③ El OSS devuelve el número de la orden, que queda en el ticket. ④ El OSS despacha la cuadrilla. ⑤ La cuadrilla repara y cierra la orden con fotos y mediciones. ⑥ El NMS ve que los enlaces suben y despeja las alarmas. ⑦ El OSS avisa a la mesa que la orden se cerró, y ⑧ el NOC confirma el servicio y pasa el ticket a resuelto. A la derecha, las fases: diagnosticar, pedir, reparar y confirmar.* ([ver el diagrama](https://aaramirez.github.io/nms/11-tickets.html#11-diagrama-5))

Un detalle que ahorra horas: **la orden debe llevar lo que el NOC ya sabe**. En la madrugada del miércoles, Rodrigo pidió una medición con **OTDR** (*Optical Time-Domain Reflectometer*, reflectómetro óptico en el dominio del tiempo) desde la central Sur, que ubicó el corte del cable a 4,8 km. Esa distancia, puesta en el mapa de la ruta, apuntaba a una obra vial. La cuadrilla no tuvo que buscar: fue directo.

## Cerrar con causa raíz

Cerrar un ticket no es apretar un botón. Un cierre bien hecho tiene cuatro partes:

1. **Confirmación del servicio**: no basta con que la alarma se despeje. El operador mira que las sesiones de los clientes volvieron en el BNG y que el tráfico recuperó su nivel normal. En un ticket individual, se confirma con el cliente.
2. **Código de causa** (*cause code*): una categoría elegida de una lista fija, como «corte de fibra por terceros», «falla de energía comercial», «falla de hardware», «configuración» o «sin falla encontrada». La lista fija permite contar después.
3. **Descripción de la solución**: qué se hizo, en lenguaje que otro entienda dentro de seis meses.
4. **Vínculos**: al ticket padre o a los hijos, a la orden de trabajo, al problema si se abrió uno, al cambio si hizo falta.

El código de causa parece un trámite, pero es la materia prima de la gestión de problemas. Si en un trimestre los cortes de fibra por terceros suman el 40 % de los minutos sin servicio, hay una conversación que tener con las obras viales de la ciudad. Si «sin falla encontrada» crece, quizá el diagnóstico está fallando. Y si nadie elige bien el código, esas preguntas no tienen respuesta.

El ticket `INC-24117` se cerró a las 04:10 con causa «corte de fibra por terceros» y una nota: «los dos enlaces hacia el centro de datos van por el mismo cable». Esa nota abrió el problema `PRB-0412`. El incidente terminó esa madrugada; el problema sigue abierto hasta que la central Sur tenga dos caminos que no puedan cortarse con un mismo golpe. El capítulo 12 cuenta la noche completa y la reunión donde se decidió eso.

> **En la práctica.** Si trabajas en atención, antes de abrir un ticket mira si el cliente está dentro de una falla masiva y vincúlalo: te ahorra la conversación del reinicio y le asegura el aviso cuando vuelva el servicio. Si trabajas en el NOC, escribe notas que otro pueda seguir a las tres de la mañana y elige el código de causa con cuidado. Si trabajas en gerencia o en finanzas, pide los tickets agrupados por código de causa: dicen dónde se pierden las horas sin servicio y qué problema conviene atacar primero.

## Herramientas como ejemplos: GLPI, Jira Service Management y osTicket

Las mesas de ayuda del mercado hacen todo lo de este capítulo con nombres distintos. Tres ejemplos públicos muestran el abanico:

- **GLPI** es de código abierto y combina tickets con inventario de equipos. Tiene tickets padre e hijo, plazos por prioridad con pausa en espera y una API REST.
- **Jira Service Management**, de Atlassian, es comercial y está en la nube o en servidores propios. Ordena los tickets por tipo (incidente, problema, cambio) y tiene vínculos entre ellos, reglas de automatización y plazos con pausas configurables.
- **osTicket** es de código abierto y más simple: tickets, colas, plazos y respuestas por correo. Sirve como punto de partida para equipos chicos.

Hay otras plataformas grandes, como ServiceNow o BMC Helix, más usadas en empresas de gran tamaño. En telecomunicaciones existe además una forma estándar de que los sistemas se pasen tickets: la API **TMF621** del TM Forum, la asociación de la industria que define las interfaces del OSS. Un NMS, un OSS y una mesa de ayuda que la hablan pueden intercambiar tickets sin integraciones hechas a medida.

¿Cómo se conecta el NMS con ellas? Casi todos los NMS del mercado traen integraciones listas o permiten armarlas: Zabbix, por ejemplo, publica integraciones con Jira y con GLPI que abren el ticket cuando se activa una alarma y lo actualizan cuando se despeja. El capítulo 13 cuenta cómo se integran por APIs.

Elegir la herramienta importa menos que tres decisiones que valen para todas: **qué alarmas abren ticket** (solo las causas), **cómo se vinculan las llamadas** (por zona, no a ojo) y **qué códigos de causa se usan** (pocos, claros y obligatorios al cerrar).

Lo que te llevas de este capítulo cabe en una frase: **un corte, un ticket padre: los clientes se suman a la causa en vez de crear cuarenta investigaciones.** El ticket es la memoria del NOC: dice quién se ocupa, con qué plazo y cómo terminó, y bien agrupado convierte una noche de cuarenta llamadas en una sola investigación con cuarenta avisos al final.

### Pruébate

- **¿Qué diferencia hay entre un incidente y un problema?**
  Respuesta: El incidente es una interrupción que hay que restablecer cuanto antes; el problema es la causa de fondo de uno o varios incidentes, que se investiga para que no se repitan.
- **El enlace de la `OLT-NORTE-3` se satura todas las noches. ¿Qué tickets corresponden y en qué orden?**
  Respuesta: Un incidente cada noche (se mitiga), un problema que los junta y busca la causa (la OLT creció y su enlace no), y un cambio planificado que la resuelve (el segundo enlace de subida).
- **¿Por qué el NMS espera unos minutos antes de abrir un ticket automático, y por qué solo lo abre para las causas?**
  Respuesta: Para no abrir tickets por alarmas que se despejan solas, y para que un corte no abra un ticket por cada síntoma: los síntomas se agregan como notas al ticket de la causa.
- **¿Qué pasa con los tickets hijos cuando el ticket padre se resuelve?**
  Respuesta: Se resuelven en cascada y cada cliente que llamó recibe el aviso de que el servicio volvió.
- **Una clienta de la central Norte llama con un problema de Wi-Fi durante el corte de la central Sur. ¿Se vincula al ticket masivo?**
  Respuesta: No: está fuera de la zona del ticket masivo. Su ticket se atiende por separado; si se vinculara, nadie la atendería y recibiría un aviso falso de restablecimiento.
- **¿Por qué el reloj del plazo se detiene en espera, y por qué esa pausa debe llevar motivo?**
  Respuesta: Porque el NOC no puede cumplir un plazo que depende de un tercero, como la empresa eléctrica; el motivo evita que cualquier ticket incómodo quede en pausa para no vencer.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué cambió entre ITIL v3 e ITIL 4, y por qué la gestión de cambios pasó a llamarse «habilitación de cambios»?
   Pista: busca «ITIL 4 change enablement».
2. ¿Qué es una CMDB y cómo ayuda a saber qué servicios dependen de un equipo cuando se abre un ticket?
   Pista: busca «configuration management database ITIL».
3. ¿Qué es una matriz RACI y para qué sirve al definir quién hace qué en un proceso de tickets?
4. ¿Qué es un webhook y en qué se diferencia de consultar una API cada cierto tiempo?
   Pista: busca «webhook vs polling».
5. ¿Qué campos define la API TMF621 del TM Forum para un ticket, y cuáles se parecen a los de este capítulo?
   Pista: busca «TMF621 Trouble Ticket Management API».

### Para saber más

- [El NOC: monitoreo, alarmas e incidentes, capítulo 31 de Cómo funciona un telco](https://aaramirez.github.io/telco/31-el-noc.html) · lectura
- [Cuando se corta la fibra, capítulo 45 de Cómo funciona un telco](https://aaramirez.github.io/telco/45-cuando-se-corta-la-fibra.html) · lectura
- [Gestión de servicio, capítulo 10 del curso OSS](https://aaramirez.github.io/oss/10-gestion-de-servicio.html) · lectura
- [Documentación de usuario de GLPI (inglés)](https://glpi-user-documentation.readthedocs.io/) · referencia
- [Documentación de osTicket (inglés)](https://docs.osticket.com/en/latest/) · referencia
- [Integración de Zabbix con Jira (inglés)](https://www.zabbix.com/integrations/jira) · herramienta
