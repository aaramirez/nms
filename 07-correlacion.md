---
titulo: "Correlación y causa raíz: de mil alarmas a una"
curso: "NMS: la gestión de red"
posicion: "Capítulo 07 de 13"
url: https://aaramirez.github.io/nms/07-correlacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Correlación y causa raíz: de mil alarmas a una

*Cuando se corta una fibra troncal, al NMS no le llega una alarma: le llegan miles de eventos, casi todos síntomas. Este capítulo muestra cómo se agrupan por topología, por tiempo y por patrón hasta quedar en una sola causa, cómo se distingue un apagón de un corte de fibra y cómo se calcula a quién afecta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/nms/07-correlacion.html.

Es miércoles, son las 00:14:03. En una avenida del sur de la ciudad, una retroexcavadora que trabaja de noche para no cortar el tránsito engancha un ducto y arranca el cable de fibra que une la central Sur con el centro de datos de Fibra Ejemplo. Dentro de ese cable viajan los dos enlaces que conectan el router de agregación de la central, `AGR-SUR-1`, con los dos routers del core, `CORE-1` y `CORE-2`.

En el NOC, Daniela ve cómo la lista de alarmas se llena. En el primer minuto entran más de mil quinientos eventos; a las 00:16, más de tres mil. Hay traps de los routers del core, equipos que no contestan, puertos sin datos, pruebas de servicio que fallan, avisos del servidor de autenticación. Leídos uno por uno, son trescientas alarmas distintas. Pero no son trescientos problemas: es **uno**.

Este capítulo explica cómo el NMS llega de esos tres mil eventos a una frase: «corte de la troncal Sur–centro de datos; afecta a toda la central Sur». A ese trabajo se le llama **correlación** (*correlation*). Lo que pasa después con esa frase (a quién se llama, qué se comunica, cómo se repara) es el incidente mayor del capítulo 12. Aquí nos quedamos en el diagnóstico.

## La tormenta de alarmas: un corte, cientos de avisos

> **Imagínalo así.** Cuando se corta la luz en un edificio, no suena un solo aviso. Suena la alarma del ascensor detenido, la del portón que no abre, la de cada heladera que se calienta, el detector de humo que se queda sin red, y cada vecino llama al portero. El portero que atiende cada llamada por separado pasa la noche corriendo. El que mira el tablero de entrada ve una sola cosa: se cayó la acometida eléctrica del edificio. Todo lo demás son consecuencias.

A una avalancha de alarmas con una misma causa se le llama **tormenta de alarmas** (*alarm storm*). La del miércoles tiene una particularidad que conviene entender bien: **casi ninguno de los equipos afectados habla**. Los de la central Sur siguen encendidos y funcionando, pero quedaron aislados: sus traps y sus mensajes de syslog no tienen por dónde llegar al NMS, porque la **red de gestión** (`10.10.0.0/16`) viaja por la misma troncal que se cortó. El NMS se entera de cuatro maneras:

- **Lo que dicen los vecinos vivos.** `CORE-1` y `CORE-2`, del lado del centro de datos, ven caer sus puertos hacia la central Sur y lo avisan con traps (`linkDown`), con alarmas de **pérdida de señal óptica** en el transceptor y con mensajes de syslog de su protocolo de rutas, que pierde a su vecino. Como sus protocolos reintentan, repiten los mensajes.
- **El silencio de los aislados.** El NMS deja de recibir respuestas de los doce equipos que vigila en la central Sur: el `AGR-SUR-1`, los dos BNG (`BNG-SUR-1` y `BNG-SUR-2`), las seis OLT (`OLT-SUR-1` a `OLT-SUR-6`), el conmutador de gestión, la planta de energía y el sensor de ambiente. Cada equipo que no contesta el ping ni el SNMP es un evento, y cada métrica que se queda sin dato, otro.
- **Las pruebas de servicio.** El NMS hace cada minuto pruebas desde el centro de datos hacia algunos clientes de prueba en cada central (una consulta de nombres, una descarga corta). Las de la central Sur empiezan a fallar.
- **Los servidores que extrañan a alguien.** El servidor de autenticación (RADIUS) deja de recibir mensajes de los BNG de la central Sur y lo avisa.

*Diagrama: **Dos minutos de tormenta.** Un gráfico de barras apiladas, una barra cada diez segundos, de 00:14:00 a 00:16:00. Cada barra se divide por el origen de los eventos: métricas sin dato (la mayoría, en gris), equipos que no responden, traps y syslog de los routers del core, pruebas de servicio y avisos del RADIUS. La primera barra, antes del corte, casi no se ve. A partir de 00:14:10 suben de golpe las traps del core, que llegan primero; los equipos sin respuesta y las métricas vacías aparecen después, a medida que vencen las consultas, con dos olas que coinciden con los ciclos de sondeo de un minuto. A la derecha, el total: 3.214 eventos, que las reglas del capítulo 6 convierten en 302 alarmas.* ([ver el diagrama](https://aaramirez.github.io/nms/07-correlacion.html#07-diagrama-1))

Lo que se ve en la figura importa para el diagnóstico: **los primeros eventos no son los más numerosos, son los más cercanos a la causa**. Las traps de los routers del core llegan en segundos, porque esos equipos ven caer su puerto y avisan solos. Las ausencias tardan, porque el NMS necesita que venzan varias consultas antes de declarar que un equipo no responde. Esa diferencia de tiempos ya es una pista.

Las reglas del capítulo 6 (deduplicación, persistencia, conversión de eventos en alarmas) bajan los 3.214 eventos a 302 alarmas. Es una mejora de diez a uno, y no alcanza: nadie puede atender trescientas alarmas a la vez. Lo que falta es preguntar **qué tienen en común**.

## Correlación por topología: si el padre cae, los hijos no son la causa

La herramienta más poderosa es la topología. El capítulo 2 mostró cómo el NMS arma el mapa de la red y, con él, las **dependencias padre e hijo** (*parent-child dependencies*): para llegar desde el NMS hasta la `OLT-SUR-3`, el camino pasa por `CORE-1` o `CORE-2`, por la troncal y por el `AGR-SUR-1`. El `AGR-SUR-1` es el **padre** de la OLT; la OLT es su **hija**. Y la OLT, a su vez, es madre de sus puertos PON y de las ONT que cuelgan de ellos.

La regla de correlación es simple: **si el padre no responde, la falta de respuesta de los hijos no es una causa sino una consecuencia**. El NMS no puede saber si la `OLT-SUR-3` está apagada o si simplemente no le llegan las preguntas; por eso no la marca como **caída** (*down*) sino como **inalcanzable** (*unreachable*), y la cuelga como síntoma de la alarma de su padre. Esa misma idea, con esos mismos nombres, la usan muchos sistemas de monitoreo, entre ellos Nagios, uno de los más antiguos de código abierto.

*Diagrama: **El árbol de dependencias de la central Sur.** Arriba, el NMS en el centro de datos, con `CORE-1` y `CORE-2`. De cada router baja un enlace hacia el `AGR-SUR-1`; los dos enlaces van dibujados dentro de un mismo tubo punteado, la troncal, con una cruz en el medio. Del `AGR-SUR-1` cuelgan los dos BNG, las seis OLT, el conmutador de gestión, la planta de energía y el sensor de ambiente; de cada OLT, sus puertos PON. En naranja, la causa (la troncal) y lo que el NMS ve con certeza: los dos puertos caídos en los routers del core. En gris claro, todo lo que queda debajo: inalcanzable, no caído. A la derecha, la cuenta: 6 alarmas en los dos routers del core, lo único que el NMS ve con certeza, frente a 282 alarmas de equipos inalcanzables y puertos sin datos colgadas del `AGR-SUR-1`.* ([ver el diagrama](https://aaramirez.github.io/nms/07-correlacion.html#07-diagrama-2))

Con esa sola regla, las 302 alarmas del miércoles se ordenan. Las 270 alarmas de puertos sin datos de las seis OLT cuelgan de sus OLT; las doce de equipos inalcanzables cuelgan del `AGR-SUR-1`; y el `AGR-SUR-1` cuelga de los dos enlaces caídos. Quedan arriba las alarmas de los dos routers del core, que son lo único que el NMS ve con certeza.

Para que esto funcione hacen falta tres cosas, y fallan seguido:

1. **El mapa tiene que estar al día.** Si el NMS cree que la `OLT-SUR-5` cuelga de otro router, su alarma queda suelta, como si fuera un problema aparte. El capítulo 2 explica cómo se mantiene vivo el mapa.
2. **La dependencia se mide desde el NMS.** «Padre» quiere decir «por dónde pasan las preguntas del NMS», que no siempre coincide con por dónde pasa el tráfico de los clientes.
3. **Ver el otro lado ayuda.** Algunos operadores dan a cada central un segundo camino de gestión, independiente de la troncal (por ejemplo, un router con un módem de telefonía móvil). Con él, el NMS sigue viendo los equipos de la central durante el corte y puede confirmar que están encendidos: la diferencia entre «inalcanzable» y «caído» deja de ser una suposición.

Lo que el NMS hace con las preguntas que no vuelven, lo puedes hacer tú con tu propia conexión: el camino hasta un servidor de Internet también es una cadena de padres e hijos.

### Práctica (en la terminal): Arma la cadena de padres hasta un servidor

Vas a usar **traceroute** (en Windows, `tracert`), la herramienta que muestra cada **salto** (*hop*), cada router por el que pasa un paquete hasta su destino. Solo mide: no cambia nada.

```
# Windows
tracert -d 1.1.1.1

# macOS y Linux
traceroute -n 1.1.1.1
```

1. Anota los primeros cinco saltos: la dirección y el tiempo de cada uno.
2. Identifica tu router de casa (el primer salto) y el primer equipo del operador (el siguiente, a veces una dirección `100.64.x.x` o `10.x.x.x`).
3. Piensa: si el segundo salto dejara de funcionar, ¿qué pasaría con las respuestas de todos los saltos siguientes?

**Qué observar:** la lista es una cadena de dependencias vista desde tu computadora: cada salto es el padre de todos los que vienen después. Si un salto intermedio se cayera, todos los siguientes dejarían de responder a la vez, y no tendría sentido investigar cada uno: el problema sería el primero que falla. Es exactamente lo que hace la correlación por topología. Algunos saltos responden con asteriscos (`*`) aunque el camino funcione, porque esos routers no contestan a estas pruebas por política: un NMS tampoco debe concluir que un equipo está caído solo porque no responde a una pregunta. El camino y los tiempos dependen de tu operador.

## Correlación por tiempo y por patrón

La topología no lo resuelve todo. Hay alarmas que no tienen un padre claro en el mapa, como las pruebas de servicio o el aviso del RADIUS, y hay causas que el mapa no conoce. Para eso hay otras dos herramientas, que se usan juntas.

**Por tiempo.** Las alarmas que empiezan dentro de una misma **ventana** (*time window*) corta, por ejemplo dos minutos, probablemente tienen que ver entre sí. Es útil para agrupar, pero peligroso si se usa solo. A las 00:15:10 del miércoles, en medio de la tormenta, también se abre una alarma menor de verdad: falla una de las dos fuentes de energía del `BNG-NORTE-2`, en otra central y sin ninguna relación con el corte. Una correlación solo por tiempo la metería en la misma bolsa y nadie la atendería hasta días después. **El tiempo sugiere; la topología o el patrón confirman.**

**Por patrón.** Una **regla de patrón** (*pattern rule*) describe una combinación conocida de alarmas y la causa que significa. Ejemplos que cualquier operador de fibra tiene escritos:

- Los dos extremos de un mismo enlace avisan que perdieron señal en menos de diez segundos: **el enlace está cortado**, no los equipos.
- Todas las ONT de un mismo puerto PON avisan pérdida de señal en el mismo minuto: **el corte está en la troncal de ese puerto** o en el propio puerto.
- Muchas ONT de puertos distintos mandan su último aviso en el mismo minuto: **se cortó la luz en la zona**.
- Dos enlaces que, según el inventario, van por **el mismo cable** caen juntos: **se cortó el cable**.

Esa última regla es la que resuelve el miércoles. `CORE-1` y `CORE-2` son dos equipos distintos, y sus enlaces hacia el `AGR-SUR-1` parecen redundantes. Pero el inventario físico dice que los dos van por el mismo cable de la misma avenida. A ese grupo de recursos que pueden fallar juntos por una sola causa se le llama **grupo de riesgo compartido** (*shared risk link group*, SRLG). Cuando el NMS ve caer los dos enlaces a la vez y consulta el inventario, la conclusión ya no es «se cayeron dos enlaces» sino «se cortó la troncal de la avenida».

*Diagrama: **De la tormenta a la causa, paso a paso.** Una cadena de cajas de izquierda a derecha, con el número de elementos que sale de cada una. ① Entran 3.214 eventos. ② Las reglas de evento a alarma, con deduplicación, dejan 302 alarmas. ③ La correlación por topología cuelga los equipos inalcanzables y sus puertos de su padre, y junta las alarmas de cada puerto del core: quedan 17 grupos. ④ La correlación por tiempo y por patrón junta los dos enlaces del mismo cable, las pruebas de servicio y los avisos del RADIUS cuyo camino pasa por la central Sur: queda 1 causa raíz que agrupa 300 alarmas. ⑤ Dos alarmas que no tienen relación (una fuente del `BNG-NORTE-2` y una temperatura alta en la `OLT-ESTE-4`) salen aparte, sin agrupar. ⑥ El inventario agrega a la causa los clientes y servicios afectados. ⑦ Sale un solo aviso hacia el NOC y el sistema de tickets. Debajo de cada paso, qué información usa.* ([ver el diagrama](https://aaramirez.github.io/nms/07-correlacion.html#07-diagrama-3))

Ponlo en práctica con la tormenta del miércoles. Fíjate sobre todo en lo que pasa con las dos alarmas que no tienen nada que ver.

> **Laboratorio interactivo: Tormenta**
>
> Son las 00:16 del miércoles y la lista tiene 302 alarmas. Activa, una por una, las reglas de correlación: por topología, por tiempo y por patrón (enlaces del mismo cable). Mira cuántas alarmas quedan, cómo se colorea el mapa y cuál queda como causa. Prueba también a usar solo la ventana de tiempo y fíjate qué pasa con las dos alarmas que no tienen relación con el corte.
>
> Lo que ve Daniela, arriba de la lista (por hora de inicio):
>
> Se usa en la página: https://aaramirez.github.io/nms/07-correlacion.html#07-lab-1

Hay plataformas que hacen parte de este trabajo con reglas generales en lugar de un mapa completo. En Alertmanager, el componente de Prometheus que recibe las alertas, se agrupan las alertas que comparten ciertas etiquetas y se espera un tiempo antes de avisar, para juntar las que llegan casi a la vez.

### Práctica (en el navegador): Mira cómo agrupa alertas un sistema real

El proyecto Prometheus mantiene una demostración pública de Alertmanager. Vas a leer cómo agrupa, sin cuenta y sin cambiar nada.

1. Abre [la demostración de Alertmanager](https://alertmanager.demo.prometheus.io/) y mira la lista de alertas: cada bloque es un grupo.
2. Abre la pestaña *Status* y busca, en la configuración, la parte `route`. Anota los valores de `group_by`, `group_wait` y `group_interval`.
3. Vuelve a la lista y comprueba qué etiquetas tienen en común las alertas de un mismo grupo.

**Qué observar:** `group_by` dice qué etiquetas tienen que coincidir para que dos alertas vayan al mismo grupo: es una correlación por patrón muy simple. `group_wait` es una ventana de tiempo: Alertmanager espera esos segundos antes de mandar el primer aviso de un grupo nuevo, para juntar las alertas que llegan casi a la vez. Lo que no tiene, si no se le escribe, es el mapa: no sabe que una OLT cuelga de un router. Para eso ofrece las **reglas de inhibición** (*inhibit rules*), que callan una alerta cuando otra, más importante, está activa; en esta demostración no hay ninguna configurada. La configuración y las alertas de la demostración pueden cambiar.

## Último aliento frente a pérdida de señal: ¿luz o fibra?

El viernes a las 19:30 hay otra tormenta, más chica y de otra naturaleza. En el NMS aparecen, en el mismo minuto, 340 ONT de un barrio de la central Lago que dejaron de responder a su OLT, la `OLT-LAGO-2`. La pregunta que decide todo lo que viene después es: **¿es la luz o es la fibra?** Si es un corte de fibra, hay que mandar una cuadrilla con un equipo de medición. Si es un corte de electricidad en el barrio, no hay nada que reparar en la red: hay que avisar a los clientes y esperar a la empresa eléctrica.

La respuesta la da el tipo de aviso que mandó cada ONT, que el capítulo 45 de [Cómo funciona un telco](https://aaramirez.github.io/telco/45-cuando-se-corta-la-fibra.html) presentó y el curso [ONT](https://aaramirez.github.io/ont/10-diagnostico-optico.html) explica a fondo:

- **Último aviso** (*dying gasp*, literalmente «último aliento»): la ONT detectó que se quedaba sin energía y, con lo que le quedaba en un condensador, alcanzó a mandar un mensaje a la OLT antes de apagarse. La fibra está bien.
- **Pérdida de señal** (*LOS*, *loss of signal*): la OLT dejó de recibir la luz de la ONT sin ningún aviso previo. La ONT puede seguir encendida, pero no hay camino de vidrio. Es la firma de un corte de fibra.

La correlación suma a eso **dónde** están las ONT afectadas. Una red **GPON** (*Gigabit-capable Passive Optical Network*, red óptica pasiva con capacidad de gigabits) es un árbol: un puerto de la OLT, una troncal hasta un primer **splitter** (divisor óptico), ramales hasta las cajas de cada manzana y una acometida hasta cada casa (el curso [GPON](https://aaramirez.github.io/gpon/temario.html) lo dibuja completo). El tramo más bajo que todas las ONT caídas tienen en común es el sospechoso.

*Diagrama: **Cuatro patrones, cuatro causas.** Cuatro paneles, cada uno con el árbol de dos puertos PON y sus cajas, y las ONT dibujadas como puntos. Arriba a la izquierda, un apagón de barrio: puntos con un rayo (último aviso) repartidos entre cajas de varios puertos, todos en el mismo minuto, y algunos puntos verdes en las mismas cajas (casas en otro circuito o con batería). Arriba a la derecha, un corte de troncal: todos los puntos de un puerto con una cruz (pérdida de señal) y ninguno del otro. Abajo a la izquierda, un corte de ramal: todos los puntos de una sola caja con pérdida de señal. Abajo a la derecha, una sola casa con último aviso, como la casa 1203 del martes. Debajo de cada panel, la conclusión y la acción.* ([ver el diagrama](https://aaramirez.github.io/nms/07-correlacion.html#07-diagrama-4))

El viernes, el patrón no deja dudas: los 340 avisos son de último aviso, llegan entre las 19:30:02 y las 19:30:09, y están repartidos en doce puertos y decenas de cajas, con algunas casas que siguen en línea en medio de las caídas. Es la forma de un corte de electricidad, no de un cable. El NMS abre una sola alarma, «corte de energía en la zona», y ninguna cuadrilla sale a buscar un corte que no existe. Cuando vuelve la luz, a las 04:10 del sábado (se había quemado un transformador), las ONT se encienden solas y la alarma se despeja.

> **Laboratorio interactivo: ¿Luz o fibra?**
>
> Mira el mapa de una OLT de la central Lago: sus puertos, sus cajas y las ONT que acaban de dejar de responder, cada una con su tipo de aviso y su hora. Decide qué pasó: un corte de energía en la zona, un corte de la troncal de un puerto, un corte del ramal de una caja o un problema de una sola casa. Después de cada respuesta verás por qué, y podrás pasar al siguiente caso.
>

>
> Se usa en la página: https://aaramirez.github.io/nms/07-correlacion.html#07-lab-2

## Causa raíz y síntomas

Después de correlacionar, cada grupo tiene una alarma que lo encabeza: la **causa raíz** (*root cause*). Las demás quedan colgadas de ella como **síntomas** (*symptoms*), también llamadas alarmas **hijas** o **suprimidas**. Esto cambia la forma de trabajar del NOC de tres maneras.

**Se atiende la causa, no los síntomas.** Daniela no abre la alarma de la `OLT-SUR-3`, ni la de sus puertos, ni la de la prueba de servicio. Abre una: «corte de la troncal Sur–centro de datos». Las trescientas restantes siguen ahí, visibles si alguien quiere mirarlas, pero no reclaman atención.

**Los síntomas se cierran con la causa.** Cuando la cuadrilla empalme la fibra y los enlaces vuelvan, los equipos de la central Sur volverán a contestar y las alarmas hijas se despejarán solas. Si alguna **no** se despeja (por ejemplo, una OLT que sigue sin responder), eso es una novedad: había un segundo problema escondido bajo el primero, y ahora aparece como alarma propia.

**La causa raíz del NMS no es la causa final.** El NMS dice «se cortó la troncal de la avenida». Por qué se cortó (una retroexcavadora que no consultó los planos de ductos) es la pregunta del análisis posterior, que el capítulo 12 trata sin buscar culpables. Por eso muchos operadores hablan de **causa probable** (*probable cause*) en el momento del incidente y de **causa raíz** recién al cerrarlo.

> **Un caso real.** Un operador FTTH de la región tenía dos enlaces de su core hacia una central, en equipos distintos, y los consideraba redundantes. En el inventario lógico lo eran. Una madrugada, una obra cortó ambos a la vez: iban por el mismo ducto en un tramo de doscientos metros que nadie había mirado. El NMS del operador no tenía esa información, así que mostró dos alarmas «independientes» de enlace caído y trescientas de equipos inalcanzables, y el equipo de guardia tardó cuarenta minutos en descartar que fuera una falla de los routers. Después del incidente, el operador cargó en el inventario los tramos físicos compartidos de sus enlaces principales, escribió la regla de patrón «enlaces del mismo grupo de riesgo caen juntos = corte de cable» y, en dos centrales, contrató una segunda ruta por otra calle. El siguiente corte, meses después, se diagnosticó en un minuto.

## Enriquecer con el inventario: clientes y servicios afectados

Saber la causa no alcanza: el NOC necesita saber **a quién le duele**, porque de eso dependen la prioridad, a quién se llama y qué se comunica. «Se cortó la troncal Sur» es una frase técnica. «Unos 12.000 clientes de la central Sur sin servicio, entre ellos 38 empresas con acuerdo de nivel de servicio» es una frase que decide cosas.

A agregar esa información a la alarma se le llama **enriquecer** (*enrichment*). El NMS toma la causa raíz y le pregunta al inventario qué cuelga de ella: qué equipos, qué puertos, qué servicios y de qué clientes. Ese inventario de servicios, con el modelo que dice qué servicio depende de qué recurso, es del OSS, y el curso [OSS](https://aaramirez.github.io/oss/10-gestion-de-servicio.html) lo explica en su capítulo 10 como análisis de impacto. Aquí basta con ver qué recibe el NOC de vuelta.

*Diagrama: **La causa, enriquecida.** A la izquierda, la alarma raíz tal como la deja la correlación: «corte de la troncal Sur–centro de datos», con su hora y los dos enlaces caídos. En el medio, la consulta al inventario del OSS, que recorre el árbol hacia abajo: un router de agregación, dos BNG, seis OLT y sus puertos PON, y las ONT. A la derecha, la ficha que recibe el NOC: unos 12.000 clientes residenciales, 38 empresas con acuerdo de nivel de servicio, servicios de Internet y voz, el barrio Los Pinos entre los afectados y la cuadrilla de guardia más cercana. Abajo, una franja con lo que hace el NOC con esa ficha: prioridad crítica, un solo ticket masivo y un aviso para atención al cliente.* ([ver el diagrama](https://aaramirez.github.io/nms/07-correlacion.html#07-diagrama-5))

Con la ficha enriquecida, la alarma del miércoles sale del NMS con todo lo que el NOC necesita para empezar: la causa probable, la ubicación aproximada (el cable de la avenida, entre la central Sur y el centro de datos), los clientes y servicios afectados y la prioridad. Desde ahí arranca el manejo del incidente, el ticket masivo al que se suman las llamadas (capítulo 11) y la coordinación con la cuadrilla y con atención (capítulo 12).

El enriquecimiento depende tanto del inventario como la correlación depende del mapa. Si el inventario dice que la casa de un cliente cuelga de un puerto equivocado, ese cliente no aparece entre los afectados, y cuando llame, atención no sabrá que está dentro del corte.

## Correlación con aprendizaje automático

Las reglas de topología y de patrón funcionan muy bien para lo que alguien ya conoce. El problema son las combinaciones nuevas: una falla de software que se manifiesta como alarmas raras en equipos que no tienen relación en el mapa, o un patrón que nadie escribió todavía. Para eso, muchas plataformas ofrecen correlación con **aprendizaje automático** (*machine learning*), los métodos que encuentran patrones en los datos sin que alguien los programe uno por uno. En el mercado se le suele llamar **AIOps** (*Artificial Intelligence for IT Operations*, inteligencia artificial para las operaciones de tecnología).

Lo que hacen, en general, es aprender del historial. Agrupan alarmas que **suelen** aparecer juntas aunque nadie haya escrito la regla, detectan que una combinación de alarmas de hoy se parece a la de un incidente pasado y sugieren su causa, o aprenden la dependencia entre dos equipos que el mapa no tenía. Ayudan, y tienen límites que el NOC debe conocer:

- **Aprenden lo que ya pasó.** Si un tipo de corte nunca ocurrió, el modelo no lo reconoce.
- **Sugieren, no explican.** Un agrupamiento que dice «estas 40 alarmas suelen ir juntas» no dice por qué; la regla de topología sí.
- **Necesitan buenos datos.** Con un mapa y un inventario desactualizados, el modelo aprende los mismos errores.

Por eso lo habitual es combinarlos: reglas de topología y de patrón para lo conocido, y aprendizaje automático como segunda opinión que propone grupos nuevos para que un ingeniero los revise y, si tienen sentido, los convierta en reglas. Cómo se entrenan y se evalúan esos modelos es tema del curso [Aprendizaje automático](https://aaramirez.github.io/aprendizaje-estadistico/temario.html).

> **En la práctica.** Si trabajas en el NOC, cuando la lista se llena, no empieces por la alarma de arriba: busca la más temprana y la más cercana al centro de la red, y pregunta qué tienen en común las demás. Si trabajas en ingeniería o en planta, cada vez que un incidente se diagnostica a mano, escribe la regla que lo habría resuelto solo, y carga en el inventario los tramos físicos que comparten tus enlaces. Si trabajas en atención, cuando muchas llamadas de un barrio llegan juntas, pregunta si las ONT mandaron último aviso: «es la luz» y «es la fibra» son conversaciones muy distintas con el cliente.

Lo que te llevas de este capítulo es un hábito: **correlacionar es preguntar qué tienen en común las alarmas antes de atender cada una.** La topología dice quién depende de quién, el tiempo y los patrones dicen qué suele ir junto, el tipo de aviso separa la luz de la fibra, y el inventario convierte la causa en clientes afectados.

### Pruébate

- **¿Por qué, en el corte del miércoles, casi ninguno de los equipos de la central Sur avisa nada?**
  Respuesta: Porque siguen encendidos pero aislados: la red de gestión viaja por la misma troncal que se cortó, así que sus traps y mensajes no llegan al NMS. El NMS se entera por los vecinos vivos (los routers del core) y por el silencio de los aislados.
- **¿Qué diferencia hay entre un equipo «caído» y uno «inalcanzable»?**
  Respuesta: Caído es que el equipo falló. Inalcanzable es que el NMS no puede llegar a él porque falló algo en el camino (su padre); el equipo puede estar funcionando.
- **¿Por qué es peligroso correlacionar solo por tiempo?**
  Respuesta: Porque mete en el mismo grupo alarmas que coinciden en el tiempo pero no tienen relación, como la fuente del `BNG-NORTE-2`, que quedaría escondida dentro del corte.
- **¿Qué es un grupo de riesgo compartido y cómo ayudó a diagnosticar el miércoles?**
  Respuesta: Es un conjunto de recursos que pueden fallar juntos por una sola causa, como dos enlaces que van por el mismo cable. Al saber que los dos enlaces hacia el `AGR-SUR-1` comparten cable, la caída simultánea se interpreta como un corte de cable y no como dos fallas de equipos.
- **Llegan 340 avisos de último aviso en el mismo minuto, repartidos en doce puertos, con casas que siguen en línea entre ellas. ¿Qué pasó y qué se hace?**
  Respuesta: Un corte de electricidad en la zona: se avisa a los clientes y se espera a la empresa eléctrica; no se manda una cuadrilla a buscar un corte de fibra.
- **¿Qué agrega el inventario a una causa raíz?**
  Respuesta: Los clientes, servicios y compromisos afectados: cuántos clientes, cuáles son empresas con acuerdo de nivel de servicio, qué servicios dependen del recurso. Con eso se decide la prioridad y la comunicación.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo hace un protocolo de rutas como OSPF o IS-IS para darse cuenta de que perdió a un vecino, y cuánto tarda?
   Pista: busca «OSPF hello dead interval» y «BFD [RFC 5880](https://www.rfc-editor.org/rfc/rfc5880)».
2. ¿Qué es un OTDR y cómo calcula a qué distancia está un corte de fibra?
   Pista: busca «reflectómetro óptico en el dominio del tiempo».
3. ¿Qué técnicas de agrupamiento (*clustering*) se usan para juntar eventos parecidos sin reglas escritas?
   Pista: busca «event clustering AIOps similarity».
4. ¿Qué es un sistema de información geográfica (GIS) y cómo se usa para saber qué cables pasan por la misma calle?
   Pista: busca «GIS planta externa fibra ductos».
5. ¿Cómo se diseña una red de gestión fuera de banda y qué cuesta mantenerla?
   Pista: busca «out-of-band management network design».

### Para saber más

- [Cuando se corta la fibra, capítulo 45 de Cómo funciona un telco](https://aaramirez.github.io/telco/45-cuando-se-corta-la-fibra.html) · lectura
- [Equipos inalcanzables y dependencias en Nagios (inglés)](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/networkreachability.html) · referencia
- [Alertmanager: agrupar, inhibir y silenciar (inglés)](https://prometheus.io/docs/alerting/latest/alertmanager/) · referencia
- [Gestión de servicio, capítulo 10 del curso OSS](https://aaramirez.github.io/oss/10-gestion-de-servicio.html) · lectura
- [El diagnóstico óptico de la ONT, capítulo 10 del curso ONT](https://aaramirez.github.io/ont/10-diagnostico-optico.html) · lectura
