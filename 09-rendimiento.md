---
titulo: "Rendimiento: indicadores, tendencias y línea base"
curso: "NMS: la gestión de red"
posicion: "Capítulo 09 de 13"
url: https://aaramirez.github.io/nms/09-rendimiento.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Rendimiento: indicadores, tendencias y línea base

*Una red puede estar «arriba» y andar mal. Este capítulo mide lo que las alarmas de caída no ven: cuánto se llena cada enlace, cuántos errores y cuánta demora hay, y cómo baja de a poco la luz que recibe una ONT antes de que el cliente se quede sin servicio.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/nms/09-rendimiento.html.

El lunes a las 21:40, el enlace de subida de la `OLT-NORTE-3` hacia la `AGR-NORTE-1`, el router de agregación de la central Norte, llegó al 96 % de su capacidad. Es un enlace de 10 Gbps: por él sale y entra todo el tráfico de los unos 2.000 clientes que cuelgan de esa OLT. Ningún equipo se cayó, ningún puerto cambió de estado, ninguna alarma de falla sonó. Y sin embargo, durante una hora, los videos de esos clientes tardaron en arrancar y las videollamadas se cortaron.

Al día siguiente, el reporte semanal de ingeniería dijo que ese enlace había tenido «una utilización promedio del 49 %». Con ese número, nadie habría pedido una ampliación. Los dos datos son verdaderos. Uno cuenta lo que vivieron los clientes a las 21:40; el otro lo esconde detrás de las madrugadas vacías.

La parte 3 del curso trató las **fallas**: algo se rompe, suena una alarma. Esta parte trata el **rendimiento** (*performance*), la otra mitad del trabajo del NMS según FCAPS (capítulo 1): medir qué tan bien funciona la red cuando no está rota. Este capítulo dice qué se mide, cómo se resume sin engañarse, qué es «normal» para cada equipo y cómo se ve venir una falla antes de que ocurra. El capítulo 10 usa esas medidas para decidir cuándo ampliar.

> **Imagínalo así.** Piensa en el chequeo médico anual. Nadie va al médico solo cuando está desmayado: se mide la presión, el peso y el azúcar cuando uno se siente bien, y se compara con lo normal para su edad y con el año anterior. Una presión que sube un poco cada año no duele, pero avisa. Y el médico no se queda con un promedio: si la presión es normal casi todo el día pero se dispara cada tarde, eso es lo que importa. El NMS hace ese chequeo con cada equipo, cada cinco minutos.

## Los indicadores de red: utilización, errores, pérdida, latencia y potencia óptica

Un **indicador** (*metric* o *KPI*, de *Key Performance Indicator*, indicador clave de desempeño) es un número que se mide siempre igual, con su unidad y su frecuencia, para poder compararlo en el tiempo y entre equipos. En una red de fibra, cinco familias de indicadores cuentan casi toda la historia.

**Utilización** (*utilization*). Qué parte de la capacidad de un enlace se está usando. Sale de los contadores de bytes de cada interfaz, que el NMS lee por SNMP o recibe por telemetría (capítulos 3 y 5): la diferencia entre dos lecturas, por 8, dividida por los segundos entre ellas y por la velocidad del enlace. Si en cinco minutos pasaron 330 GB por un enlace de 10 Gbps, son 8,8 Gbps de promedio, el 88 %. Se mide por separado en cada sentido: de bajada y de subida.

**Errores y descartes** (*errors* y *discards*). La misma interfaz cuenta los paquetes que llegaron dañados (un error de verificación, típico de un cable o un módulo óptico en mal estado) y los que el equipo tuvo que tirar porque su cola estaba llena (descartes, típicos de la congestión). En la **IF-MIB**, la MIB estándar de interfaces del capítulo 3, son `ifInErrors`, `ifOutErrors`, `ifInDiscards` y `ifOutDiscards`. Un enlace sano tiene casi cero errores; si aparecen, hay un problema físico aunque el puerto esté «arriba».

**Pérdida** (*packet loss*). Qué porcentaje de paquetes no llega a destino. Los descartes la causan dentro de un equipo; la **pérdida de extremo a extremo** se mide mandando paquetes de prueba entre dos puntos y contando cuántos vuelven.

**Latencia y variación** (*latency* y *jitter*). Cuánto tarda un paquete en ir y volver, y cuánto cambia ese tiempo de un paquete a otro. Se mide con sondas activas: el NMS, o un equipo pequeño dedicado, manda pruebas cada pocos segundos entre puntos fijos de la red, por ejemplo de cada central al centro de datos. Las normas públicas del **IETF** (*Internet Engineering Task Force*, el grupo que escribe las normas de Internet) definen cómo medirlas bien, y protocolos como **TWAMP** (*Two-Way Active Measurement Protocol*, protocolo de medición activa de ida y vuelta) las estandarizan entre equipos de distintas marcas.

**Potencia óptica** (*optical power*). Cuánta luz recibe cada extremo de una fibra, en **dBm** (decibeles referidos a un milivatio). En una red GPON se mira en dos lados: la que recibe la ONT de la casa, que la OLT conoce porque la ONT se la informa, y la que recibe la OLT de cada ONT. La ONT clase B+ funciona entre −8 y −27 dBm (UIT-T G.984.2); en Las Acacias, las casas reciben entre −21,2 y −21,6 dBm, con unos pocos decibeles de margen. Cómo se calcula ese presupuesto es tema del curso [GPON](https://aaramirez.github.io/gpon/temario.html); aquí interesa vigilarlo.

| Indicador | Dónde se mide | De dónde sale | Qué delata |
|---|---|---|---|
| Utilización | Cada interfaz, en cada sentido | Contadores de bytes (SNMP o telemetría) | Congestión, necesidad de ampliar |
| Errores | Cada interfaz | Contadores de errores | Fibra sucia, módulo óptico gastado, cable dañado |
| Descartes y pérdida | Cada interfaz; entre dos puntos | Contadores; sondas activas | Colas llenas, congestión |
| Latencia y jitter | Entre puntos fijos de la red | Sondas activas | Rutas largas, congestión, equipos sobrecargados |
| Potencia óptica | Cada puerto PON y cada ONT | La OLT, por SNMP o por su gestor | Conectores sucios, curvas, empalmes que se degradan |

*Diagrama: **Dónde se mide cada indicador.** De izquierda a derecha, el camino del tráfico de un cliente de la central Norte: la ONT de la casa, la fibra y el splitter, la `OLT-NORTE-3`, el enlace de subida de 10 Gbps hacia la `AGR-NORTE-1` y el core en el centro de datos. Sobre cada tramo, una etiqueta de color con lo que se mide ahí: potencia óptica en la fibra, utilización y errores en cada interfaz, y latencia y pérdida con sondas entre la central y el centro de datos. Abajo, el colector del NMS en la red de gestión `10.10.0.0/16`, con las flechas punteadas de lo que lee de cada equipo.* ([ver el diagrama](https://aaramirez.github.io/nms/09-rendimiento.html#09-diagrama-1))

## Promedio frente a percentil 95: el número que engaña

Volvamos al lunes. El NMS guardó la utilización del enlace cada cinco minutos: 288 valores en el día. Hay que resumirlos en un número para el reporte, y la forma más obvia, el **promedio** (*average*), da 49 %. Ese número suma las 21:40, cuando el enlace iba al 96 %, con las 04:00, cuando iba al 11 %, y los divide. El resultado describe un enlace que no existe: nunca estuvo al 49 % de forma pareja.

El problema es que a los clientes no les importa el promedio del día. Les importa lo que pasa cuando ellos usan la red, y ellos la usan todos juntos, de noche. Por eso el resumen que se usa para la capacidad es el **percentil 95** (*95th percentile*, abreviado p95): se ordenan los 288 valores de menor a mayor y se toma el que deja por debajo al 95 % de ellos. Dicho de otra forma: el enlace estuvo por encima de ese número solo el 5 % del tiempo, unas 14 muestras, alrededor de una hora y diez minutos al día. El lunes, el p95 del enlace fue del 91 %.

Por qué 95 y no el **máximo**: porque el máximo es un solo valor, y un solo valor puede ser una casualidad (una descarga enorme durante cinco minutos). El p95 ignora los picos aislados y se queda con lo que se repite. Y por qué 95 y no 50 (la **mediana**, el valor del medio): porque la mediana cae de día, cuando hay poco tráfico, y vuelve a esconder la noche. El p95 es un acuerdo de la industria: también es la forma clásica en que los proveedores de tránsito cobran el ancho de banda.

Hay una segunda trampa, más escondida: **la resolución**. El NMS guarda promedios de cinco minutos porque lee cada cinco minutos (capítulo 3). Un pico de veinte segundos al 100 % que se diluye en un promedio de cinco minutos al 80 % no se ve. Y cuando la base de datos, para ahorrar espacio, junta esos valores en promedios de una hora, los picos se aplanan todavía más. Por eso el p95 se calcula siempre sobre los datos más finos que se tengan, y el capítulo 5 explicó cuándo vale la pena la telemetría de segundos.

*Diagrama: **Un día del enlace de la `OLT-NORTE-3`, resumido de tres formas.** La curva muestra la utilización cada cinco minutos, de las 00:00 a las 24:00: baja de madrugada, sube durante la tarde y llega al pico del 96 % a las 21:40. Tres líneas horizontales la cruzan: el promedio (49 %), que pasa por el medio de la curva; el percentil 95 (91 %), que toca la zona de la noche; y el umbral de planificación del 80 %, en naranja. La franja sombreada marca las horas en que el enlace estuvo sobre el 80 %: algo más de tres horas, todas de noche. Debajo, en gris, la misma curva con promedios de una hora: el pico baja a 92 %.* ([ver el diagrama](https://aaramirez.github.io/nms/09-rendimiento.html#09-diagrama-2))

Muévelo tú: cambia el percentil, la ventana y la resolución, y mira qué número cuenta la verdad.

> **Laboratorio interactivo: El promedio que engaña**
>
> Un día completo del enlace de subida de la `OLT-NORTE-3`, una muestra cada cinco minutos. Mueve el percentil y mira dónde cae la línea comparada con el promedio. Cambia la ventana a «solo la hora pico» y la resolución a «promedios de 1 hora». Al final, elige el día «con un pico corto» y mira qué resumen lo ve y cuál no.
>
> Se usa en la página: https://aaramirez.github.io/nms/09-rendimiento.html#09-lab-1

Los mismos números los puedes calcular con tu conexión: tu computadora mide la latencia hacia un servidor, y el promedio y el p95 cuentan historias distintas.

### Práctica (en la terminal): Promedio y percentil 95 de tu latencia

Vas a mandar 100 pings a un servidor público y calcular el promedio y el percentil 95 de los tiempos de respuesta. Solo mide: no cambia nada.

```
# Windows (PowerShell)
$v = ping -n 100 1.1.1.1 | Select-String -Pattern '(?:tiempo|time)[=<](\d+)' | ForEach-Object { [int]$_.Matches[0].Groups[1].Value }
($v | Measure-Object -Average -Maximum)
($v | Sort-Object)[[math]::Ceiling($v.Count * 0.95) - 1]

# macOS y Linux
ping -c 100 1.1.1.1 | grep -o 'time=[0-9.]*' | cut -d= -f2 | sort -n > tiempos.txt
awk '{s+=$1} END {print "promedio:", s/NR, "maximo:", $1}' tiempos.txt
awk '{v[NR]=$1} END {i=int(NR*0.95); if (i<NR*0.95) i++; print "p95:", v[i]}' tiempos.txt
```

1. Corre los comandos con tu conexión tranquila y anota el promedio, el p95 y el máximo.
2. Vuelve a correrlos mientras alguien de tu casa mira un video en alta definición o descarga algo grande. Anota otra vez.
3. Compara cuánto se movió cada número.

**Qué observar:** con la red tranquila, el promedio y el p95 se parecen. Con la red cargada, el p95 suele subir mucho más que el promedio: la mayoría de los pings sigue rápida, pero los que esperan en una cola llena tardan bastante más. Ese es el efecto que el promedio esconde y el p95 muestra. El máximo salta de una prueba a otra porque es un solo valor. Los números dependen de tu conexión y de tu país; lo que importa es la diferencia entre ellos.

## Línea base y anomalías: lo normal de cada equipo a cada hora

Un umbral fijo, como «alarmar si la utilización pasa del 85 %», sirve para la congestión, pero no ve otros problemas. Si un martes a las 15:00 el tráfico de la `OLT-NORTE-3` cae a la mitad, ningún umbral de «demasiado alto» suena, y sin embargo algo pasa: quizás un puerto PON entero perdió el servicio, o una ruta cambió y el tráfico se fue por otro lado.

Para ver eso hace falta saber qué es **normal**. La **línea base** (*baseline*) es el comportamiento habitual de un indicador, calculado con su propia historia: no «lo normal de un enlace», sino «lo normal de este enlace, un martes a las 15:00». Se arma con las últimas semanas: para cada hora de cada día de la semana, el valor típico (la mediana, por ejemplo) y un rango alrededor que cubre la variación habitual. La red tiene un ritmo muy marcado (baja de madrugada, sube de noche, cambia los fines de semana) y la línea base lo respeta.

Una **anomalía** (*anomaly*) es un valor que se sale de ese rango: más alto o más bajo de lo normal para esa hora. No es lo mismo que una alarma de umbral, y conviene tratarla distinto:

- La alarma de umbral dice «esto está mal», con una regla que alguien escribió.
- La anomalía dice «esto es raro», sin saber todavía si está mal. Un partido de fútbol en la tele un miércoles a la noche produce una anomalía de tráfico perfectamente sana.

Por eso las anomalías se suelen mostrar en el tablero de ingeniería o se usan como contexto de otras alarmas, y no despiertan a nadie (capítulo 8). Las plataformas de monitoreo calculan la línea base con métodos sencillos (la mediana de las últimas semanas a la misma hora, con su desviación) o con modelos estadísticos de **series de tiempo** (*time series*) que aprenden la estacionalidad. Los modelos más avanzados de aprendizaje automático son tema de los cursos de Datos e IA.

*Diagrama: **Línea base de una semana.** El eje horizontal va de lunes a domingo; el vertical, la utilización del enlace de subida de la `OLT-NORTE-3`. La banda sombreada es lo normal para cada hora, calculado con las cuatro semanas anteriores: estrecha de madrugada, ancha y alta de noche, un poco distinta el fin de semana. La línea de esta semana corre dentro de la banda, salvo en dos puntos marcados: el martes a las 15:00 cae muy por debajo (anomalía baja: un puerto PON sin servicio) y el miércoles a la noche sube sobre la banda durante dos horas (anomalía alta: un partido de fútbol). Las dos son raras; solo una es un problema.* ([ver el diagrama](https://aaramirez.github.io/nms/09-rendimiento.html#09-diagrama-3))

### Práctica (en el navegador): Promedio, percentil y línea base en un monitoreo real

El servidor de demostración público de **Prometheus**, el sistema de monitoreo de código abierto, guarda una semana de datos de una máquina de prueba. Vas a resumir el tráfico de su interfaz de red de tres formas y compararlo con la semana anterior. No hace falta cuenta y no cambias nada.

1. Abre [la consulta de Prometheus](https://prometheus.demo.prometheus.io/graph).
2. Pega cada expresión en el cuadro de consulta, aprieta *Execute* y mira el valor en la pestaña *Table*. Las tres primeras resumen el tráfico recibido (en bytes por segundo) de las últimas 24 horas:

```
avg_over_time(rate(node_network_receive_bytes_total{device="ens4"}[5m])[1d:5m])
quantile_over_time(0.95, rate(node_network_receive_bytes_total{device="ens4"}[5m])[1d:5m])
max_over_time(rate(node_network_receive_bytes_total{device="ens4"}[5m])[1d:5m])
```

3. Ahora pasa a la pestaña *Graph*, pega esta expresión y mira las dos curvas del último día: la de hoy y la de hace una semana a la misma hora.

```
rate(node_network_receive_bytes_total{device="ens4"}[5m]) or label_replace(rate(node_network_receive_bytes_total{device="ens4"}[5m] offset 1w), "semana", "anterior", "", "")
```

**Qué observar:** el promedio, el p95 y el máximo son tres números distintos del mismo día, y casi siempre quedan en ese orden, cada uno bastante más alto que el anterior. `[1d:5m]` le pide a Prometheus que tome muestras cada cinco minutos durante un día, la misma resolución que un NMS clásico. `offset 1w` es la forma más simple de línea base: lo que pasaba hace una semana a la misma hora (`label_replace` solo le pone a esa curva la etiqueta `semana="anterior"` para que se dibujen las dos). La máquina de demostración tiene poco tráfico y sus números son pequeños; lo que importa es cómo se comparan entre sí.

## La degradación antes de la caída: la potencia óptica que baja de a poco

Muchas fallas no llegan de golpe. Una fibra no se rompe sola: primero un conector se ensucia, un empalme toma humedad, una curva en una caja se aprieta un poco más con el frío. Cada uno de esos problemas resta décimas de decibel, semana tras semana, hasta que la luz que llega a la ONT cruza el límite y el servicio se corta, o empieza a ir y venir.

Eso le pasó a la ONT de la casa 87 de Las Acacias. Durante su primer año recibió unos −21,3 dBm, como sus vecinas. Después de una lluvia larga, empezó a perder en promedio 0,12 dB por semana: la tapa de la caja `NAP-ACA-06` de su manzana había quedado mal cerrada y la humedad atacaba el conector. Ninguna alarma de falla sonó, porque la ONT seguía funcionando perfectamente. La clienta no notó nada. Pero la curva del NMS bajaba como una escalera.

Para ver esa escalera hacen falta tres cosas:

1. **Guardar la potencia de cada ONT** todos los días, aunque esté bien. Son decenas de miles de valores por día en todo el operador, pero ocupan poco.
2. **Calcular la tendencia** (*trend*): la recta que mejor sigue los valores de las últimas semanas. Su pendiente dice cuántos decibeles pierde por semana; si es casi cero, la ONT está estable aunque los valores bailen un poco.
3. **Proyectar** esa recta hacia adelante y ver cuándo cruza dos umbrales: el de **advertencia**, por ejemplo −25 dBm, que deja margen para actuar, y el **crítico**, el límite de la clase B+, −27 dBm.

Con la tendencia de la casa 87, el NMS calculó que cruzaría −25 dBm en unas veinte semanas, y generó una tarea preventiva, no una alarma: un técnico limpió el conector y cerró bien la caja un martes cualquiera, a la hora que convino. La clienta nunca se enteró de que su servicio estuvo por cortarse.

Este patrón tiene un nombre: **mantenimiento predictivo** (*predictive maintenance*). Sirve también para otros indicadores que se degradan despacio: los errores de un módulo óptico que crecen, la temperatura de una tarjeta, el espacio en disco de un servidor. Y tiene un límite: la tendencia supone que el futuro se parece al pasado. Un golpe, una retroexcavadora o un corte de luz no avisan.

> **Laboratorio interactivo: Potencia que cae**
>
> Veinte semanas de lecturas diarias de la ONT de la casa 87. Mueve la velocidad con que se degrada la fibra, cuánto «bailan» las lecturas y cuántas semanas usa el NMS para calcular la tendencia. Mira la recta proyectada, la fecha estimada en que cruza la advertencia (−25 dBm) y el límite de la clase B+ (−27 dBm), y cuántos días de anticipación te da.
>
> La ONT recibió −21,3 dBm durante sus primeras ocho semanas; la degradación empieza en la semana 8. «Hoy» es la semana 20.
>
> Se usa en la página: https://aaramirez.github.io/nms/09-rendimiento.html#09-lab-2

*Diagrama: **El camino de una medida de rendimiento.** Cinco participantes: el equipo, el colector, la base de series de tiempo, el proceso de agregación y los reportes; el tiempo corre hacia abajo. En la recolección (① y ②), el colector lee los contadores cada cinco minutos y guarda la utilización calculada. En la consolidación (③ y ④), cada hora el proceso de agregación junta doce valores de cinco minutos en uno de una hora con su promedio, su máximo y su p95, y cada día junta las horas en un valor diario; los datos finos se borran después de unas semanas. En el uso (⑤ y ⑥), los reportes piden el p95 del mes y reciben los valores ya resumidos. A la derecha, cuánto tiempo se guarda cada resolución: lo fino dura poco y lo resumido, años.* ([ver el diagrama](https://aaramirez.github.io/nms/09-rendimiento.html#09-diagrama-4))

El flujo de la figura explica por qué el p95 del año pasado a veces no se puede recalcular: si la base solo guardó promedios de una hora, los picos de cinco minutos ya no existen. Por eso conviene guardar, en cada consolidación, el promedio, el máximo y el p95 juntos, y no solo el promedio.

## Indicadores de experiencia del cliente

Todo lo anterior mide la red. Pero el cliente no mira la utilización de un enlace: mira si el video arranca, si la llamada se entiende y si la página abre rápido. Esa diferencia, que «Cómo funciona un telco» presenta en su capítulo 26, [Calidad de servicio](https://aaramirez.github.io/telco/26-calidad-de-servicio.html), como calidad medida frente a **calidad de la experiencia** (*QoE*, *Quality of Experience*), obliga a medir también desde el lado del cliente.

Los indicadores de experiencia más comunes en un operador de fibra son:

- **Pruebas de velocidad** desde la ONT o desde servidores del operador, comparadas con el plan contratado: un cliente de «Hogar 500» que de noche mide 180 Mbps tiene un problema aunque ningún enlace esté al 100 %.
- **Latencia hacia los servicios más usados**: los servidores de video y de redes sociales, que suelen estar en **CDN** (*Content Delivery Network*, red de distribución de contenidos) cerca del operador.
- **Calidad de la voz**, resumida en la nota **MOS** (*Mean Opinion Score*, puntuación media de opinión), de 1 a 5, que se estima a partir de la latencia, el jitter y la pérdida.
- **Estabilidad de la conexión**: cuántas veces se reconectó la sesión del cliente en el BNG o se reinició su ONT en el día.
- **Reclamos y llamadas por zona**: un indicador indirecto, pero muy honesto, que viene del sistema de tickets y del call center.

Varios de esos datos no los recoge el NMS: los del equipo de la casa llegan por el ACS, en el curso [Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html), y los de la sesión, por el BNG. El NMS los cruza con los suyos. Cuando la experiencia de los clientes de una OLT empeora todas las noches a la misma hora y el enlace de esa OLT supera el 90 % a esa misma hora, los dos datos juntos son la prueba que pide una ampliación.

## Reportes periódicos y quién los lee

El rendimiento se mira en dos ritmos. En el NOC, en tiempo real, con umbrales y anomalías que se ven en pantalla. Y en **reportes periódicos** (*periodic reports*): resúmenes diarios, semanales y mensuales que se leen con calma para decidir. Cada uno tiene su lector y su pregunta:

| Reporte | Quién lo lee | Pregunta que responde | Qué muestra |
|---|---|---|---|
| Diario | NOC y jefatura de turno | ¿Qué pasó ayer y qué quedó pendiente? | Alarmas, incidentes, enlaces que pasaron el 80 %, anomalías |
| Semanal | Ingeniería de red | ¿Qué se está degradando? | Los 20 enlaces con mayor p95, ONT con potencia que cae, errores que crecen |
| Mensual | Ingeniería de capacidad y gerencia | ¿Dónde hay que invertir? | Tendencias de utilización, proyecciones, disponibilidad medida |
| Trimestral | Gerencia y finanzas | ¿La red acompaña al negocio? | Crecimiento del tráfico frente al de clientes, costo por megabit, inversiones |

Un buen reporte no es una pila de gráficos: dice qué cambió, qué preocupa y qué se propone hacer. El que le llegó a ingeniería el martes decía «utilización promedio del 49 %» y no proponía nada. El que debió llegar decía: «el enlace de subida de la `OLT-NORTE-3` superó el 80 % todas las noches de las últimas tres semanas, con un p95 del 91 % y un pico del 96 %; crece unos tres puntos por mes; hay que ampliarlo». Cómo se proyecta ese crecimiento y cómo se arma un tablero que lo muestre es el tema del capítulo 10.

> **Un caso real.** Un operador FTTH de la región recibía, cada lunes, un reporte con la utilización promedio de sus enlaces de agregación, y todos aparecían en verde, por debajo del 60 %. Mientras tanto, el centro de atención registraba cada vez más reclamos de «lentitud de noche» en dos zonas. Cuando ingeniería cambió el reporte para mostrar el percentil 95 de la hora pico, esos mismos enlaces aparecieron por encima del 90 %. La ampliación se aprobó en una semana; los reclamos bajaron el mes siguiente. La lección: un reporte que solo muestra promedios mide la red cuando nadie la usa.

> **En la práctica.** Si trabajas en atención, cuando varios clientes de una misma zona dicen que «de noche anda lento» y no hay ninguna falla abierta, pide a ingeniería el p95 nocturno del enlace de su OLT: es la pregunta que convierte una queja difusa en un dato. Si trabajas en finanzas o en gerencia y recibes reportes de red, desconfía de cualquier utilización «promedio» de un día o de un mes: pregunta por la hora pico. Y si trabajas en campo, una lista semanal de ONT con potencia que cae es trabajo preventivo que se agenda de día, en vez de un reclamo urgente que llega de noche.

La idea que deja este capítulo es la que conecta el rendimiento con las fallas: **el mejor incidente es el que se ve venir: la tendencia avisa antes que la alarma.**

### Pruébate

- **¿Por qué el promedio diario de un enlace engaña para decidir si está congestionado?**
  Respuesta: Porque mezcla las horas de madrugada, casi vacías, con la hora pico, cuando los clientes sufren. Un enlace con promedio del 49 % puede ir al 96 % por la noche.
- **¿Qué significa que el p95 de un enlace en un día sea del 91 %?**
  Respuesta: Que el enlace estuvo por encima del 91 % solo el 5 % del tiempo (unas 14 muestras de cinco minutos, alrededor de una hora y diez minutos) y por debajo el resto del día.
- **¿Por qué no se usa el máximo en lugar del p95?**
  Respuesta: Porque el máximo es un solo valor y puede ser una casualidad, como una descarga enorme durante cinco minutos. El p95 ignora los picos aislados y muestra lo que se repite.
- **¿Qué es la línea base y en qué se diferencia una anomalía de una alarma de umbral?**
  Respuesta: La línea base es lo normal de un indicador para cada hora y día de la semana, calculado con su historia. Una anomalía es un valor que se sale de ese rango: es «raro», no necesariamente «malo». La alarma de umbral aplica una regla fija que dice que algo está mal.
- **Una ONT pasó de −21,3 a −22,5 dBm en diez semanas. ¿A qué ritmo se degrada y cuándo cruzaría −25 dBm si sigue igual?**
  Respuesta: Pierde 0,12 dB por semana. Le faltan 2,5 dB para −25 dBm: unas 21 semanas más.
- **¿Por qué conviene guardar el máximo y el p95 en cada consolidación y no solo el promedio?**
  Respuesta: Porque al juntar valores de cinco minutos en uno de una hora o de un día, el promedio aplana los picos, y los datos finos se borran después de un tiempo. Sin el máximo y el p95 guardados, la congestión del pasado ya no se puede ver.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo cobran los proveedores de tránsito de Internet con el método del «percentil 95» y por qué se descarta justamente el 5 % más alto?
   Pista: busca «95th percentile billing».
2. ¿Qué es el decibel y por qué restar 3 dB equivale a quedarse con la mitad de la potencia?
   Pista: busca «decibel escala logarítmica potencia».
3. ¿Qué métodos estadísticos se usan para detectar anomalías en series con estacionalidad diaria y semanal?
   Pista: busca «Holt-Winters» y «STL decomposition».
4. ¿Cómo se estima la nota MOS de una llamada a partir de la latencia, el jitter y la pérdida?
   Pista: busca «modelo E de la UIT-T G.107».
5. ¿Qué es una regresión lineal por mínimos cuadrados y por qué es sensible a los valores extremos?
   Pista: busca «mínimos cuadrados valores atípicos».

### Para saber más

- [Calidad de servicio: latencia, jitter y pérdida, capítulo 26 de Cómo funciona un telco](https://aaramirez.github.io/telco/26-calidad-de-servicio.html) · lectura
- [Monitoring Distributed Systems, del libro Site Reliability Engineering de Google (inglés)](https://sre.google/sre-book/monitoring-distributed-systems/) · lectura
- [RFC 7679: retardo de un sentido en redes IP (IETF, inglés)](https://www.rfc-editor.org/rfc/rfc7679) · norma
- [UIT-T G.984.2: la capa física de GPON, con los rangos de potencia (inglés)](https://www.itu.int/rec/T-REC-G.984.2) · norma
- [Servidor de demostración de Prometheus](https://prometheus.demo.prometheus.io/graph) · herramienta
