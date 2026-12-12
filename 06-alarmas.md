---
titulo: "Alarmas: eventos, severidades y ciclo de vida"
curso: "NMS: la gestión de red"
posicion: "Capítulo 06 de 13"
url: https://aaramirez.github.io/nms/06-alarmas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Alarmas: eventos, severidades y ciclo de vida

*Un equipo dice muchas cosas por minuto, y casi ninguna pide que alguien se levante de la silla. Este capítulo separa los eventos de las alarmas, gradúa su gravedad, sigue a una alarma desde que nace hasta que se cierra y muestra cómo umbrales, retardos y silencios evitan que el ruido tape lo importante.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/nms/06-alarmas.html.

El martes a las 14:05 llega al NMS de Fibra Ejemplo un mensaje de una sola línea: la ONT de la casa 1203 mandó su **último aviso** (*dying gasp*), el mensaje que una ONT alcanza a mandar cuando se queda sin energía. Daniela lo ve pasar en la lista de eventos. ¿Hay que hacer algo? ¿Mandar un técnico, llamar al cliente, despertar a alguien?

La respuesta es no. Una sola casa que se queda sin luz es, casi siempre, un enchufe, una regleta o un corte de electricidad en esa casa. El NMS lo registra, porque si el cliente llama, atención podrá ver qué pasó y a qué hora. Pero no le pide nada a nadie. Si esa misma línea llegara de trescientas casas en el mismo minuto, la historia sería otra.

La diferencia entre las dos situaciones es la diferencia entre un **evento** y una **alarma**, y todo este capítulo gira alrededor de ella. Un NMS que convierte cada evento en alarma ahoga al NOC; uno que no convierte ninguno lo deja ciego. El trabajo está en el medio.

## Evento frente a alarma

> **Imagínalo así.** Piensa en el tablero de un auto. El auto registra todo el tiempo cientos de cosas: la velocidad, la temperatura del motor, cada vez que abres una puerta. Eso son eventos: hechos que pasaron. Pero solo unas pocas encienden una luz en el tablero, y esas luces tienen dos rasgos. Piden que hagas algo («cargar combustible», «revisar el aceite») y **se quedan encendidas** hasta que el problema se resuelve. Eso es una alarma.

Un **evento** (*event*) es un hecho puntual que el NMS recibe o detecta: una trap de SNMP que dice que un puerto bajó, una línea de syslog, una medida que cruzó un límite, un equipo que no contestó una consulta. Tiene una hora y un origen, y nada más: pasó, y queda registrado.

Una **alarma** (*alarm*) es un **estado**: la condición de que algo está mal y alguien tiene que actuar. Nace de uno o varios eventos, dura mientras la condición sigue y se apaga cuando la condición desaparece. Por eso una alarma tiene lo que un evento no tiene: una gravedad, un dueño, una historia y un final.

La conversión la hace el **motor de reglas** (*rules engine*) del NMS, la pieza que el capítulo 1 llamó motor de alarmas. Cada regla dice, en esencia: «si llega un evento de este tipo, de este origen, y se cumple esta condición, abre (o cierra) tal alarma con tal severidad». Las reglas más comunes son tres:

- **Por evento**: una trap `linkDown` en un puerto de un router del core abre una alarma; la trap `linkUp` del mismo puerto la cierra. El par que abre y cierra se llama **evento de despeje** (*clearing event*).
- **Por umbral**: una medida que cruza un límite abre una alarma, y la cierra cuando vuelve a la zona normal. Es el caso del lunes: el enlace de la `OLT-NORTE-3` al 96 %.
- **Por ausencia**: un equipo que no responde tres consultas seguidas abre la alarma «equipo inalcanzable». Aquí el evento es un silencio.

*Diagrama: **De evento a alarma, y de vuelta.** Cinco participantes: el router `CORE-2`, el colector, el motor de reglas, la lista de alarmas y Daniela en el NOC; el tiempo corre hacia abajo. En el nacimiento (① a ④), el router manda una trap `linkDown` de un puerto, el colector la convierte en un evento con hora, origen y tipo, el motor la compara con sus reglas y abre una alarma mayor, y la alarma aparece en la lista de Daniela. En la atención (⑤), Daniela la reconoce: queda a su nombre. En el despeje (⑥ a ⑧), llega la trap `linkUp`, el motor encuentra la alarma abierta del mismo puerto y la marca despejada. En el cierre (⑨), pasados unos minutos sin que vuelva, la alarma se cierra y pasa al historial. A la derecha, las cuatro fases y cuánto tardan.* ([ver el diagrama](https://aaramirez.github.io/nms/06-alarmas.html#06-diagrama-1))

Una consecuencia importante: **casi ningún evento debe convertirse en alarma**. En un NMS sano, de cada cien eventos que entran, salen una o dos alarmas. El resto se guarda, porque sirve para investigar después (el capítulo 4 lo muestra con syslog), pero no le pide nada a nadie. El último aviso de la casa 1203 es un evento. El de trescientas casas a la vez, como el del viernes en la central Lago, es una alarma, y el capítulo 7 muestra cómo se arma con esa suma.

## Severidades: crítica, mayor, menor, advertencia y despejada

No todas las alarmas pesan igual. La **severidad** (*severity*) dice qué tan grave es una alarma y, por lo tanto, qué tan rápido hay que actuar. La escala más usada en telecomunicaciones viene de la recomendación **X.733** de la **UIT-T** (el sector de normas de telecomunicaciones de la Unión Internacional de Telecomunicaciones), que la llama «severidad percibida» (*perceived severity*) y define seis valores. Casi todas las plataformas los usan, aunque cambien los colores y los nombres:

| Severidad | Qué significa (X.733) | Ejemplo en Fibra Ejemplo | Qué se espera |
|---|---|---|---|
| **Crítica** (*critical*) | El servicio está caído y hay que restablecerlo ya | Se cae la tarjeta 5 de la `OLT-NORTE-1`: unas 205 casas de Las Acacias sin servicio | Acción inmediata, de día o de noche |
| **Mayor** (*major*) | El servicio está degradado de forma urgente | El enlace de la `OLT-NORTE-3` pasa del 95 % | Acción en minutos |
| **Menor** (*minor*) | Hay una falla que todavía no afecta el servicio, pero puede hacerlo | Una de las dos fuentes de energía de un BNG falló; la otra sigue | Acción en horas, en horario normal |
| **Advertencia** (*warning*) | Algo podría convertirse en falla | La potencia óptica de un puerto viene bajando hace una semana | Revisar y planificar |
| **Indeterminada** (*indeterminate*) | No se puede saber la gravedad | Un equipo nuevo manda una trap que el NMS no conoce | Clasificar la regla |
| **Despejada** (*cleared*) | La condición terminó | El puerto volvió | Nada: es el aviso de que se apagó |

*Diagrama: **La escala de severidades.** Cinco escalones, de la crítica arriba a la advertencia abajo, con la despejada al costado como la luz que se apaga. Para cada escalón: el color que usa el tablero, un ejemplo de Fibra Ejemplo, cuánto se espera para actuar y si despierta a alguien de noche. A la derecha, una barra con la proporción sana de un NOC: muy pocas críticas, algunas mayores, más menores y advertencias. Si la barra se invierte y casi todo es crítico, la escala ya no sirve.* ([ver el diagrama](https://aaramirez.github.io/nms/06-alarmas.html#06-diagrama-2))

Dos reglas prácticas sobre la severidad. La primera: **la severidad la define el impacto, no el equipo**. Un puerto caído en un router del core puede ser crítico o menor según si tiene respaldo; un ventilador detenido es menor hasta que la temperatura sube. Por eso las buenas reglas miran el contexto, y el capítulo 7 suma la información del inventario para saber a cuántos clientes afecta. La segunda: **si todo es crítico, nada es crítico**. Cuando un equipo de ingeniería sube la severidad de una alarma «para que le hagan caso», le quita valor a todas las demás.

La severidad también decide **adónde va** la alarma: las críticas despiertan a la guardia, las menores esperan al turno de día. Ese ruteo es tema del capítulo 8.

## El ciclo de vida: activa, reconocida, despejada y cerrada

Una alarma tiene una vida con estados fijos. Conocerlos evita la pregunta más repetida en un NOC: «¿alguien está viendo esto?».

1. **Activa** (*active*, también *raised*): la condición existe y nadie la tomó. Aparece arriba en la lista, con su color.
2. **Reconocida** (*acknowledged*): una persona dijo «la vi, es mía». La alarma sigue activa (el problema no se resolvió), pero ya tiene dueño y deja de reclamar atención. Reconocer no es arreglar.
3. **Despejada** (*cleared*): la condición terminó, porque llegó el evento de despeje o la medida volvió a lo normal. Puede pasar con la alarma reconocida o sin reconocer: un puerto que baja y sube solo en diez segundos se despeja antes de que nadie lo mire.
4. **Cerrada** (*closed*): la alarma sale de la lista y pasa al historial. Algunas plataformas cierran solas las despejadas después de un tiempo; otras exigen que una persona confirme y anote la causa.

*Diagrama: **El ciclo de vida de una alarma.** Cuatro estados en fila: activa (en rojo), reconocida (en naranja), despejada (en verde) y cerrada (en gris). Las flechas dicen qué hace pasar de uno a otro: una persona reconoce, llega el evento de despeje, vence el tiempo o una persona cierra. Hay un atajo de activa a despejada, para las que se resuelven solas sin que nadie las toque, y una flecha de vuelta de despejada a activa, para cuando la condición regresa antes del cierre. Debajo de cada estado, quién lo cambia: el NMS o una persona.* ([ver el diagrama](https://aaramirez.github.io/nms/06-alarmas.html#06-diagrama-3))

Dos detalles del ciclo que tienen consecuencias. Una alarma **despejada que vuelve** antes de cerrarse debe reactivarse, no abrir una nueva: si no, el historial muestra diez fallas donde hubo una. Y el tiempo entre que una alarma se activa y alguien la reconoce es un indicador del NOC: el **tiempo hasta reconocer** (*mean time to acknowledge*, MTTA), que el capítulo 12 mide junto con otros.

Las alarmas reconocidas que se quedan semanas en la lista también son un síntoma. Si una alarma está reconocida desde hace un mes y nadie la arregla, o el problema no importa (y la regla sobra) o importa y nadie es dueño de resolverlo (y eso es un problema de proceso, que el capítulo 11 trata con los tickets).

## Umbrales fijos, con histéresis y dinámicos

Muchas alarmas nacen de una medida que cruza un límite: el **umbral** (*threshold*). Parece lo más simple del mundo, y es donde más ruido se fabrica.

**El umbral fijo** dice: «si el uso del enlace pasa del 85 %, alarma mayor». Funciona bien con señales tranquilas. Pero el tráfico no es tranquilo: sube y baja de un minuto al siguiente. Si el enlace de la `OLT-NORTE-3` anda entre el 83 % y el 88 % toda la tarde, cruza el 85 % hacia arriba y hacia abajo decenas de veces, y cada cruce abre y cierra una alarma. Son cuarenta alarmas para un solo hecho: «el enlace anda cerca del límite».

> **Imagínalo así.** El termostato de una casa no prende la calefacción a 20 grados y la apaga a 20 grados: si lo hiciera, se prendería y apagaría cada pocos segundos. La prende a 19 y la apaga a 21. Esa banda entre los dos valores es la histéresis, y es la que evita que el aparato se vuelva loco.

**El umbral con histéresis** (*hysteresis*) usa dos valores: uno para **activar** y otro, más bajo, para **despejar**. «Alarma mayor al pasar del 85 %; se despeja recién al bajar del 75 %». Mientras el enlace oscile entre el 80 % y el 88 %, la alarma se abre una vez y se queda abierta, que es exactamente lo que se quiere decir.

A la histéresis se le suma casi siempre una **persistencia** (*persistence*, en algunas plataformas *for* o «duración»): la condición tiene que durar un tiempo mínimo antes de abrir la alarma. «Más del 85 % durante 3 lecturas seguidas». Un pico de un minuto no alarma; tres minutos seguidos, sí. El costo es que la alarma llega más tarde, y ese es el equilibrio de todo este capítulo: **cada filtro que quita ruido agrega demora**.

*Diagrama: **El mismo tráfico, tres reglas.** Arriba, dos horas del uso del enlace de la `OLT-NORTE-3`, una línea que sube desde el 70 % y oscila alrededor del 85 %. Debajo, tres franjas que muestran cuándo hay una alarma abierta. Con umbral fijo al 85 %, la franja está llena de rayitas: doce alarmas cortas. Con histéresis (activa al 85 %, despeja al 75 %), una sola franja larga. Con histéresis y persistencia de tres minutos, la misma franja larga empieza un poco más tarde. A la derecha, el número de alarmas de cada regla y cuánto tardó la primera.* ([ver el diagrama](https://aaramirez.github.io/nms/06-alarmas.html#06-diagrama-4))

**El umbral dinámico** (*dynamic threshold*) no es un número fijo sino lo **normal** para ese equipo a esa hora. Un enlace al 85 % un lunes a las 21:40 puede ser normal; el mismo 85 % un martes a las 4 de la mañana es rarísimo y merece mirarse. El NMS aprende la **línea base** (*baseline*) de cada serie con las semanas anteriores y alarma cuando la medida se aleja mucho de ella. Es poderoso y también más difícil de explicar («¿por qué alarmó con 60 %?»); el capítulo 9 enseña cómo se arma la línea base. En la práctica, los umbrales fijos con histéresis cubren la mayoría de los casos, y los dinámicos se reservan para medidas con un ritmo diario muy marcado.

Ajusta tú las reglas sobre el lunes de la `OLT-NORTE-3`.

> **Laboratorio interactivo: Ajusta el umbral**
>
> Seis horas del enlace de subida de la `OLT-NORTE-3`, el lunes de 18:00 a 24:00, medido cada minuto. Mueve el umbral de activación, la histéresis y la persistencia, y mira cuántas alarmas se abren, cuánto tiempo pasan abiertas y a qué hora llega la primera. Busca una combinación que dé una sola alarma y que llegue antes de las 21:40.
>
> Datos de ejemplo del lunes, de 18:00 a 24:00. La línea punteada vertical marca las 21:40, cuando el tablero muestra el 96 %.
>
> Se usa en la página: https://aaramirez.github.io/nms/06-alarmas.html#06-lab-1

### Práctica (en el navegador): Mira las reglas de alarma de un sistema real

El servidor de demostración del proyecto Prometheus publica sus reglas de alarma. Vas a leerlas, sin cuenta y sin cambiar nada, para encontrar en ellas las ideas de este capítulo.

1. Abre [la página de reglas del servidor de demostración](https://prometheus.demo.prometheus.io/rules) y busca el grupo `node-exporter`.
2. Busca la regla `NodeFilesystemSpaceFillingUp`. Aparece dos veces. Compara las dos: qué cambia en la condición (`expr`), en la duración (`for`) y en la etiqueta `severity`.
3. Anota tres reglas con `for` distinto de cero y su duración.
4. Abre [la página de alertas](https://prometheus.demo.prometheus.io/alerts) y mira en qué estado está cada regla: *inactive*, *pending* o *firing*.

**Qué observar:** la misma condición (un disco que se llenará pronto) tiene dos reglas, con distinto umbral y distinta severidad: `warning` con más tiempo por delante y `critical` cuando falta menos. Eso es graduar la severidad por impacto. El campo `for` es la persistencia: la condición tiene que durar ese tiempo antes de disparar, y mientras tanto la alerta está *pending*. La alerta `Watchdog` está siempre disparada a propósito, para comprobar que la cadena de avisos funciona: si un día no llega, el problema es el sistema de alarmas. Las reglas y los estados pueden cambiar con el tiempo.

## Alarmas que suben y bajan y la deduplicación

Hay una fuente de ruido que no tiene que ver con umbrales: el **aleteo** (*flapping*). Un puerto con un conector sucio o un transceptor que falla baja y sube, baja y sube, a veces decenas de veces por hora. Cada bajada manda una trap `linkDown` y cada subida, una `linkUp`. Sin defensas, el NOC recibe una alarma nueva cada pocos minutos, todas iguales, y en algún momento deja de mirarlas.

Tres herramientas, que se combinan, lo controlan:

- **Deduplicación** (*deduplication*): si llega un evento que abriría una alarma idéntica a una que ya está abierta (mismo equipo, mismo puerto, mismo tipo), no se abre otra: se suma uno a un **contador de repeticiones** de la existente y se actualiza la hora del último. Una alarma que dice «se repitió 23 veces» informa mucho más que 23 alarmas.
- **Retardo** (*delay*, también *hold-down*): esperar un tiempo antes de abrir la alarma, por si el puerto vuelve solo, y otro antes de despejarla, por si se vuelve a caer. Es la misma idea que la persistencia de los umbrales, y la misma que el `hold-time` que los equipos tienen en sus propios puertos (lo viste en el modelo de OpenConfig del capítulo 5).
- **Detección de aleteo** (*flap detection*): si un puerto cambia de estado más de N veces en M minutos, el NMS deja de abrir y cerrar alarmas por cada cambio y abre **una** alarma distinta: «puerto inestable». Esa alarma es la que pide una acción concreta, que es mandar a alguien a limpiar el conector o cambiar el transceptor.

*Diagrama: **Un puerto que aletea, cuatro maneras de verlo.** Una línea de tiempo de una hora, de 3:00 a 4:00. Arriba, los eventos crudos: rayitas rojas (bajó) y verdes (subió), apretadas en tres racimos, y una caída larga de seis minutos en el medio. Debajo, cuatro franjas con las alarmas que deja cada técnica. Sin defensas, cada bajada es una alarma: 14. Con deduplicación, cada racimo queda en una sola alarma que suma repeticiones (×4, ×4, ×5) y la caída larga en otra: 4. Con un retardo de 30 segundos para abrir, las bajadas cortas desaparecen y solo queda la caída larga, avisada 30 segundos tarde. Con detección de aleteo, una sola alarma «puerto inestable» cubre los racimos y pide limpiar el conector, y la caída larga suena aparte. A la derecha, cuántas alarmas deja cada técnica y cuándo avisa la caída larga.* ([ver el diagrama](https://aaramirez.github.io/nms/06-alarmas.html#06-diagrama-5))

El retardo tiene un costo que el NOC tiene que conocer: si se espera 60 segundos antes de alarmar, toda caída real se conoce 60 segundos más tarde. Para un puerto que alimenta a 205 casas, un minuto es mucho; para un puerto de un enlace con respaldo, no importa. Otra vez: el ajuste depende del impacto.

> **Laboratorio interactivo: Enlace inestable**
>
> Una hora del puerto que une la `OLT-OESTE-2` con el `AGR-OESTE-1`, que tiene un conector sucio. Activa la deduplicación, mueve el retardo para abrir y para despejar, y la detección de aleteo, y mira cuántas alarmas y notificaciones salen. Fíjate en la caída larga de verdad que hay en el medio: ¿cuánto tarda cada combinación en avisarla?
>
> Datos de ejemplo, de 3:00 a 4:00: el puerto de la `OLT-OESTE-2` hacia el `AGR-OESTE-1` baja y sube por un conector sucio, y a las 3:31 se cae de verdad durante seis minutos.
>
> Se usa en la página: https://aaramirez.github.io/nms/06-alarmas.html#06-lab-2

## Silenciar durante el mantenimiento planificado

Una noche cualquiera, ingeniería tiene una **ventana de mantenimiento** (*maintenance window*) para actualizar el software del `BNG-NORTE-2`, el BNG de respaldo de la central Norte. Durante la actualización el equipo se reinicia dos veces, sus puertos bajan y suben, y sus sesiones con el `BNG-NORTE-1` se cortan. Todo eso es esperado. Si el NMS no lo sabe, a las 2:00 Daniela ve veinte alarmas críticas y despierta a Rodrigo, el ingeniero de guardia, que justamente está haciendo la actualización.

Para eso existe el **silencio** (*silence*, también *suppression* o modo de mantenimiento): una regla temporal que dice «entre las 2:00 y las 4:00, las alarmas de `BNG-NORTE-2` se registran pero no se notifican ni se muestran como nuevas». Las buenas prácticas son pocas y firmes:

- **Por equipo y por tiempo, nunca abierto.** Un silencio sin hora de fin es una alarma apagada para siempre. Todo silencio vence solo.
- **Atado a un cambio aprobado.** Lo crea quien tiene la ventana, con el número del cambio (el capítulo 11 explica qué es un cambio) y un comentario.
- **Lo más chico posible.** Se silencia el equipo que se toca, no la central entera. Si durante la ventana se cae otro equipo, esa alarma tiene que sonar.
- **Revisar al final.** Al vencer el silencio, toda alarma que siga abierta es un problema real: la actualización dejó algo mal.

Hay una variante para un caso distinto: la alarma de un problema conocido que no se puede arreglar hoy, por ejemplo un ventilador que se cambiará el jueves cuando llegue el repuesto. En vez de silenciarla, algunas plataformas permiten **archivarla temporalmente** (*shelve*): sale de la vista con un vencimiento y un motivo, y vuelve sola si no se resolvió.

## La fatiga de alarmas: cuando el NOC deja de mirar

Todo lo anterior apunta a un enemigo: la **fatiga de alarmas** (*alarm fatigue*). Cuando una persona recibe más alarmas de las que puede atender, o cuando la mayoría no exigen nada, el cerebro aprende a ignorarlas. No es pereza: es la misma adaptación que hace que dejes de oír el tic tac de un reloj. El problema es que el cerebro no distingue: deja de oír también la alarma que importaba.

La industria de procesos (refinerías, plantas químicas), donde una alarma ignorada puede costar vidas, estudió el tema a fondo. Sus guías de referencia, la **EEMUA 191** y la norma **ISA-18.2**, consideran manejable, en operación normal, alrededor de **una alarma cada diez minutos por operador**, y piden que cada alarma tenga una respuesta definida. Un NOC no es una refinería, pero la cuenta sirve: si Daniela recibe una alarma por minuto durante toda la noche, no puede atender ninguna bien.

Las señales de que un NOC está fatigado se reconocen:

- Alarmas críticas que llevan horas sin reconocer.
- Reglas de correo que mandan los avisos a una carpeta que nadie abre.
- Frases como «esa siempre está roja, no le hagas caso».
- Incidentes que se conocen por los clientes aunque el NMS los había alarmado.

El remedio no es una herramienta nueva sino una disciplina: revisar periódicamente las reglas con un criterio simple, **cada alarma debe exigir una acción**. Las que nunca llevaron a una acción se borran o se bajan a evento. Las que se repiten se arreglan en su causa. Y se mide: cuántas alarmas por turno, qué porcentaje se reconoce a tiempo, cuáles son las diez que más suenan.

> **Un caso real.** Un operador FTTH de la región revisó un mes de alarmas de su NOC y encontró que diez reglas producían más de la mitad de todo el volumen. Siete eran avisos de umbral sin histéresis sobre enlaces que vivían cerca del límite; dos eran puertos de clientes empresa que aleteaban por equipos viejos del cliente; una era la temperatura de una sala cuyo sensor estaba mal calibrado. Agregó histéresis y persistencia a las siete, pasó los puertos de clientes a una alarma de inestabilidad con aviso al ejecutivo de cuenta y recalibró el sensor. El volumen bajó a menos de la mitad sin quitar ninguna alarma que hubiera llevado a una acción en ese mes. El cambio que más notó el NOC no fue el número, sino que volvió a mirar la lista.

> **En la práctica.** Si trabajas en el NOC, reconoce una alarma solo cuando de verdad te haces cargo, y anota qué hiciste: el siguiente turno lo va a leer. Si trabajas en ingeniería, cada regla que creas es una promesa de que alguien va a actuar cuando suene: si no sabes qué acción pide, no la crees todavía. Si trabajas en atención o en ventas, cuando un cliente empresa dice «su red se corta todo el tiempo», pide la historia de alarmas de su puerto: el aleteo deja rastro aunque cada corte dure segundos.

Lo que te llevas de este capítulo cabe en una regla: **una alarma que no exige una acción es ruido, y el ruido apaga la atención del NOC.** Por eso casi ningún evento se convierte en alarma, cada alarma tiene una severidad que dice qué tan rápido actuar, y umbrales con histéresis, retardos, deduplicación y silencios trabajan para que lo que suena sea lo que importa.

### Pruébate

- **¿Qué diferencia hay entre un evento y una alarma?**
  Respuesta: Un evento es un hecho puntual que queda registrado (una trap, una línea de syslog, una medida). Una alarma es un estado que pide una acción: tiene severidad, dueño, historia y final, y dura mientras la condición sigue.
- **¿Por qué el último aviso de la ONT de la casa 1203 no abre una alarma, y el de trescientas ONT a la vez sí?**
  Respuesta: Porque una sola casa sin energía suele ser un enchufe o un corte en esa casa, sin nada que hacer en la red; trescientas a la vez indican un corte de electricidad en una zona, que afecta a muchos clientes y pide avisar y seguir el caso.
- **¿Qué significa reconocer una alarma?**
  Respuesta: Que una persona la vio y se hizo cargo. La alarma sigue activa hasta que la condición termina: reconocer no es arreglar.
- **Un enlace oscila entre el 82 % y el 88 % toda la tarde y el umbral fijo es 85 %. ¿Qué pasa y cómo se corrige?**
  Respuesta: Se abren y cierran muchas alarmas por un solo hecho. Se corrige con histéresis (activar al 85 % y despejar, por ejemplo, al 75 %) y con persistencia (exigir que dure varias lecturas).
- **¿Qué costo tiene agregar un retardo de 60 segundos antes de abrir una alarma?**
  Respuesta: Que toda caída real se conoce 60 segundos más tarde.
- **¿Qué tres reglas debe cumplir un silencio por mantenimiento?**
  Respuesta: Tener hora de fin, estar atado a un cambio aprobado y abarcar solo los equipos que se tocan; al vencer, se revisa lo que siga abierto.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué otros campos define la recomendación X.733 para una alarma, además de la severidad, como el tipo de evento o la causa probable?
   Pista: busca «X.733 event type probable cause».
2. ¿Cómo funciona la amortiguación de rutas (*route flap damping*) de BGP y qué tiene en común con la detección de aleteo de un NMS?
   Pista: busca «BGP route flap damping [RFC 2439](https://www.rfc-editor.org/rfc/rfc2439)».
3. ¿Qué es la norma ISA-18.2 y qué etapas propone para el ciclo de vida de la gestión de alarmas en una planta?
   Pista: busca «ISA-18.2 alarm management lifecycle».
4. ¿Qué técnicas estadísticas usan las plataformas de monitoreo para calcular umbrales dinámicos, como la desviación estándar móvil o la estacionalidad?
   Pista: busca «dynamic thresholds anomaly detection seasonality monitoring».
5. ¿Qué estudios hay sobre la fatiga de alarmas en hospitales y qué aprendieron de ellos otras industrias?
   Pista: busca «alarm fatigue hospital monitors».

### Para saber más

- [UIT-T X.733: función de notificación de alarmas (inglés)](https://www.itu.int/rec/T-REC-X.733) · norma
- [Reglas de alertas en Prometheus (inglés)](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/) · referencia
- [Alertmanager: agrupar, inhibir y silenciar (inglés)](https://prometheus.io/docs/alerting/latest/alertmanager/) · referencia
- [RFC 3877: la MIB de alarmas (inglés)](https://www.rfc-editor.org/rfc/rfc3877) · norma
- [El NOC, capítulo 31 de Cómo funciona un telco](https://aaramirez.github.io/telco/31-el-noc.html) · lectura
