---
titulo: "Capacidad y tableros: decidir con datos"
curso: "NMS: la gestión de red"
posicion: "Capítulo 10 de 13"
url: https://aaramirez.github.io/nms/10-capacidad-y-tableros.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Capacidad y tableros: decidir con datos

*El enlace que se llenó el lunes no se llenó de golpe: venía subiendo desde hacía un año, y los datos estaban en el NMS. Este capítulo convierte esas medidas en decisiones: cuándo se llena un enlace o un puerto PON, cuándo hay que pedir la ampliación y cómo se arma un tablero que cada persona entienda en un vistazo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/nms/10-capacidad-y-tableros.html.

El martes por la mañana, después del lunes en que el enlace de subida de la `OLT-NORTE-3` llegó al 96 %, el jefe de ingeniería hizo la pregunta incómoda: «¿Esto nos tomó por sorpresa?». La respuesta estaba en el NMS. Hace un año, el percentil 95 de la hora pico de ese enlace era del 62 %. Cada mes subió un poco: unos tres puntos. Pasó el 80 % hace cuatro meses, y nadie lo miró. El lunes no fue una sorpresa: fue una fecha que se podía calcular.

El capítulo 9 enseñó a medir el rendimiento sin engañarse: percentiles, línea base, tendencias. Este capítulo usa esas medidas para dos cosas. La primera es la **gestión de capacidad** (*capacity management*): saber con anticipación cuándo un recurso de la red se va a llenar y pedir su ampliación a tiempo. La segunda son los **tableros** (*dashboards*): las pantallas que muestran esos datos a cada persona que tiene que decidir algo, desde Daniela en el turno de noche hasta la gerencia.

> **Imagínalo así.** Piensa en una familia que ve crecer a sus hijos. Nadie espera a que el zapato le apriete al niño para comprar el siguiente: se mide el pie cada tanto, se ve cuánto creció desde la última vez y se compra el número siguiente un poco antes, porque la tienda tarda en tenerlo. Y en la puerta de la heladera hay una lista con tres cosas que hacen falta esta semana, no un inventario de toda la casa. La capacidad es medir el pie con tiempo; el tablero es la lista de la heladera.

## Tendencias de utilización y proyección

Proyectar la capacidad de un enlace tiene tres pasos, y los tres se apoyan en lo que el NMS ya guarda.

**Primero, el número correcto.** No sirve el promedio del día (capítulo 9). Se usa el percentil 95 de la **hora pico** (*busy hour*), la franja en que la red está más cargada, que en una red residencial cae de noche, entre las 20:00 y las 23:00. Se calcula para cada día y se resume por mes. Para el enlace de la `OLT-NORTE-3`, la serie de los últimos doce meses va del 62 % al 91 %.

**Segundo, la tendencia.** Se ajusta una curva a esa serie. En el capítulo 9 la potencia de una ONT bajaba en línea recta; el tráfico, en cambio, suele crecer en **porcentaje**: un tanto por ciento más cada mes sobre lo que ya había, como un interés compuesto. Si el tráfico crece un 3,2 % por mes, en un año crece un 46 %, y el enlace pasa del 62 % al 91 %. Las plataformas lo hacen con una regresión sobre el logaritmo de los datos o, más simple, con la tasa de crecimiento de los últimos meses.

**Tercero, la proyección.** Con la tendencia se calcula cuándo el enlace cruza dos líneas. El **umbral de planificación** (*planning threshold*), casi siempre entre el 70 % y el 80 % del p95 de la hora pico, es el punto en que la ampliación ya debería estar hecha, porque por encima la congestión empieza a sentirse en los picos cortos que el p95 no muestra. Y la **saturación**, cuando el p95 de la hora pico llega al 100 % y los clientes la sufren todas las noches.

*Diagrama: **Proyección del enlace de subida de la `OLT-NORTE-3`.** El eje horizontal va de hace doce meses a seis meses en el futuro; el vertical, el p95 de la hora pico. Los puntos son los valores mensuales medidos, del 62 % al 91 %. La curva continua es la tendencia (3,2 % por mes) y se vuelve punteada hacia el futuro. Dos líneas horizontales: el umbral de planificación del 80 %, que la curva cruzó hace cuatro meses, y el 100 %, que alcanzará en unos tres. Una franja marca el plazo de una ampliación (unas ocho semanas): termina en el cruce del umbral y empieza en la fecha límite para pedirla. Esa fecha quedó atrás hace casi seis meses: el pedido está atrasado.* ([ver el diagrama](https://aaramirez.github.io/nms/10-capacidad-y-tableros.html#10-diagrama-1))

La proyección se lee con humildad. Supone que el futuro se parece al pasado, y hay cosas que cambian la pendiente de un mes a otro: una campaña comercial que suma clientes en la zona, un plan nuevo de 1.000 megas, un mundial de fútbol. Por eso se recalcula cada mes, y ingeniería conversa con ventas para saber qué viene. Una regla práctica: si la proyección dice que el enlace se llena en menos tiempo del que lleva ampliarlo, ya se llegó tarde.

Mueve tú la tendencia y mira qué fecha cambia.

> **Laboratorio interactivo: Proyecta el enlace**
>
> Doce meses del p95 de la hora pico del enlace de subida de la `OLT-NORTE-3`. Mueve el crecimiento mensual, el umbral de planificación y cuánto tarda una ampliación. Mira en qué mes cruza el umbral, cuándo se satura y la fecha límite para pedir la ampliación. Después aprieta «Ampliar a 2 × 10 Gbps» y mira cuánto tiempo compra.
>
> Los puntos de los últimos doce meses son medidos (crecieron un 3,2 % por mes, del 62 % al 91 %). El deslizador cambia el crecimiento de aquí en adelante, por ejemplo por una campaña comercial o un plan nuevo.
>
> Se usa en la página: https://aaramirez.github.io/nms/10-capacidad-y-tableros.html#10-lab-1

La misma cuenta se puede hacer con datos reales en un sistema de monitoreo público.

### Práctica (en el navegador): Proyecta cuándo se llena un disco

El servidor de demostración público de **Prometheus** tiene una función hecha para proyectar: `predict_linear`, que ajusta una recta a la historia reciente y estima el valor dentro de un tiempo dado. Vas a usarla con el espacio libre en el disco de su máquina de prueba, que se comporta como la capacidad de un enlace: se va llenando. No hace falta cuenta y no cambias nada.

1. Abre [la consulta de Prometheus](https://prometheus.demo.prometheus.io/graph).
2. Pega cada expresión, aprieta *Execute* y mira el valor en la pestaña *Table*. La primera es el espacio libre de hoy, en gigabytes; la segunda, el que habrá dentro de siete días según la tendencia de las últimas seis horas; la tercera, lo mismo con la tendencia de los últimos tres días.

```
node_filesystem_avail_bytes{mountpoint="/"} / 1e9
predict_linear(node_filesystem_avail_bytes{mountpoint="/"}[6h], 7*86400) / 1e9
predict_linear(node_filesystem_avail_bytes{mountpoint="/"}[3d], 7*86400) / 1e9
```

3. Pasa a la pestaña *Graph* con la segunda expresión y elige un rango de un día: verás cómo la proyección cambia hora a hora.

**Qué observar:** las dos proyecciones casi nunca coinciden. La de seis horas reacciona a lo último que pasó (si en esas horas el disco se llenó rápido, proyecta un desastre); la de tres días es más estable. Es el mismo dilema del laboratorio: cuánta historia usar. Si el resultado sale mayor que el valor de hoy, la tendencia reciente libera espacio, cosa que en una red casi nunca pasa con el tráfico. Los números de la máquina de demostración cambian solos con el tiempo.

## Cuándo ampliar un enlace o un puerto PON (la asignación de recursos es del OSS)

Saber cuándo se llena algo no alcanza: hay que saber **cuánto tarda arreglarlo**. Ampliar el enlace de subida de una OLT no es un clic. Hay que tener puertos libres en la tarjeta de subida de la OLT y en el router de agregación, módulos ópticos, una fibra dentro de la central entre los dos equipos y una ventana de mantenimiento. Si todo está en el almacén, son unas semanas; si hay que comprar tarjetas, pueden ser meses. Ese **plazo de ampliación** (*lead time*) es el que convierte una proyección en una fecha límite:

**fecha límite para pedir = fecha en que cruza el umbral de planificación − plazo de ampliación**

Para el enlace de la `OLT-NORTE-3`, una ampliación sencilla lleva unas ocho semanas, y el enlace cruzó el 80 % hace cuatro meses: la fecha límite para pedirla quedó atrás hace casi seis. Ahora el apuro es otro, porque la saturación está a unos tres meses. Ingeniería tiene dos caminos:

- **Sumar un segundo enlace de 10 Gbps** y agruparlo con el primero en un **LAG** (*Link Aggregation Group*, grupo de agregación de enlaces), que los equipos usan como si fuera uno solo de 20 Gbps. Es rápido si hay puertos libres, y baja la utilización a la mitad: compra unos dos años con este ritmo de crecimiento.
- **Pasar a un enlace de 100 Gbps.** Necesita tarjetas nuevas en los dos extremos y más tiempo, pero resuelve el problema por muchos años.

La respuesta habitual es hacer las dos cosas: el LAG ahora, para salir del apuro, y el enlace de 100 Gbps planificado con calma. El número también cuenta una historia de clientes: con unos 2.000 clientes en esa OLT y un 91 % de 10 Gbps en la hora pico, cada cliente usa en promedio unos 4,5 Mbps a esa hora, aunque tenga un plan de 500. La red no se dimensiona para que todos usen su plan completo a la vez, sino para lo que de verdad usan juntos, y esa cifra crece cada año.

### El puerto PON

En un **puerto PON** (*Passive Optical Network*, red óptica pasiva) la cuenta tiene dos límites. El primero es el **tráfico**: un puerto GPON reparte 2,488 Gbps de bajada y 1,244 Gbps de subida entre todas sus ONT. El segundo es la **cantidad de ONT**: el árbol de splitters fija cuántas casas puede tener. En Las Acacias, cada puerto tiene 64 casas posibles con la cascada 1:8 × 1:8. El puerto `0/5/3`, por ejemplo, tenía 26 ONT al momento del alta de Carmen Díaz; con la penetración del 60 % prevista para el tercer año serán unas 38. A 4,5 Mbps cada una en la hora pico, son unos 170 Mbps: menos del 7 % de la bajada del puerto. En una red residencial GPON, lo que se llena primero suele ser el árbol de splitters, no el ancho de banda; el tráfico se vuelve el límite cuando los clientes con planes de un giga se multiplican.

Las salidas, en ese caso, son tres: mover algunos clientes a un puerto con menos carga, dividir el árbol para usar más puertos de la OLT o pasar el puerto a una tecnología más rápida, como **XGS-PON** (10 Gbps simétricos), que puede convivir en la misma fibra. Cómo se diseña la planta es tema del curso [GPON](https://aaramirez.github.io/gpon/temario.html), y cómo se configura el puerto, del curso [OLT](https://aaramirez.github.io/olt/temario.html).

### Quién hace qué

El NMS mide, proyecta y avisa: es el dueño de los datos de utilización y de la tendencia. Ingeniería de capacidad decide qué ampliar y cuándo. Pero **asignar los recursos** (qué puerto libre de la OLT y del router se usa, qué módulo, qué fibra de la central) y emitir la orden de trabajo para instalarlos es del **OSS** (*Operations Support Systems*, sistemas de soporte a la operación), que lleva el inventario oficial. El curso [OSS](https://aaramirez.github.io/oss/temario.html) explica esa asignación. Cuando la ampliación queda hecha, el NMS cierra el círculo: descubre el puerto nuevo (capítulo 2), empieza a medirlo y muestra que la utilización bajó.

*Diagrama: **El ciclo de una ampliación.** Cinco participantes: el NMS, ingeniería de capacidad, el OSS, el equipo de campo y el NOC. En la detección (① y ②), el reporte mensual del NMS muestra que el enlace cruzó el umbral y proyecta la saturación; ingeniería decide sumar un segundo enlace de 10 Gbps. En la asignación (③ y ④), ingeniería pide los recursos al OSS, que reserva los puertos y el módulo en el inventario y emite la orden de trabajo. En la ejecución (⑤ y ⑥), campo instala y conecta en una ventana de mantenimiento, mientras el NOC silencia las alarmas esperadas. En la verificación (⑦), el NMS descubre el puerto nuevo y confirma que el p95 bajó a la mitad. A la derecha, cuánto tarda cada fase: lo más largo es conseguir y asignar los recursos.* ([ver el diagrama](https://aaramirez.github.io/nms/10-capacidad-y-tableros.html#10-diagrama-2))

## Tableros por audiencia: NOC, ingeniería y gerencia

Un **tablero** (*dashboard*) es una pantalla con varios **paneles** (*panels*), cada uno con un gráfico, un número o una lista, que se actualiza solo con los datos del NMS. El error más común es querer un tablero para todos. Cada audiencia tiene una pregunta distinta, un ritmo distinto y un tiempo de atención distinto:

|  | NOC | Ingeniería | Gerencia |
|---|---|---|---|
| Pregunta | ¿Qué está roto ahora y qué atiendo primero? | ¿Qué se está degradando y qué hay que ampliar? | ¿Estamos cumpliendo y dónde hay riesgo? |
| Ritmo | Segundos; la pantalla se actualiza sola cada 30 a 60 segundos | Días y semanas | Meses |
| Dónde se mira | Pantallas grandes en la pared, a dos metros | La computadora, con filtros y detalle | Una reunión o un informe |
| Qué muestra | Mapa de centrales con su estado, alarmas activas por severidad, enlaces que pasan su umbral, incidentes en curso | Tendencias de p95, los 20 enlaces más cargados, proyecciones, ONT con potencia que cae, errores que crecen | Disponibilidad del mes frente a la meta, incidentes mayores, riesgos de capacidad, experiencia del cliente |
| Qué no debe mostrar | Lo que no exige una acción ahora | Lo que ya se resolvió | Detalles técnicos sin traducir |

Daniela mira el tablero del NOC de reojo durante ocho horas: tiene que ver en un segundo si algo se puso rojo, desde su escritorio. Al ingeniero de capacidad le sirve un tablero que le deje elegir la central y comparar meses. Y a la gerencia le sirven cuatro números con su meta y su tendencia, y una frase que diga qué decisión se le pide.

*Diagrama: **Tres tableros, tres preguntas.** Tres maquetas lado a lado. A la izquierda, el del NOC: un mapa de las ocho centrales con colores, la lista de alarmas activas ordenadas por severidad y una franja con los enlaces sobre su umbral; casi todo en gris, salvo lo que pide acción. En el centro, el de ingeniería: una selección de central arriba, la tendencia del p95 de los enlaces de la central Norte con la proyección punteada y una tabla de los enlaces más cargados. A la derecha, el de gerencia: cuatro números grandes con su meta (disponibilidad, incidentes mayores, enlaces en riesgo y reclamos por cada mil clientes), cada uno con una flecha que dice si mejoró o empeoró respecto del mes anterior. Arriba de cada maqueta, la pregunta que responde.* ([ver el diagrama](https://aaramirez.github.io/nms/10-capacidad-y-tableros.html#10-diagrama-3))

## Cómo se diseña un buen tablero: pocos números, contexto y colores con significado

Un tablero bueno se reconoce porque la persona que lo mira sabe qué hacer en pocos segundos. Las reglas que más ayudan son pocas.

**Una pregunta por tablero.** Antes de agregar un panel, se escribe la pregunta que responde y para quién. Si el panel no ayuda a responderla, sobra. «Ventas del mes» puede ser un dato precioso, pero en la pared del NOC distrae.

**Pocos números.** Entre seis y nueve paneles es un buen límite para una pantalla. Con veinte, el ojo no sabe dónde mirar y el panel importante pierde contra los demás. Lo más importante va arriba a la izquierda, donde se empieza a leer.

**Contexto.** Un número solo no dice nada: «91 %» ¿es mucho? Con contexto se entiende: «91 %, umbral 80 %, hace un mes 88 %». Cada panel muestra su referencia: la meta, el umbral, la línea base o el mismo valor del período anterior. Y siempre las unidades y el rango de tiempo.

**Colores con significado.** El color se gasta: si todo tiene color, nada resalta. La regla de los NOC es que lo normal se vea apagado (gris o verde muy suave) y que el rojo signifique «alguien tiene que actuar». El naranja dice «mirar», nunca «decorar». Y como una parte de las personas no distingue bien el rojo del verde, el color nunca va solo: se acompaña de un símbolo o de una palabra.

**La frescura del dato.** Un tablero verde puede mentir si los datos dejaron de llegar: si el colector se cayó hace una hora, el panel muestra el último valor bueno. Por eso cada tablero del NOC dice cuándo llegó el último dato, y un panel sin datos se pinta distinto, no verde. Quién vigila al propio NMS es tema del capítulo 13.

**Gráficos que se leen.** Las líneas sirven para tendencias; las barras, para comparar; un número grande, para un indicador con meta. Los relojes de aguja (*gauges*) ocupan mucho lugar para un solo número, y los gráficos de torta en tres dimensiones deforman las proporciones.

*Diagrama: **El mismo dato, mal y bien contado.** A la izquierda, un tablero recargado: una docena de paneles de todos los colores, tres relojes de aguja, una torta, el pronóstico del clima, y el enlace de la `OLT-NORTE-3` al 96 % perdido en un rincón, en el mismo verde que los demás. A la derecha, el mismo momento en un tablero de seis paneles: todo en gris salvo el enlace, en rojo con la palabra «sobre el umbral», su valor, el umbral y la tendencia de la semana; arriba a la derecha, la hora del último dato. Debajo de cada uno, cuántos segundos tarda una persona en encontrar el problema.* ([ver el diagrama](https://aaramirez.github.io/nms/10-capacidad-y-tableros.html#10-diagrama-4))

Arma tú el tablero del NOC y ponlo a prueba con la semana de Fibra Ejemplo.

> **Laboratorio interactivo: Arma el tablero del NOC**
>
> Elige qué paneles van en la pantalla del NOC (hay diez posibles) y simula los incidentes de la semana: el enlace al 96 %, el corte troncal, el apagón, la OLT que no responde y la ONT con la potencia que cae. Mira qué panel los muestra, en cuántos minutos los ve el turno y si se detectan a tiempo. Fíjate en lo que pasa cuando pones todos los paneles.
>
> Supuestos: cada panel tarda unos segundos en mirarse, así que la pantalla se lee en unos 0,2 minutos por panel; con más de nueve, los ojos se saturan y se suman 3 minutos. «A tiempo» es en 5 minutos o menos.
>
> Se usa en la página: https://aaramirez.github.io/nms/10-capacidad-y-tableros.html#10-lab-2

## Grafana y los tableros de las plataformas como ejemplos

Casi todos los NMS traen sus propios tableros: **Zabbix** tiene paneles, mapas de red y tableros con gráficos; **LibreNMS**, mapas y páginas por equipo; **PRTG**, mapas que se pueden colgar en una pared. Sirven para empezar, pero cada uno muestra solo sus datos.

La herramienta de tableros más difundida del código abierto es **Grafana**. No guarda datos: se conecta a **fuentes de datos** (*data sources*) como Prometheus, InfluxDB, una base SQL o el propio Zabbix, mediante un complemento, y dibuja paneles con lo que consulta. Eso le permite mostrar en una sola pantalla los datos de sistemas distintos: el tráfico del NMS, las sesiones del BNG y los tickets abiertos. Tres funciones suyas son útiles en un operador:

- **Variables**: un selector arriba del tablero («central: Norte») que cambia todos los paneles a la vez. Con un solo tablero de ingeniería se recorren las ocho centrales.
- **Umbrales y colores por valor**: cada panel define a partir de qué valor cambia de color, con la regla de la sección anterior.
- **Listas de reproducción** (*playlists*): rotan varios tableros en una pantalla de la pared, cada tantos segundos.

Grafana es un ejemplo del mercado entre varios: **Kibana** y **OpenSearch Dashboards** se usan mucho para los registros (capítulo 4), y las plataformas comerciales de monitoreo traen sus propios tableros. Lo que este capítulo enseña vale para cualquiera.

### Práctica (en el navegador): Mira tableros reales en Grafana Play

El proyecto Grafana mantiene un sitio público de demostración, **Grafana Play**, con decenas de tableros que se pueden mirar sin cuenta. Vas a leerlos con las reglas de este capítulo, sin cambiar nada.

1. Abre [Grafana Play](https://play.grafana.org/) y entra en la lista de tableros (*Dashboards*).
2. Elige dos tableros distintos, por ejemplo uno de monitoreo de servidores o de red y otro de demostración de tipos de paneles.
3. En cada uno, anota: ¿qué pregunta responde y para quién?, ¿cuántos paneles tiene?, ¿qué colores usa y qué significan?, ¿cada número tiene su referencia (meta, umbral, período anterior)?
4. Busca un tablero con una variable arriba (un selector desplegable) y cámbiala: mira cómo cambian todos los paneles a la vez.
5. Cambia el rango de tiempo arriba a la derecha (por ejemplo, de la última hora a los últimos siete días).

**Qué observar:** la mayoría de los tableros de demostración muestran muchas cosas, porque su objetivo es lucir lo que la herramienta puede hacer, no responder una pregunta. Fíjate en cuáles te dejan saber en un vistazo si algo anda mal y en cuáles tienes que leer cada panel. Al cambiar el rango de tiempo, observa cómo un pico que se veía claro en la última hora se aplana en siete días: es la resolución del capítulo 9. Los tableros del sitio cambian con el tiempo, así que los nombres pueden no coincidir con los de este texto.

## Disponibilidad medida; el reporte contractual de SLA está en el curso OSS

El tablero de gerencia casi siempre empieza con un número: la **disponibilidad** (*availability*), el porcentaje del tiempo en que algo funcionó. El NMS la mide con lo que ya tiene: sabe cuándo cada equipo dejó de responder y cuándo volvió, y, gracias al mapa de dependencias y al inventario (capítulos 2 y 7), a cuántos clientes afectó cada caída.

La cuenta básica es:

**disponibilidad = (tiempo total − tiempo sin servicio) ÷ tiempo total**

Un mes de 30 días tiene 43.200 minutos. Un domingo, la tarjeta 5 de la `OLT-NORTE-1`, la que atiende Las Acacias, estuvo caída de 3:12 a 8:52: 340 minutos. Para un cliente de Las Acacias, la disponibilidad de ese mes fue de (43.200 − 340) ÷ 43.200 = 99,21 %. Para todo Fibra Ejemplo la misma falla casi no se nota, porque se mide **ponderada por clientes**: unas 205 casas afectadas durante 340 minutos sobre unos cien mil clientes durante todo el mes da una disponibilidad del 99,998 %. Los dos números son verdaderos y responden preguntas distintas: el primero dice qué vivió cada cliente; el segundo, cómo anduvo la red en conjunto. Un buen tablero de gerencia muestra los dos, o al menos dice cuál es.

*Diagrama: **La misma caída, medida de dos formas.** Arriba, una barra que representa el mes de un cliente de Las Acacias, 43.200 minutos, con una franja roja de 340 minutos el domingo de la caída de la tarjeta 5: disponibilidad del 99,21 %. Abajo, una cuadrícula que representa a los cien mil clientes de Fibra Ejemplo, con un punto rojo diminuto para las unas 205 casas afectadas: disponibilidad ponderada por clientes del 99,998 %. A la derecha, la flecha hacia el OSS: el reporte del contrato de cada cliente, con sus exclusiones y su penalidad, se arma allí.* ([ver el diagrama](https://aaramirez.github.io/nms/10-capacidad-y-tableros.html#10-diagrama-5))

La disponibilidad que mide el NMS tiene sus límites, y conviene decirlos en el propio tablero. Mide lo que el NMS ve: si una ONT no responde porque el cliente la desenchufó, para el NMS es una caída. No sabe qué tiempo estaba excluido por contrato, como una ventana de mantenimiento avisada. Y no sabe qué se le prometió a cada cliente. Por eso el **reporte de cumplimiento del SLA** (*Service Level Agreement*, acuerdo de nivel de servicio), el que se le entrega a un cliente como la Farmacia Las Acacias, con su meta del 99,5 %, sus exclusiones y sus penalidades, lo arma el OSS con los datos del NMS. El curso [OSS](https://aaramirez.github.io/oss/temario.html) muestra ese reporte; aquí basta con saber de dónde salen sus minutos.

> **Un caso real.** Un operador FTTH de la región tenía en la pared del NOC un tablero con más de treinta paneles, armado a lo largo de años: cada vez que algo fallaba sin que nadie lo viera, se agregaba un panel. Una noche, un enlace de agregación pasó del 95 % durante horas sin que nadie lo notara, aunque su panel estaba en la pantalla, verde oscuro entre otros verdes. El equipo rehízo el tablero desde cero con una sola pregunta («¿qué tengo que atender ahora?»): quedaron ocho paneles, todo en gris salvo lo que exige una acción, y los treinta paneles viejos pasaron a un tablero de ingeniería. La lección: un tablero no mejora agregando paneles, sino quitando los que no responden su pregunta.

> **En la práctica.** Si trabajas en ventas o en marketing, avisa a ingeniería antes de una campaña fuerte en una zona: la proyección de capacidad supone que el crecimiento sigue igual, y una campaña cambia la pendiente. Si trabajas en finanzas, la fecha límite para pedir una ampliación es también la fecha en que hace falta el presupuesto; un pedido atrasado sale más caro, en urgencias y en clientes que se van. Y si te piden armar un tablero, empieza por escribir arriba la pregunta y el nombre de la persona que lo va a mirar.

Este capítulo cierra la parte de rendimiento con una regla para cualquier pantalla: **un tablero responde una pregunta concreta para una persona concreta; si no, es decoración.**

### Pruébate

- **¿Qué número se usa para proyectar la capacidad de un enlace y por qué?**
  Respuesta: El percentil 95 de la hora pico, resumido por mes. El promedio del día esconde la noche, y la hora pico es cuando los clientes usan la red todos juntos.
- **Un enlace crece un 3 % por mes y hoy está al 80 %. Ampliarlo lleva cuatro meses. ¿Llega a tiempo si lo pide hoy?**
  Respuesta: No: ya está en el umbral, así que la ampliación debió pedirse hace cuatro meses. Si la pide hoy, pasará cuatro meses sobre el 80 % y llegará a 80 × 1,03⁴ ≈ 90 % antes de que esté lista; no se satura, pero los clientes lo notan en los picos.
- **¿Qué suele llenarse primero en un puerto GPON residencial, el ancho de banda o las casas?**
  Respuesta: Las casas: el árbol de splitters fija cuántas ONT puede tener el puerto (64 en Las Acacias), y con el tráfico actual en la hora pico esas ONT usan una fracción pequeña de los 2,488 Gbps.
- **¿Por qué un tablero del NOC debería mostrar la hora del último dato?**
  Respuesta: Porque si el colector deja de recibir datos, los paneles quedan congelados en el último valor bueno y la pantalla se ve verde aunque no se esté midiendo nada.
- **Una caída de 340 minutos en un mes de 30 días, ¿qué disponibilidad deja para los clientes afectados?**
  Respuesta: (43.200 − 340) ÷ 43.200 ≈ 99,21 %.
- **¿Quién mide la disponibilidad y quién arma el reporte contractual del SLA?**
  Respuesta: El NMS mide los minutos sin servicio y los clientes afectados. El OSS arma el reporte de cada contrato, con sus exclusiones y penalidades, a partir de esos datos.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el crecimiento compuesto y cómo se calcula cuántos meses tarda algo en duplicarse si crece un 3 % mensual?
   Pista: busca «regla del 72».
2. ¿Cómo reparte un LAG el tráfico entre sus enlaces y por qué una sola conexión muy grande no puede usar los dos a la vez?
   Pista: busca «LACP hashing».
3. ¿Qué diferencias hay entre GPON, XGS-PON y 25G PON, y cómo conviven en la misma fibra?
   Pista: busca «coexistencia GPON XGS-PON longitudes de onda».
4. ¿Por qué cerca del 100 % de utilización la demora de una cola crece tan rápido?
   Pista: busca «teoría de colas utilización y tiempo de espera».
5. ¿Qué paletas de colores se usan para que un gráfico se lea bien con daltonismo?
   Pista: busca «paletas aptas para daltonismo».

### Para saber más

- [Buenas prácticas para tableros, documentación de Grafana (inglés)](https://grafana.com/docs/grafana/latest/dashboards/build-dashboards/best-practices/) · lectura
- [Grafana Play: tableros públicos de demostración](https://play.grafana.org/) · herramienta
- [Funciones de consulta de Prometheus, entre ellas predict_linear (inglés)](https://prometheus.io/docs/prometheus/latest/querying/functions/) · referencia
- [Gestión de red, capítulo 27 de Cómo funciona un telco](https://aaramirez.github.io/telco/27-gestion-de-red.html) · lectura
