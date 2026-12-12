---
titulo: "Telemetría y flujos: cuando el equipo empuja los datos"
curso: "NMS: la gestión de red"
posicion: "Capítulo 05 de 13"
url: https://aaramirez.github.io/nms/05-telemetria.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Telemetría y flujos: cuando el equipo empuja los datos

*Una foto cada cinco minutos no ve un pico de veinte segundos. Este capítulo muestra cómo un colector se suscribe una vez y recibe los datos de cada equipo cada pocos segundos, cómo esos datos llegan con estructura, dónde se guardan y cómo se averigua quién está usando un enlace lleno.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/nms/05-telemetria.html.

Es lunes, son las 21:40, y en el NOC de Fibra Ejemplo el tablero muestra que el enlace de subida de la `OLT-NORTE-3`, el que la une con el router de agregación `AGR-NORTE-1`, está al 96 %. Daniela, la operadora del turno de noche, mira el gráfico: una curva suave que sube desde las ocho. Noventa y seis no es cien. El enlace parece apretado, pero no lleno.

Sin embargo, en la misma media hora entran al centro de atención once llamadas de clientes de esa OLT: «el video se congela unos segundos y después sigue». Lo que Daniela no ve es que, dentro de esos cinco minutos que el gráfico resume en un solo punto, el enlace estuvo **lleno del todo** varias veces, durante quince o veinte segundos cada vez, y en esos segundos el equipo descartó paquetes. El promedio de cinco minutos los esconde.

Este capítulo explica las dos herramientas que resuelven esa noche. La primera es la **telemetría** (*telemetry*, medición a distancia), en la que el equipo empuja sus datos cada pocos segundos sin que nadie le pregunte. La segunda son los **flujos de tráfico** (*traffic flows*), que no dicen cuánto pasa por un enlace sino **quién** lo está usando.

## Lo que el sondeo cada cinco minutos no ve

El capítulo 3 mostró cómo trabaja **SNMP** (*Simple Network Management Protocol*, protocolo simple de gestión de red): el colector le pregunta al equipo cada cierto tiempo por sus contadores, y con dos lecturas calcula el tráfico. A ese preguntar a intervalos fijos se le llama **sondeo** (*polling*). En la mayoría de las redes el intervalo es de cinco minutos, y no por capricho: es lo que aguantan sin quejarse los equipos y el colector cuando hay cientos de equipos y miles de puertos.

> **Imagínalo así.** Piensa en un guardia que vigila un estacionamiento y cada cinco minutos saca una foto. Si un auto entra y sale en dos minutos, las fotos no lo muestran: para el registro, nunca estuvo. Si además el guardia anota «promedio de autos en los últimos cinco minutos», un minuto con el estacionamiento lleno y cuatro casi vacíos se ve como «medio lleno». La cámara de seguridad que graba todo el tiempo no tiene ese problema, pero llena un disco por semana.

El sondeo tiene dos cegueras que conviene separar:

- **Los picos cortos se aplanan.** El tráfico que calcula el colector es un promedio entre dos lecturas. Un pico de veinte segundos al 100 % dentro de un intervalo de trescientos segundos sube el promedio apenas un par de puntos. El enlace puede estar perdiendo paquetes y el gráfico decir 96 %.
- **Los cambios llegan tarde.** Si un puerto se cae justo después de una lectura, el colector se entera en la siguiente: hasta cinco minutos después. Las traps de SNMP (los avisos que el equipo manda solo, capítulo 3) acortan esa espera para los cambios de estado, pero no sirven para medir tráfico.

A los picos de unos pocos segundos o menos se les llama **microrráfagas** (*microbursts*). Son típicas de las redes de acceso: el video por Internet no llega parejo, sino a tirones, y miles de clientes que arrancan un video en el mismo segundo llenan un enlace que, en promedio, parece tener margen.

*Diagrama: **Lo que ve cada método.** Media hora del enlace de subida de la `OLT-NORTE-3`, de 21:30 a 22:00, con el eje vertical en porcentaje de su capacidad. La línea fina gris es el tráfico real, segundo a segundo, con tres picos que tocan el 100 %. Las barras anchas son lo que guarda el sondeo de cinco minutos: seis escalones que nunca pasan del 96 %. La línea de color es la telemetría cada diez segundos, que sí dibuja los tres picos. A la derecha, cuántos puntos guarda cada método en esa media hora: 6 frente a 180.* ([ver el diagrama](https://aaramirez.github.io/nms/05-telemetria.html#05-diagrama-1))

¿Por qué no bajar el sondeo a diez segundos y listo? Porque SNMP no fue pensado para eso. Cada consulta obliga al procesador del equipo a recorrer sus tablas y armar una respuesta, y en muchos equipos esa tarea tiene baja prioridad: si se le pregunta muy seguido, contesta tarde o deja de contestar. Además, el colector tiene que mantener miles de preguntas en vuelo. Por eso la industria invirtió la conversación.

Pruébalo con el enlace de la `OLT-NORTE-3`: elige cómo se mide y mueve el pico.

> **Laboratorio interactivo: Sondeo frente a telemetría**
>
> Elige el método de medición: sondeo cada 5 minutos o cada minuto, telemetría cada 10 segundos o cada segundo. Mueve la duración del pico y el momento en que empieza, y mira qué valor máximo registra cada método y si se entera de que el enlace se llenó. Abajo verás cuántos datos por día cuesta cada opción para los 250 equipos de Fibra Ejemplo.
>
> Datos de ejemplo. El costo supone 50.000 series (250 equipos con unas 200 cada uno) y 1,5 bytes por muestra comprimida.
>
> Se usa en la página: https://aaramirez.github.io/nms/05-telemetria.html#05-lab-1

## Telemetría en tiempo real: suscribirse y recibir

En la telemetría, el colector deja de preguntar. Se **suscribe** (*subscribe*) una sola vez: le dice al equipo qué datos quiere y con qué frecuencia, y desde ahí el equipo se los **empuja** (*push*) solo. Por eso también se la llama **telemetría por streaming** (*streaming telemetry*): los datos fluyen como un río, sin que nadie tenga que ir a buscarlos.

> **Imagínalo así.** Es la diferencia entre llamar al banco cada día para preguntar el saldo y activar las notificaciones de la aplicación: te suscribes una vez y te avisan cada vez que algo se mueve. El banco trabaja menos, porque no atiende tu llamada diaria, y tú te enteras antes.

El protocolo de telemetría más extendido en equipos de red es **gNMI** (*gRPC Network Management Interface*, interfaz de gestión de red sobre gRPC). Lo publicó **OpenConfig**, un grupo de operadores de red grandes que se juntó para pedirles a los fabricantes una forma común de gestionar sus equipos. gNMI viaja sobre **gRPC** (*gRPC Remote Procedure Calls*, llamadas a procedimientos remotos), un sistema para que un programa le pida cosas a otro por la red, que a su vez usa **HTTP/2** (la versión 2 del protocolo de la web, que permite muchas conversaciones a la vez por una sola conexión) cifrado con **TLS** (*Transport Layer Security*, seguridad de la capa de transporte). La IANA le reservó el puerto TCP `9339`.

Los datos no viajan como texto sino en un formato binario compacto, **Protocol Buffers** (*protobuf*), que ocupa mucho menos que el XML o el JSON y que el colector descifra muy rápido. Eso es lo que permite mandar miles de valores por segundo sin ahogar a nadie.

gNMI tiene cuatro operaciones: `Capabilities` (qué modelos de datos conoce el equipo), `Get` (una lectura puntual), `Set` (un cambio de configuración, que en un operador hace el OSS y no el NMS) y `Subscribe`, la que importa aquí. Una suscripción puede ser de tres modos:

- **`ONCE`**: manda todo una vez y termina. Es casi un `Get`.
- **`POLL`**: el colector pide «ahora» cada vez que quiere. Es un sondeo, pero por la conexión ya abierta.
- **`STREAM`**: la conexión queda abierta y el equipo manda datos sin parar. Es la telemetría de verdad, y tiene a su vez tres submodos: **`SAMPLE`** (una muestra cada cierto intervalo, por ejemplo cada 10 segundos, útil para contadores de tráfico), **`ON_CHANGE`** (solo cuando el valor cambia, útil para el estado de un puerto) y **`TARGET_DEFINED`** (el equipo elige el mejor de los dos para cada dato).

*Diagrama: **Una suscripción gNMI.** Dos participantes: el colector de telemetría, en el centro de datos, y el router `AGR-NORTE-1`; el tiempo corre hacia abajo. En la apertura, el colector abre una conexión gRPC cifrada al puerto 9339. En la suscripción (①), el colector manda un único `SubscribeRequest` en modo `STREAM`: los contadores de sus puertos cada 10 segundos (`SAMPLE`) y el estado de los puertos cuando cambie (`ON_CHANGE`). En la foto inicial (② y ③), el router manda el valor actual de todo lo pedido y luego un `sync_response`, que significa «ya tienes la foto completa». En el flujo continuo (④ a ⑦), el router manda una actualización cada 10 segundos y, en el instante en que uno de sus puertos cambia de estado (⑥), una actualización fuera de turno, en naranja. El colector no vuelve a preguntar. A la derecha, cuántos mensajes cuesta cada fase.* ([ver el diagrama](https://aaramirez.github.io/nms/05-telemetria.html#05-diagrama-2))

Hay un detalle de quién llama a quién. En la forma de gNMI que se ve arriba, el colector abre la conexión hacia el equipo (*dial-in*, el colector marca). Algunos fabricantes ofrecen también la forma inversa, en la que el equipo abre la conexión hacia el colector (*dial-out*, el equipo marca), útil cuando un cortafuegos no deja entrar conexiones hacia los equipos. El dato que viaja es el mismo.

La telemetría no reemplazó a SNMP de un día para otro. Exige equipos con software reciente y colectores capaces de digerir mucho más dato. En la práctica, muchos operadores la usan en los routers del core y de agregación, donde el tráfico es más valioso y los equipos son modernos, y siguen con SNMP en el resto. En Fibra Ejemplo, por ejemplo, los dos routers del core y los ocho routers de agregación mandan telemetría; las 48 OLT, de dos marcas distintas, se sondean por SNMP.

## Modelos YANG y OpenConfig: datos con estructura

Para suscribirse a un dato hay que poder nombrarlo. SNMP lo nombra con un **OID** (*Object Identifier*, identificador de objeto), una ruta de números en el árbol de la MIB (capítulo 3). Los bytes que entraron por un puerto son, en la MIB estándar IF-MIB, el objeto `ifHCInOctets`, con el OID `1.3.6.1.2.1.31.1.1.1.6`, seguido del número interno del puerto. Funciona, pero los números no se leen solos, y cada fabricante agrega sus propias ramas para todo lo que la MIB estándar no cubre.

La telemetría moderna nombra los datos con un **modelo de datos** (*data model*) escrito en **YANG** (*Yet Another Next Generation*, nombre informal: «otra nueva generación más»), un lenguaje que describe qué datos tiene un equipo, cómo se agrupan, de qué tipo es cada uno y cuáles se pueden cambiar. YANG está definido por la **IETF** (*Internet Engineering Task Force*, el grupo que escribe las normas de Internet), en su versión 1.1, en la [RFC 7950](https://www.rfc-editor.org/rfc/rfc7950). Es el mismo lenguaje que usan los protocolos de configuración NETCONF y RESTCONF, que son terreno del OSS; aquí nos interesa solo para leer.

> **Imagínalo así.** Un OID es como una dirección escrita solo con coordenadas: correcta, pero hay que tener el mapa al lado para saber qué es. Una ruta YANG es como una dirección postal: «calle Interfaces, número del puerto, departamento Estado, buzón Contadores». Se entiende al leerla.

El mismo contador de bytes, en el modelo de interfaces de OpenConfig, se nombra con una ruta legible:

```
/interfaces/interface[name=xe-0/0/1]/state/counters/in-octets
```

La ruta se lee de izquierda a derecha como carpetas: las interfaces, la interfaz que se llama `xe-0/0/1` (el nombre que le da el fabricante al puerto), su estado (`state`, lo que se mide, frente a `config`, lo que se configura), sus contadores y, dentro, los bytes de entrada. Cada dato tiene un tipo declarado: `in-octets` es un `counter64`, un contador de 64 bits que no se desborda en la práctica, a diferencia de los de 32 bits del capítulo 3.

*Diagrama: **El mismo dato, dos nombres.** A la izquierda, el árbol de la MIB de SNMP: una cadena de números (1, 3, 6, 1, 2, 1, 31…) que termina en `ifHCInOctets` y el número interno del puerto; cada número es una rama y hay que consultar la MIB para saber qué significa. A la derecha, el árbol del modelo YANG de OpenConfig: interfaces, interfaz `xe-0/0/1`, `state`, `counters`, `in-octets`, cada nivel con su nombre y una etiqueta con el tipo del dato. En el medio, una flecha doble: los dos apuntan al mismo contador del mismo puerto. Abajo, lo que gana el modelo: nombres legibles, tipos declarados, y la separación entre lo que se configura y lo que se mide.* ([ver el diagrama](https://aaramirez.github.io/nms/05-telemetria.html#05-diagrama-3))

Hay dos familias de modelos YANG, y en un operador conviven:

- **Modelos neutrales**: los de la IETF y los de **OpenConfig**, iguales para todos los fabricantes que los implementan. Con ellos, una misma suscripción sirve para routers de dos marcas distintas. Es la gran promesa: el colector no necesita aprender cada marca.
- **Modelos nativos** de cada fabricante, que describen todo lo que su equipo tiene, también lo que los modelos neutrales no cubren. Son más completos y menos portables, exactamente como las MIB propietarias de SNMP.

### Práctica (en la terminal): Mira por dentro el modelo de interfaces de OpenConfig

Vas a descargar los modelos públicos de OpenConfig y a dibujar su árbol con **pyang**, una herramienta libre que lee archivos YANG. Necesitas Python y Git. No te conectas a ningún equipo: solo lees archivos de texto.

```
# Windows (PowerShell)
python -m pip install pyang
git clone --depth 1 https://github.com/openconfig/public
python -m pyang -f tree -p public/release/models public/release/models/interfaces/openconfig-interfaces.yang

# macOS y Linux
python3 -m pip install pyang
git clone --depth 1 https://github.com/openconfig/public
python3 -m pyang -f tree -p public/release/models public/release/models/interfaces/openconfig-interfaces.yang
```

1. Busca en la salida la rama `state` y, dentro, `counters`. Anota tres contadores que reconozcas.
2. Fíjate en la columna de la izquierda: algunas líneas dicen `rw` y otras `ro`. Compara qué hay bajo `config` y qué hay bajo `state`.
3. Busca la rama `hold-time`, con sus valores `up` y `down`. Guárdala para el capítulo 6.

**Qué observar:** `rw` significa que el dato se puede leer y escribir (configuración) y `ro`, que solo se puede leer (estado medido). La telemetría se suscribe a las ramas `ro`. Los contadores son de tipo `counter64`, y los nombres se leen sin necesidad de una tabla de números. La rama `hold-time` es la forma en que el propio equipo puede esperar unos milisegundos antes de anunciar que un puerto se cayó o volvió; el capítulo 6 muestra la misma idea aplicada a las alarmas. Al terminar, puedes borrar la carpeta `public`.

## Frecuencia, volumen y bases de series de tiempo

Medir cada diez segundos en lugar de cada cinco minutos multiplica los datos por treinta. Eso tiene un costo que hay que hacer explícito, y para eso sirve una cuenta sencilla.

Cada cosa que se mide de forma continua (los bytes de entrada de un puerto, la temperatura de una tarjeta, la potencia óptica de un transceptor) es una **serie de tiempo** (*time series*): una lista de pares «hora, valor». Cada par es una **muestra** (*sample*). Si Fibra Ejemplo vigila 250 equipos y cada uno tiene en promedio unas 200 series (puertos por métricas), son 50.000 series. Entonces:

| Intervalo | Muestras por serie al día | Muestras al día (50.000 series) | Disco al día, a 1,5 bytes por muestra |
|---|---|---|---|
| 5 minutos (sondeo) | 288 | 14,4 millones | unos 22 MB |
| 1 minuto | 1.440 | 72 millones | unos 108 MB |
| 10 segundos (telemetría) | 8.640 | 432 millones | unos 650 MB |
| 1 segundo | 86.400 | 4.320 millones | unos 6,5 GB |

Los 1,5 bytes por muestra no son un error: las bases de datos pensadas para esto comprimen muchísimo, porque guardan diferencias entre valores vecinos que casi siempre son pequeñas. Una **base de datos de series de tiempo** (*time series database*, TSDB) está hecha para ese trabajo: escribir millones de muestras por minuto, guardarlas en orden de tiempo y contestar rápido preguntas como «el máximo de este puerto, minuto a minuto, en la última semana». Prometheus e InfluxDB son ejemplos de código abierto del mercado; muchas plataformas comerciales traen la suya.

Con estos volúmenes, nadie guarda todo para siempre. Lo normal es una **retención por niveles** (*tiered retention*): el dato fino de diez segundos se guarda unos días; después se resume en promedios y máximos de cinco minutos, que se guardan meses; y después en resúmenes por hora, que se guardan años. A esa operación de resumir se le llama **reducción de resolución** (*downsampling*). El truco es guardar el **máximo** además del promedio: así el resumen de cinco minutos sigue recordando que hubo un pico, aunque ya no diga cuándo exactamente.

*Diagrama: **Del equipo al disco.** De izquierda a derecha: los routers del core y de agregación mandan telemetría gNMI cada 10 segundos y las OLT se sondean por SNMP cada 5 minutos; las dos corrientes llegan a sus colectores, que las traducen a un formato común; de ahí van a la base de series de tiempo. La base se dibuja en tres cajones apilados según la antigüedad: 10 segundos por 7 días, 5 minutos (promedio y máximo) por 13 meses, 1 hora por 5 años. A la derecha, los consumidores: el motor de alarmas, que lee el dato más fresco, y los tableros y reportes, que leen los resúmenes.* ([ver el diagrama](https://aaramirez.github.io/nms/05-telemetria.html#05-diagrama-4))

¿Entonces cuál es la frecuencia correcta? Depende de la pregunta. Para ver la congestión de un enlace del core, diez segundos. Para la temperatura de una sala, cinco minutos sobra. Para la tendencia de ocupación que decide si se compra otro enlace (capítulo 10), un resumen por hora alcanza. Medir todo lo más fino posible no es mejor: es más caro y llena los tableros de ruido.

Mira lo que hace el promedio con datos reales en un sistema de monitoreo público.

### Práctica (en el navegador): El mismo tráfico, promediado de dos maneras

El proyecto Prometheus mantiene un servidor de demostración que se mide a sí mismo cada 15 segundos. Vas a graficar el tráfico de su placa de red con dos ventanas de promedio distintas. No necesitas cuenta y no cambias nada.

1. Abre [la página de consultas del servidor de demostración](https://prometheus.demo.prometheus.io/query) y elige la pestaña *Graph*, con un rango de 1 hora.
2. Escribe esta expresión y ejecútala: `rate(node_network_receive_bytes_total{device="ens4"}[1m]) * 8`. Es el tráfico de entrada en bits por segundo, promediado por minuto.
3. Agrega un segundo panel con la misma expresión, pero cambia `[1m]` por `[10m]`.
4. Compara las dos curvas y anota el valor más alto de cada una.

**Qué observar:** la curva de un minuto tiene picos y valles; la de diez minutos es suave y su máximo es más bajo, aunque el tráfico sea exactamente el mismo. Es el efecto del sondeo de cinco minutos sobre el enlace de la `OLT-NORTE-3`. La función `rate` hace la misma cuenta que el colector de SNMP con dos lecturas de un contador. Prometheus es, además, un colector que pregunta (cada 15 segundos en esta demostración), no uno que recibe telemetría: la frontera entre sondeo y telemetría está en quién inicia y con qué frecuencia, no en la herramienta. Los números varían según la hora en que mires.

## Flujos de tráfico: NetFlow, IPFIX y sFlow

Volvamos al lunes. Con telemetría, Daniela ve que el enlace de la `OLT-NORTE-3` se llena por momentos. La pregunta siguiente es la que importa para decidir: **¿quién lo llena?** ¿Es todo el barrio viendo un partido, un solo cliente con algo raro, o un ataque? Los contadores no lo saben: cuentan bytes, no de quién son. Para eso están los flujos.

> **Imagínalo así.** Los contadores del puerto son el contador de autos de una autopista: dicen cuántos pasaron. Los flujos son el registro de la caseta de peaje: para cada viaje anotan de dónde venía, adónde iba, a qué hora entró y salió, y cuánto pagó. Con el registro del peaje se puede contestar «¿quién usa esta autopista a las nueve de la noche?».

Un **flujo** (*flow*) es una conversación en una dirección: todos los paquetes que comparten la misma dirección IP de origen, la misma de destino, el mismo puerto de origen, el mismo de destino y el mismo protocolo. A esos cinco datos se les llama la **quíntupla** (*5-tuple*). Una película que un cliente ve por Internet es, en esencia, un flujo grande desde el servidor de video hasta su casa.

El equipo que ve pasar el tráfico es el **exportador** (*exporter*). Lleva una tabla de flujos activos, la **caché de flujos** (*flow cache*), y por cada paquete suma uno al contador de paquetes y su tamaño al de bytes de su flujo. Cuando el flujo termina, o cuando lleva cierto tiempo activo, lo **exporta**: manda un **registro de flujo** (*flow record*) con la quíntupla, los paquetes, los bytes y las horas de inicio y fin a un **colector de flujos** (*flow collector*), que los guarda y permite agruparlos. Hay tres formatos principales:

- **NetFlow**, creado por Cisco. La versión 5 tiene un formato fijo; la versión 9 ([RFC 3954](https://www.rfc-editor.org/rfc/rfc3954)) introdujo las **plantillas** (*templates*): el exportador primero dice qué campos va a mandar y después manda los datos, así se pueden agregar campos nuevos sin cambiar el protocolo. Por costumbre se manda por UDP al puerto `2055`.
- **IPFIX** (*IP Flow Information Export*, exportación de información de flujos IP), la versión normalizada por la IETF a partir de NetFlow 9, en la [RFC 7011](https://www.rfc-editor.org/rfc/rfc7011). Su puerto reservado es el `4739`. Es la opción neutral entre marcas.
- **sFlow**, que hace algo distinto: no arma flujos en el equipo. Toma **uno de cada N paquetes** al azar, copia sus primeros bytes y los manda al colector por UDP al puerto `6343`, junto con los contadores de las interfaces. El colector reconstruye los flujos a partir de las muestras. Al no llevar una tabla, es liviano y funciona hasta en conmutadores simples.

La exportación tiene dos tiempos que conviene conocer. El **tiempo de inactividad** (*inactive timeout*): si un flujo no tiene paquetes durante, por ejemplo, 15 segundos, se da por terminado y se exporta. Y el **tiempo activo** (*active timeout*): un flujo largo, como una película de dos horas, se exporta por tramos, por ejemplo cada minuto, para que el colector no se entere recién cuando termine.

*Diagrama: **La vida de un flujo IPFIX.** Tres participantes: el `AGR-NORTE-1` como exportador, el colector de flujos y el analista del NOC; el tiempo corre hacia abajo. ① Llega el primer paquete de una película: el exportador crea una entrada en su caché con la quíntupla. ② Siguen llegando paquetes: suma paquetes y bytes a la misma entrada. ③ Al principio, y cada cierto tiempo, el exportador manda la plantilla que dice qué campos trae cada registro. ④ Vence el tiempo activo de 60 segundos: exporta el registro con lo acumulado y sigue contando. ⑤ La película termina y pasan 15 segundos sin paquetes: vence el tiempo de inactividad, exporta el último registro y borra la entrada. ⑥ y ⑦ Daniela pide al colector «los diez destinos que más bytes mandaron en los últimos cinco minutos» y recibe la lista. A la derecha, las tres fases: medir en el equipo, exportar por UDP al puerto 4739, analizar en el colector.* ([ver el diagrama](https://aaramirez.github.io/nms/05-telemetria.html#05-diagrama-5))

Un exportador de un enlace de diez gigabits ve millones de paquetes por segundo, y armar un flujo con cada uno exige memoria y procesador. Por eso también NetFlow e IPFIX se configuran casi siempre con **muestreo** (*sampling*): el equipo mira uno de cada 1.000 paquetes y el colector multiplica por 1.000. Para los flujos grandes, que son los que llenan un enlace, el error es pequeño. Para los pequeños, la estimación es mala o el flujo ni aparece. Es un buen trato cuando la pregunta es «¿quién consume más?», y uno malo cuando la pregunta es «¿pasó alguna vez un paquete de tal dirección?».

En Fibra Ejemplo, el `AGR-NORTE-1` exporta IPFIX muestreado del puerto que lo une con la `OLT-NORTE-3`. A las 21:40 del lunes, el colector contesta la pregunta de Daniela en un minuto: no es un cliente raro ni un ataque, es el barrio entero mirando video y bajando una actualización. Averígualo tú.

> **Laboratorio interactivo: ¿Quién usa el enlace?**
>
> Son las 21:40 del lunes y el enlace de subida de la `OLT-NORTE-3` está casi lleno. Agrupa los flujos de los últimos cinco minutos por servicio de destino, por cliente o por tipo de tráfico, y mira quién consume más. Después cambia la tasa de muestreo y mira cuánto se equivoca la estimación de cada grupo con respecto al tráfico real.
>
> Flujos inventados de cinco minutos (21:35 a 21:40) en el puerto del `AGR-NORTE-1` hacia la `OLT-NORTE-3`, un enlace de 10 Gbps al 96 %. Los servicios tienen nombres genéricos.
>
> Se usa en la página: https://aaramirez.github.io/nms/05-telemetria.html#05-lab-2

Los flujos sirven para mucho más que esta noche. Ingeniería los usa para planificar: si el 40 % del tráfico va a un mismo proveedor de video, conviene una conexión directa con él. Seguridad los usa para ver ataques: miles de flujos chicos hacia un mismo destino son la firma de un **ataque de denegación de servicio** (*denial of service*, DoS). Y los flujos tocan datos personales, porque dicen qué cliente habló con qué servicio: se guardan con acceso restringido y solo el tiempo que la ley y la política de privacidad del operador permiten.

> **Un caso real.** Un operador FTTH de la región tenía todos sus enlaces de agregación por debajo del 80 % en los reportes de cinco minutos y, aun así, recibía reclamos de video entrecortado cada noche entre las 21 y las 23. Activó telemetría cada diez segundos en los routers de agregación durante dos semanas y encontró que cuatro enlaces tocaban el 100 % varias veces por hora, en ráfagas de diez a treinta segundos. Los flujos mostraron que coincidían con el inicio de partidos y estrenos en las plataformas de video. La ampliación de esos cuatro enlaces, que el reporte de cinco minutos no justificaba, se adelantó seis meses, y los reclamos nocturnos bajaron a la mitad. Desde entonces, el reporte de capacidad del operador muestra el máximo de diez segundos junto al promedio.

## Los datos del equipo del cliente

Las cien mil ONT y routers de las casas también tienen datos valiosos: la potencia óptica que reciben, la calidad de su Wi-Fi, cuántos aparatos tienen conectados. Pero el NMS no se los pide uno por uno. Las ONT las ve a través de su OLT, que conoce el estado y la potencia de cada una. Y lo que vive en el equipo de la casa (el Wi-Fi, los aparatos conectados, las pruebas de velocidad) lo recolecta el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración) por TR-069 o por su sucesor, TR-369, que también tiene suscripciones parecidas a las de gNMI. Ese tema es del curso [Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/11-datos-del-equipo.html), en su capítulo 11. El NMS puede recibir de ahí resúmenes, por ejemplo cuántos equipos de un barrio tienen mala señal, pero no carga cien mil series por cada métrica.

> **En la práctica.** Si trabajas en el NOC, cuando un gráfico de cinco minutos dice 90 % y los clientes reclaman cortes, sospecha de las ráfagas: pide el máximo, no el promedio, o la vista de telemetría si el equipo la tiene. Si trabajas en atención, «se congela unos segundos y sigue» en muchos clientes de un mismo barrio a la misma hora suele ser congestión, no un problema de cada casa. Y si trabajas en ingeniería o en finanzas, recuerda que cada salto de frecuencia de medición multiplica el disco: elige la frecuencia por la pregunta, no por el gusto de ver más fino.

Lo que te llevas de este capítulo es una regla para elegir: **cuanto más fino el dato, mejor se ve la red, y más cuesta guardarlo; se elige la frecuencia según la pregunta.** La telemetría muestra lo que el sondeo aplana, los flujos dicen quién está detrás del tráfico, y una buena base de series de tiempo guarda lo fino unos días y el resumen, con su máximo, por años.

### Pruébate

- **¿Por qué un gráfico de cinco minutos puede decir 96 % mientras el enlace pierde paquetes?**
  Respuesta: Porque cada punto es el promedio de cinco minutos: un pico de veinte segundos al 100 % sube el promedio muy poco, y durante ese pico el equipo descarta paquetes.
- **¿Qué cambia en la telemetría con respecto al sondeo?**
  Respuesta: El colector se suscribe una sola vez y el equipo le empuja los datos solo, cada pocos segundos o cuando un valor cambia. Nadie vuelve a preguntar.
- **En una suscripción gNMI, ¿qué diferencia hay entre `SAMPLE` y `ON_CHANGE`?**
  Respuesta: `SAMPLE` manda una muestra a intervalos fijos (útil para contadores de tráfico); `ON_CHANGE` manda el dato solo cuando cambia (útil para el estado de un puerto).
- **¿Qué gana un operador al nombrar los datos con un modelo YANG en lugar de un OID?**
  Respuesta: Nombres legibles, tipos de datos declarados, la separación entre lo configurable y lo medido y, con modelos neutrales como OpenConfig, una misma suscripción para equipos de varias marcas.
- **Con 50.000 series medidas cada 10 segundos, ¿cuántas muestras al día guarda la base?**
  Respuesta: 50.000 × 8.640 = 432 millones de muestras al día.
- **¿Qué pregunta responden los flujos que los contadores de un puerto no pueden responder?**
  Respuesta: Quién usa el enlace: qué orígenes, destinos, servicios o clientes generan el tráfico.
- **¿Por qué sFlow puede funcionar en un conmutador simple y NetFlow sin muestreo no?**
  Respuesta: Porque sFlow solo copia uno de cada N paquetes y lo manda al colector, sin llevar una tabla de flujos; NetFlow arma y actualiza en el equipo una entrada por cada flujo, lo que exige memoria y procesador.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es HTTP/2 y por qué permite muchas conversaciones a la vez por una sola conexión?
   Pista: busca «HTTP/2 multiplexación de streams».
2. ¿Cómo hace Protocol Buffers para ocupar menos que JSON con los mismos datos?
   Pista: busca «protobuf varint encoding».
3. ¿Qué es el búfer de un puerto de un router y por qué un búfer más grande no resuelve del todo las microrráfagas?
   Pista: busca «buffer sizing bufferbloat microbursts».
4. ¿Cómo comprime Prometheus sus muestras para llegar a uno o dos bytes por muestra?
   Pista: busca «Gorilla compression time series Facebook delta of delta».
5. ¿Qué dice la ley de protección de datos de tu país sobre cuánto tiempo puede un operador guardar los registros de tráfico de sus clientes?
   Pista: busca «retención de datos de tráfico telecomunicaciones» y el nombre de tu país.

### Para saber más

- [Especificación de gNMI (OpenConfig, inglés)](https://github.com/openconfig/reference/blob/master/rpc/gnmi/gnmi-specification.md) · norma
- [RFC 7950: el lenguaje de modelado YANG 1.1 (inglés)](https://www.rfc-editor.org/rfc/rfc7950) · norma
- [RFC 7011: IPFIX (inglés)](https://www.rfc-editor.org/rfc/rfc7011) · norma
- [gnmic, un cliente y colector de gNMI de código abierto (inglés)](https://gnmic.openconfig.net/) · herramienta
- [Almacenamiento de Prometheus (inglés)](https://prometheus.io/docs/prometheus/latest/storage/) · referencia
- [Gestión de red, capítulo 27 de Cómo funciona un telco](https://aaramirez.github.io/telco/27-gestion-de-red.html) · lectura
