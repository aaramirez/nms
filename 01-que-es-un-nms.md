---
titulo: "Ver una red que no se ve: qué es un NMS"
curso: "NMS: la gestión de red"
posicion: "Capítulo 01 de 13"
url: https://aaramirez.github.io/nms/01-que-es-un-nms.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Ver una red que no se ve: qué es un NMS

*Una red de operador tiene cientos de equipos repartidos por la ciudad y nadie puede ir a mirarlos. Este capítulo arma el mapa del sistema que los vigila: qué piezas tiene, qué parte del trabajo es suya, cuál es de otros sistemas y quién lo usa.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/nms/01-que-es-un-nms.html.

Es lunes, son las 21:40 y en el centro de operaciones de Fibra Ejemplo una de las pantallas grandes cambia de color. Un recuadro que estaba verde se pone naranja: el enlace de subida de la `OLT-NORTE-3`, el que la une con el router `AGR-NORTE-1` de la central Norte, está al 96 % de su capacidad. Nadie ha llamado todavía. Los clientes de esa OLT solo notan que los videos tardan un poco más en arrancar. Daniela, la operadora del turno de noche, abre el gráfico, ve que la curva sube desde las ocho y avisa a Rodrigo, el ingeniero de guardia.

Ahora imagina el mismo lunes en un operador sin esa pantalla. El enlace se llena igual, pero nadie lo sabe hasta que, a las diez y media, el centro de atención recibe cuarenta llamadas de gente que dice «el Internet anda lento». Atención no sabe si es un problema de cada casa o de todo el barrio. Pasa una hora antes de que alguien de la red mire el equipo correcto.

La diferencia entre las dos noches es un **NMS** (*Network Management System*, sistema de gestión de red): el sistema que escucha a todos los equipos de la red, guarda lo que dicen, se da cuenta cuando algo se sale de lo normal y se lo muestra a las personas correctas. Este curso explica cómo funciona por dentro. Este primer capítulo dibuja el mapa: sus piezas, su parte del trabajo, la de los sistemas vecinos y la de las personas que lo usan.

## La torre de control: radares, avisos y un registro de todo

> **Imagínalo así.** Piensa en la torre de control de un aeropuerto. Los controladores no vuelan ningún avión, pero ven a todos a la vez. Tienen un **radar** que barre el cielo cada pocos segundos y dibuja dónde está cada avión. Reciben **avisos** de los pilotos cuando pasa algo («tenemos una falla en un motor») sin esperar a que les pregunten. Guardan un **registro** de todo lo que pasó, para saber después en qué orden ocurrieron las cosas. Y tienen **reglas** que les dicen qué es normal y qué es una emergencia, a quién llamar y en cuánto tiempo.

Un NMS es esa torre para una red. El radar es el **sondeo** (*polling*): cada pocos minutos, el NMS le pregunta a cada equipo cómo está y cuánto tráfico pasó por cada puerto. Los avisos son los mensajes que el equipo manda por su cuenta cuando algo cambia, como una **trap** (aviso) de **SNMP** (*Simple Network Management Protocol*, protocolo simple de gestión de red), el protocolo más usado para vigilar equipos, o una línea de **syslog** (de *system log*, registro del sistema), el diario de eventos que cada equipo escribe. El registro es la base de datos histórica. Y las reglas son los **umbrales** (*thresholds*), los límites a partir de los cuales una medida se convierte en problema.

Y como la torre, el NMS **no maneja los aviones**: no configura equipos ni da de alta clientes. Su trabajo es que la red se vea. Quien la arregla es una persona, o un sistema distinto, que actúa con lo que el NMS le mostró.

El radar más simple de todos es una pregunta de una sola palabra: «¿estás ahí?». Antes de leer contadores o recibir avisos, todo NMS comprueba que cada equipo responde. Lo puedes hacer tú con tu propia conexión.

### Práctica (en la terminal): Sé el radar de un solo equipo

Vas a hacer lo que hace un NMS con cada equipo cada pocos segundos o minutos: preguntar si responde y cuánto tarda. Usarás **ping**, la prueba que manda un mensaje **ICMP** (*Internet Control Message Protocol*, protocolo de mensajes de control de Internet) de «eco» y espera la respuesta. Solo mide: no cambia nada.

```
# Windows
ipconfig
ping -n 30 1.1.1.1

# macOS y Linux
ping -c 30 1.1.1.1
```

1. Mira las treinta respuestas. Cada línea dice el tiempo de ida y vuelta en milisegundos (`tiempo=` o `time=`).
2. Al final, anota el resumen: cuántos paquetes se perdieron y el tiempo mínimo, promedio y máximo.
3. Repite el ping contra la **puerta de enlace** (*default gateway*) de tu casa, la dirección que muestra `ipconfig` en Windows, o `ip route` en Linux después de `default via` (suele ser `192.168.1.1` o `192.168.0.1`). Compara los tiempos.

**Qué observar:** un NMS guarda exactamente estos tres datos por cada equipo: si respondió, cuánto tardó y cuántas preguntas se perdieron. Si de treinta se pierden tres, el equipo está «vivo» pero algo anda mal en el camino. La puerta de enlace responde en uno o dos milisegundos porque está en tu casa; el servidor de Internet tarda más porque la pregunta cruza la red del operador. Algunos equipos no contestan el ping a propósito, por seguridad: para un NMS eso no significa que estén caídos, y por eso no se fía solo del ping.

## El mapa en una página

El curso general [Cómo funciona un telco](https://aaramirez.github.io/telco/) ya presentó a este sistema. Su capítulo 27, [Gestión de red](https://aaramirez.github.io/telco/27-gestion-de-red.html), explica que cada equipo de la red se deja vigilar a distancia, presenta SNMP, syslog y la telemetría, y ordena el trabajo en cinco áreas. El capítulo 29, [Las plataformas de gestión en la práctica](https://aaramirez.github.io/telco/29-las-plataformas-de-gestion-en-la-practica.html), muestra tres familias de herramientas: el gestor de las **OLT** (*Optical Line Terminal*, terminal de línea óptica), los equipos de la central que atienden a las casas de un barrio; el servidor que configura el equipo de la casa y el NMS de monitoreo. Y el capítulo 31, [El NOC](https://aaramirez.github.io/telco/31-el-noc.html), cuenta cómo un **NOC** (*Network Operations Center*, centro de operaciones de red) vigila la red las 24 horas y convierte una alarma en una solución. Si nunca los leíste, conviene hacerlo antes: aquí se dan por sabidos y se explican a fondo.

Este curso se queda con una pieza de ese mapa: el NMS de monitoreo, y todo lo que hace falta para que funcione. Cómo encuentra los equipos y arma el mapa de la red (capítulo 2). Cómo habla con ellos: SNMP, syslog, telemetría y flujos de tráfico (parte 2). Cómo convierte miles de eventos en pocas alarmas, y pocas alarmas en una causa (parte 3). Cómo mide el rendimiento y anticipa cuándo ampliar (parte 4). Y cómo trabaja el NOC con todo eso (parte 5).

*Diagrama: **Dónde estamos.** Tres franjas. Abajo, la red del operador: de la casa del cliente a la central y al centro de la red. Arriba a la izquierda, los sistemas que hacen cambios en la red (el OSS, el gestor de cada fabricante y el ACS que configura el equipo de la casa); arriba a la derecha, los sistemas del negocio (el BSS). En el medio, resaltado, el NMS: las flechas que suben desde los equipos son datos que el NMS recoge; las que salen del NMS hacia la derecha son alarmas y tickets que entrega a otros. El NMS no tiene flechas que bajen a configurar: ese es el trabajo de los sistemas de la izquierda. Este curso vive en la caja resaltada.* ([ver el diagrama](https://aaramirez.github.io/nms/01-que-es-un-nms.html#01-diagrama-1))

## FCAPS: qué parte de la gestión es del NMS

La industria ordenó hace décadas todo lo que hay que hacer para administrar una red en cinco áreas, en la recomendación M.3400 de la **UIT** (Unión Internacional de Telecomunicaciones, en inglés *International Telecommunication Union*, ITU). Las iniciales de esas áreas en inglés forman la palabra **FCAPS**:

- **Fallas** (*Fault*): darse cuenta de que algo se rompió, avisar y seguirlo hasta que se arregle.
- **Configuración** (*Configuration*): cambiar cómo está armado un equipo y llevar el registro de esos cambios.
- **Contabilidad** (*Accounting*): medir cuánto usó cada cliente, para cobrarle.
- **Rendimiento** (*Performance*): medir qué tan bien funciona la red con el tiempo.
- **Seguridad** (*Security*): controlar quién entra a cada equipo y qué hace.

En un operador mediano esas cinco áreas no viven en un solo sistema. Cada una tiene un dueño, y saber quién es evita buscar un dato en el lugar equivocado:

- **Fallas y rendimiento son del NMS.** Es el que recibe los avisos, mide los contadores, guarda los históricos y alarma. Es el tema de este curso.
- **La configuración y la activación son del OSS** (*Operations Support Systems*, sistemas de soporte a la operación), el conjunto de sistemas que lleva el inventario oficial, recibe las órdenes de servicio y le dice a cada equipo cómo configurarse. El curso [OSS: los sistemas que operan la red](https://aaramirez.github.io/oss/temario.html) lo explica a fondo.
- **La contabilidad es del BSS** (*Business Support Systems*, sistemas de soporte al negocio), los sistemas que venden, facturan y cobran. Está en el curso [BSS: los sistemas del negocio del operador](https://aaramirez.github.io/bss/temario.html).
- **La seguridad se reparte**: el control de acceso a los equipos lo lleva un servidor de autenticación, y la vigilancia de ataques, un centro de seguridad. El NMS le aporta sus registros.

*Diagrama: **FCAPS y sus dueños.** Cinco columnas, una por área de la gestión. Arriba, la pregunta que responde cada área; en el medio, un ejemplo de un operador de fibra; abajo, el sistema dueño. Las dos columnas resaltadas, fallas y rendimiento, son del NMS. Las flechas finas de abajo muestran lo que el NMS les presta a las otras: el inventario descubierto al OSS, los registros al área de seguridad y nada al BSS, que mide el consumo por su cuenta.* ([ver el diagrama](https://aaramirez.github.io/nms/01-que-es-un-nms.html#01-diagrama-2))

Los bordes se tocan. El NMS descubre equipos, y eso se parece al inventario; algunos NMS pueden reiniciar un puerto, y eso se parece a configurar. Pero hay una regla simple: **el NMS mira y avisa; los cambios los hace el OSS o una persona**. Cuando un NMS ejecuta una acción automática, como reiniciar un servicio que se colgó, lo hace dentro de reglas que alguien aprobó, y el capítulo 13 muestra hasta dónde conviene llegar.

## Las piezas: colectores, base de datos, motor de alarmas, tableros, notificaciones y tickets

Por dentro, cualquier NMS, sea de código abierto o comercial, tiene las mismas seis piezas. Cambian los nombres en cada producto, pero el trabajo es el mismo.

**Los colectores** (*collectors*, también llamados *pollers*). Son los programas que hablan con los equipos. Unos preguntan: cada cinco minutos leen por SNMP los contadores de cada puerto, la temperatura, la potencia óptica. Otros escuchan: reciben las traps y las líneas de syslog que los equipos mandan solos. En una red grande hay varios colectores, repartidos cerca de los equipos que vigilan.

**La base de datos.** Guarda tres tipos de cosas. Las **series de tiempo** (*time series*): cada medida con su hora, por ejemplo «enlace de subida de `OLT-NORTE-3`, 21:40, 9,6 Gbps». Los **eventos** (*events*): cada cosa que pasó, como «el puerto 5 se cayó a las 03:12». Y el **inventario descubierto**: qué equipos hay, qué puertos tienen y cómo se conectan.

**El motor de alarmas.** Compara cada medida con su umbral y cada evento con sus reglas, y decide qué merece una **alarma** (*alarm*), un aviso que pide que alguien actúe, con una **severidad** (*severity*) que dice qué tan grave es. También junta las alarmas que tienen una misma causa, la **correlación** (*correlation*) de la parte 3.

**Los tableros** (*dashboards*). Las pantallas donde las personas miran: mapas en verde, naranja y rojo, gráficos de tráfico, listas de alarmas abiertas.

**Las notificaciones.** Los mensajes que salen hacia las personas: correo, mensaje de texto, chat o una llamada al celular de la guardia de esa noche.

**Los tickets.** El **ticket** (caso o incidencia) es la ficha de un problema, que se sigue hasta cerrarlo. El NMS no suele ser el sistema de tickets, pero le abre uno por medio de una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones), la puerta por la que un programa le pide algo a otro.

*Diagrama: **Las seis piezas de un NMS.** Abajo, los equipos de la red. Encima, los colectores: uno pregunta por SNMP cada cinco minutos (flechas que bajan y vuelven) y otro escucha avisos y registros que los equipos mandan solos (flechas que solo suben). En el centro, la base de datos con sus tres cajones: series de tiempo, eventos e inventario. A la derecha, el motor de alarmas, que lee de la base y escribe alarmas. Arriba, las tres salidas hacia las personas: tableros, notificaciones y tickets. Todo lo de color va hacia arriba: la información sube de los equipos a las personas.* ([ver el diagrama](https://aaramirez.github.io/nms/01-que-es-un-nms.html#01-diagrama-3))

Ahora sigue un solo dato por toda esa cadena. Es el del lunes a la noche: el tráfico del enlace de subida de la `OLT-NORTE-3` hacia la `AGR-NORTE-1`, un enlace de 10 **Gbps** (*gigabits per second*, gigabits por segundo: miles de millones de bits por segundo).

*Diagrama: **El viaje de un dato, del puerto a la pantalla.** Seis participantes, de izquierda a derecha: la OLT, el colector, la base de datos, el motor de alarmas, la mensajería de la guardia y el sistema de tickets; el tiempo corre hacia abajo. En la medición (① a ④) el colector lee el contador del puerto dos veces, separadas cinco minutos, calcula 9,6 Gbps y lo guarda. En la decisión (⑤ y ⑥) el motor lee el valor, lo compara con el umbral del 85 % y abre una alarma mayor. En el aviso (⑦ y ⑧) sale un mensaje a la guardia y se abre un ticket. A la derecha, cuánto tarda cada fase: lo que más demora es esperar la segunda lectura.* ([ver el diagrama](https://aaramirez.github.io/nms/01-que-es-un-nms.html#01-diagrama-4))

Un detalle de ese flujo importa mucho y vuelve en todo el curso: el equipo **no sabe cuánto tráfico tiene «ahora»**. Solo cuenta los bytes que pasaron desde que se encendió, como el cuentakilómetros de un auto. El colector lee ese contador dos veces y hace la cuenta: la diferencia de bytes, por 8 para pasarla a bits, dividida por los segundos entre lecturas. Con lecturas cada cinco minutos, el NMS ve promedios de cinco minutos. El capítulo 3 abre ese cálculo por completo.

Pruébalo en el laboratorio: cambia lo que le pasa al puerto y mira qué hace cada pieza.

> **Laboratorio interactivo: El viaje de un dato**
>
> Elige qué le pasa al enlace de subida de la `OLT-NORTE-3` y avanza paso a paso por las seis piezas del NMS. En cada paso, mira qué dato tiene esa pieza y qué decide. Mueve el umbral de alarma y fíjate en qué paso cambia la historia. Prueba también «el puerto se cae» y «la OLT deja de responder»: el dato no siempre llega por el mismo camino.
>
> Se usa en la página: https://aaramirez.github.io/nms/01-que-es-un-nms.html#01-lab-1

Lo que el laboratorio muestra con un puerto inventado se puede ver en un sistema de monitoreo real que su proyecto publica para quien quiera mirarlo.

### Práctica (en el navegador): Las piezas de un sistema de monitoreo real

**Prometheus** es un sistema de monitoreo de código abierto muy usado para servidores y, cada vez más, para redes. Su proyecto mantiene un servidor de demostración público. Vas a mirar sus piezas sin cuenta y sin cambiar nada.

1. Abre [la lista de objetivos del colector](https://prometheus.demo.prometheus.io/targets). Cada fila es algo que Prometheus vigila: mira la columna de estado (`UP` o `DOWN`), cuándo fue la última lectura (*Last Scrape*) y cuánto tardó (*Scrape Duration*).
2. Abre [la lista de alertas](https://prometheus.demo.prometheus.io/alerts). Cada regla dice qué condición vigila; mira cuáles están inactivas (*inactive*), pendientes (*pending*) o disparadas (*firing*).
3. Vuelve a la primera página y cuenta cuántos objetivos hay y cada cuántos segundos se leen.

**Qué observar:** la página de objetivos es el colector: una lista de equipos a los que pregunta cada pocos segundos, con el resultado de la última pregunta. La de alertas es el motor de alarmas: reglas que comparan las medidas con un límite. Casi siempre hay una alerta llamada `Watchdog` disparada a propósito, para comprobar que la cadena de avisos funciona. Los tableros, las notificaciones y los tickets no están en esta pantalla: Prometheus los deja a otras herramientas, como Grafana para los tableros. La demostración vigila servidores y no una red de operador, pero las piezas son las mismas.

## El sistema del fabricante (EMS) frente al NMS multimarca

Cada fabricante de OLT, de routers o de equipos de transmisión vende su propio sistema de gestión, que en la industria se llama **EMS** (*Element Management System*, sistema de gestión de elementos). El «elemento» es cada equipo de la red. El EMS conoce a fondo los equipos de su marca: cada tarjeta, cada modelo, cada alarma con su nombre exacto, cada parámetro. Con él se configuran los equipos, se cargan versiones de software y se hacen los diagnósticos más profundos. Su límite es evidente: **solo ve su marca**.

El **NMS multimarca** (*multivendor*) mira la red de otra manera. Habla los protocolos estándar, como SNMP, syslog y las interfaces de programación publicadas, con equipos de cualquier fabricante, y los pone en una sola pantalla. Gana en visión de conjunto: ve que se cayó un router de una marca y que, por eso, diez OLT de otra marca dejaron de responder. Pierde en detalle: lo que el fabricante no publica de forma estándar, tiene que aprenderlo equipo por equipo.

|  | EMS (del fabricante) | NMS multimarca |
|---|---|---|
| Qué ve | Una marca, a fondo | Toda la red, en lo común |
| Qué hace mejor | Configurar, actualizar, diagnosticar en detalle | Vigilar, correlacionar entre marcas, medir tendencias |
| Cómo habla | Protocolos propios de la marca, más los estándar | Protocolos estándar y las interfaces publicadas |
| Quién lo usa más | Especialistas de cada tecnología | NOC, ingeniería, gerencia |
| Ejemplos del mercado | El sistema de gestión de cada fabricante de OLT o de routers | Zabbix, LibreNMS, PRTG, Prometheus con Grafana, plataformas comerciales |

En casi todos los operadores conviven los dos. El EMS de cada marca le pasa sus alarmas al NMS por una **interfaz hacia el norte** (*northbound interface*, NBI), la salida que un sistema ofrece a los sistemas que están «por encima» de él, y el NOC mira todo en el NMS. Cuando hace falta ir al detalle, el especialista abre el EMS de esa marca. El gestor de OLT del capítulo 29 de «Cómo funciona un telco», como SmartOLT o el sistema de cada fabricante, es un caso de EMS para la red de fibra; el curso [OLT: la cabecera de la red de fibra](https://aaramirez.github.io/olt/temario.html) cuenta lo que se vigila dentro de una OLT.

Con tres sistemas que se parecen tanto, la pregunta del día a día es a cuál ir. Clasifica tú.

> **Laboratorio interactivo: ¿EMS, NMS u OSS?**
>
> Quince tareas reales de un operador de fibra. Para cada una, decide qué sistema la hace: el EMS del fabricante, el NMS multimarca o el OSS. Después de cada respuesta verás por qué. Al final, mira en qué te equivocaste más: casi siempre es en el borde entre mirar y cambiar.
>
> Cada tarea queda en la columna que elegiste: en verde si acertaste, en rojo si no.
>
> Se usa en la página: https://aaramirez.github.io/nms/01-que-es-un-nms.html#01-lab-2

## Quién lo usa

Un NMS no es una herramienta solo del NOC. Lo abren personas de casi todas las áreas, cada una con su propia vista:

- **El NOC.** Vive en él. Mira la lista de alarmas abiertas, el mapa de la red y los gráficos de los enlaces más cargados. Su pregunta es «¿qué está fallando ahora y a cuántos clientes afecta?».
- **Soporte técnico.** Cuando un caso llega desde atención al cliente, mira el historial del equipo de esa zona: ¿hubo alarmas en la OLT de ese cliente?, ¿se cayó su puerto de fibra a la hora en que llamó?
- **Ingeniería.** Mira tendencias de semanas y meses: qué enlaces se están llenando, qué equipos tienen errores que crecen de a poco, cuándo hay que ampliar. Y es quien define los umbrales y las reglas.
- **Campo.** Los técnicos que reparan en la calle confirman desde el celular que el equipo que acaban de cambiar volvió a responder y que su alarma se despejó.
- **Gerencia.** Mira pocos números: la **disponibilidad** (*availability*), el porcentaje del tiempo en que la red funcionó; cuántos incidentes hubo y cuánto tardaron en resolverse.

> **En la práctica.** Cada área necesita una vista distinta de los mismos datos, y un buen NMS se configura para eso: el NOC ve alarmas en tiempo real, ingeniería ve tendencias, gerencia ve un resumen mensual. Cuando alguien dice «el NMS no sirve», muchas veces está mirando la vista de otro. La pregunta útil es qué decisión tiene que tomar esa persona y qué número le falta para tomarla; el capítulo 10 enseña a armar tableros con esa idea.

> **Un caso real.** Un operador FTTH de la región tenía un NMS que alarmaba por correo. Cada alarma de cada equipo generaba un mensaje, y en una noche mala el buzón del NOC recibía miles. Con el tiempo, el equipo creó una regla en su correo para mandar esos mensajes a una carpeta que nadie abría. Una madrugada, un corte de energía en una central agotó las baterías en cuatro horas sin que nadie lo viera: las alarmas de batería baja estaban en esa carpeta. El arreglo no fue cambiar de herramienta. Fue revisar una por una las reglas de alarma, quitar las que nunca llevaban a una acción, separar los avisos urgentes de los informativos y mandar los urgentes por un canal que despierta a alguien. Las partes 3 y 5 del curso tratan esa disciplina.

## Fibra Ejemplo y su semana en el NOC

Todo el curso sigue a un mismo operador, inventado: **Fibra Ejemplo**, el mismo del curso [Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html). Sus datos son ficticios y están elegidos para que las cuentas sean fáciles:

- **Cien mil clientes** de **FTTH** (*Fiber To The Home*, fibra hasta el hogar) en tres ciudades.
- **Ocho centrales** (también llamadas **nodos**), los edificios donde viven los equipos: Centro, Norte, Sur, Este, Oeste, Puerto, Lago y Valle. Cada una tiene un router de **agregación** (*aggregation*), que junta el tráfico de la central, y unas seis OLT: 48 en total, con unos 3.850 **puertos PON** (*Passive Optical Network*, red óptica pasiva), cada uno la salida de fibra que atiende a decenas de casas. La central Norte, con unos 12.500 clientes, atiende el barrio Las Acacias.
- **Un par de BNG por región** (*Broadband Network Gateway*, puerta de enlace de banda ancha), los equipos que reciben a cada cliente en la red y le dan su dirección y su velocidad: en la central Norte son `BNG-NORTE-1` y `BNG-NORTE-2`.
- **Un centro de datos** con los dos routers del **core** (núcleo de la red), `CORE-1` y `CORE-2`, y los servidores de nombres, de **RADIUS** (*Remote Authentication Dial-In User Service*, el servidor que autoriza a cada cliente), del **ACS** (*Auto Configuration Server*, servidor de autoconfiguración del equipo de la casa) y de gestión, donde vive el NMS.
- **Unos 250 equipos de red** que el NMS vigila uno por uno, entre routers, OLT, **switches** (conmutadores), servidores y los sistemas de energía de cada central. Sus nombres dicen qué son y dónde están: `OLT-NORTE-3` es la tercera OLT de la central Norte y `AGR-NORTE-1`, su router de agregación. Las cien mil **ONT** (*Optical Network Terminal*, terminal de red óptica), el equipo de cada casa, el NMS no las vigila una por una: las ve a través de la OLT de su barrio.
- **Una red de gestión** separada de la de los clientes, con direcciones privadas `10.10.0.0/16`, por la que viajan todas las preguntas y los avisos del NMS.
- **Un NOC** con turnos que cubren las 24 horas. En el curso conocerás a tres personas: **Daniela**, operadora del turno de noche; **Rodrigo**, el ingeniero de guardia al que se llama cuando el NOC no alcanza, y **Beatriz**, jefa de turno, que coordina los incidentes mayores.

El curso los acompaña durante una semana de su NOC. Cada día trae un problema distinto, y cada problema vuelve en los capítulos que lo explican:

*Diagrama: **Fibra Ejemplo y su semana en el NOC.** Arriba, la red del operador en pequeño: el centro de datos con los dos routers del core, las ocho centrales con su router de agregación y sus OLT, y las casas colgando de cada OLT. Abajo, una línea de tiempo de lunes a viernes con los cuatro problemas de la semana; el número de cada uno marca en el mapa dónde ocurre, y su tarjeta dice qué pasó y qué capítulos lo tratan. El color de cada problema dice qué área de FCAPS toca primero: rendimiento en azul, fallas en naranja.* ([ver el diagrama](https://aaramirez.github.io/nms/01-que-es-un-nms.html#01-diagrama-5))

- **Lunes, 21:40.** El enlace de subida de la `OLT-NORTE-3` hacia la `AGR-NORTE-1` llega al 96 %. Es el problema de rendimiento que abrió este capítulo: SNMP lo mide (capítulo 3), los umbrales lo convierten en alarma (capítulo 6) y la proyección dice cuándo ampliar (capítulo 10).
- **Martes, 14:05.** La ONT de la casa 1203, un cliente que también aparece en el curso de Gestión remota de equipos, manda su **último aviso** (*dying gasp*, «último aliento»): el mensaje que una ONT alcanza a mandar cuando se queda sin energía. Un solo cliente, una sola alarma: ¿hay que mandar un técnico?
- **Miércoles, 00:14.** Una retroexcavadora corta el cable de fibra troncal que une la central Sur con el centro de datos, por donde van sus dos enlaces hacia el core. En dos minutos llegan más de 3.000 eventos al NMS: el capítulo 7 los reduce a una causa y el capítulo 12 muestra cómo Beatriz maneja el incidente de punta a punta.
- **Viernes, 19:30.** Se corta la luz en un barrio de la central Lago y 340 ONT de la `OLT-LAGO-2` avisan a la vez. ¿Es un corte de energía o un corte de fibra? El patrón de los avisos lo dice.

Si los términos de redes de este capítulo (dirección IP, puerto, router) te resultan nuevos, el curso de [Redes de computadoras](https://aaramirez.github.io/redes-de-computadoras/temario.html) los explica desde cero.

Lo que te llevas de este capítulo cabe en una frase: **el NMS no arregla la red: la hace visible, a tiempo y sin ruido.** Visible, porque recoge lo que dicen cientos de equipos que nadie puede ir a mirar. A tiempo, porque avisa antes de que llame el cliente. Y sin ruido, porque de nada sirve ver todo si lo importante queda enterrado entre mil avisos que no piden nada.

### Pruébate

- **¿Qué hace un NMS y qué no hace?**
  Respuesta: Recoge lo que dicen los equipos, guarda los históricos, compara con umbrales, alarma y avisa a las personas. No configura equipos ni da de alta clientes: eso es del OSS, del sistema del fabricante o de una persona.
- **¿Cuáles son las seis piezas de un NMS?**
  Respuesta: Los colectores, la base de datos (series de tiempo, eventos e inventario), el motor de alarmas, los tableros, las notificaciones y la integración con los tickets.
- **¿De qué áreas de FCAPS es dueño el NMS y quién se ocupa de las otras?**
  Respuesta: De las fallas y el rendimiento. La configuración y la activación son del OSS, la contabilidad del BSS y la seguridad se reparte entre el control de acceso y el centro de seguridad.
- **¿Por qué el colector necesita dos lecturas para saber el tráfico de un puerto?**
  Respuesta: Porque el equipo solo cuenta bytes acumulados desde que se encendió. El tráfico es la diferencia entre dos lecturas, por 8, dividida por los segundos entre ellas.
- **¿Qué gana un operador con un NMS multimarca si ya tiene el EMS de cada fabricante?**
  Respuesta: Una sola vista de toda la red, que permite ver que la falla de un equipo de una marca explica las alarmas de equipos de otra. El EMS sigue siendo el lugar para configurar y diagnosticar a fondo.
- **Un enlace llega al 96 % de su capacidad un lunes a la noche. ¿Qué área de FCAPS es y quién lo detecta?**
  Respuesta: Rendimiento. Lo detecta el NMS al leer el contador del puerto y compararlo con el umbral, antes de que los clientes llamen.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una base de datos de series de tiempo y en qué se diferencia de una base de datos de tablas, como la de una planilla de clientes?
   Pista: busca «time series database» y «base de datos relacional».
2. ¿Qué capas propone el modelo TMN de la UIT y en cuál de ellas cae un EMS?
   Pista: busca «Telecommunications Management Network M.3010 capas».
3. ¿Qué formatos usan los sistemas de los fabricantes para entregar sus alarmas a otros sistemas por la interfaz hacia el norte?
   Pista: busca «EMS northbound interface CORBA SNMP REST alarm».
4. ¿Por qué muchos equipos y servidores de Internet no responden al ping, y qué otras formas hay de saber si están vivos?
5. ¿Qué es eTOM, del TM Forum, y cómo reparte los procesos de un operador entre «operaciones» y «negocio»?
   Pista: busca «TM Forum eTOM business process framework».

### Para saber más

- [Gestión de red, capítulo 27 de Cómo funciona un telco](https://aaramirez.github.io/telco/27-gestion-de-red.html) · lectura
- [El NOC, capítulo 31 de Cómo funciona un telco](https://aaramirez.github.io/telco/31-el-noc.html) · lectura
- [UIT-T M.3400: funciones de gestión de la TMN (inglés)](https://www.itu.int/rec/T-REC-M.3400) · norma
- [FCAPS (Wikipedia, inglés)](https://en.wikipedia.org/wiki/FCAPS) · lectura
- [Servidor de demostración de Prometheus](https://prometheus.demo.prometheus.io/targets) · herramienta
