---
titulo: "Syslog y eventos: el diario de cada equipo"
curso: "NMS: la gestión de red"
posicion: "Capítulo 04 de 13"
url: https://aaramirez.github.io/nms/04-syslog-y-eventos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Syslog y eventos: el diario de cada equipo

*SNMP cuenta números; syslog cuenta lo que pasó, con palabras y con hora. Este capítulo muestra cómo es una línea de syslog, cómo se juntan millones de ellas en un solo lugar, cómo se busca la que importa y cómo se convierte un patrón de mensajes en un aviso útil.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/nms/04-syslog-y-eventos.html.

Miércoles, 00:16. Dos minutos después del corte del cable de fibra troncal de la central Sur, Rodrigo, el ingeniero de guardia, se conecta desde su casa. El NMS ya le dijo **qué** dejó de verse: toda la central Sur, inalcanzable desde las 00:14:03. Pero Rodrigo necesita saber **por qué**: ¿se apagó la central, alguien cambió algo, o se cortó una fibra? Para eso abre otra pantalla: la de los registros.

Ahí, entre millones de líneas de la noche, hay una que lo dice todo. A las 00:14:03, el router `CORE-1` escribió en su diario que su puerto hacia la central Sur se cayó **por pérdida de señal óptica**, y en el mismo segundo `CORE-2` escribió lo mismo de su propio enlace. No por un reinicio, no por un cambio: la luz dejó de llegar por los dos enlaces a la vez, que viajan por el mismo cable. Eso es un cable cortado, y con ese dato Rodrigo puede despertar a la cuadrilla correcta.

Ese diario se llama **syslog** (de *system log*, registro del sistema). El curso general lo presentó en su [capítulo 27](https://aaramirez.github.io/telco/27-gestion-de-red.html) junto a SNMP. Aquí vemos cómo es cada línea, cómo se recogen todas en un solo lugar, cómo se busca en ellas, cómo se convierten en avisos y por qué, sin un reloj bien puesto, no sirven de nada.

## El formato de syslog: severidad, origen y mensaje

> **Imagínalo así.** Piensa en el libro de novedades de la portería de un edificio. Cada guardia anota con su letra lo que pasa: «22:10, entró el técnico del ascensor», «23:45, se cortó la luz del pasillo 3», «02:00, ronda sin novedades». Cada anotación tiene hora, quién la escribe y qué pasó; las importantes van subrayadas en rojo. Nadie le pregunta nada al guardia: él anota por su cuenta. Y si a la mañana siguiente hay que reconstruir la noche, el libro es lo primero que se abre.

Cada equipo de la red lleva ese libro y manda cada anotación, apenas la escribe, a un servidor central. Cada anotación es una **línea de syslog**, un mensaje de texto corto con un formato fijo. La versión actual del formato está en la **[RFC 5424](https://www.rfc-editor.org/rfc/rfc5424)** del **IETF** (*Internet Engineering Task Force*, grupo de trabajo de ingeniería de Internet), de 2009; la anterior, que todavía usan muchos equipos, se describe en la [RFC 3164](https://www.rfc-editor.org/rfc/rfc3164). Así se ve la línea de la noche del miércoles:

```
<187>1 2026-11-25T00:14:03.412-04:00 CORE-1 ifmgr - LINKDOWN - Interfaz et-0/0/7 (hacia AGR-SUR-1) DOWN: perdida de senal optica
```

De izquierda a derecha:

- **`<187>`, la prioridad** (*PRI*). Junta dos datos en un número: la **facilidad** (*facility*), que dice qué parte del sistema escribe, y la **severidad** (*severity*), que dice qué tan grave es. Se calcula así: **prioridad = facilidad × 8 + severidad**. Los equipos de red suelen usar las facilidades `local0` a `local7` (números 16 a 23); aquí es `local7` (23), y 23 × 8 + 3 = 187: severidad 3, error.
- **`1`, la versión** del formato (la de la [RFC 5424](https://www.rfc-editor.org/rfc/rfc5424)).
- **La hora**, con fecha, milisegundos y huso horario. Es el dato que más importa y el que más falla (más abajo).
- **`CORE-1`, el origen** (*hostname*): qué equipo lo escribió.
- **`ifmgr`, la aplicación**: qué proceso dentro del equipo. Después vienen el número de proceso (`-` si no se informa) y un **identificador de mensaje** (*MSGID*), aquí `LINKDOWN`.
- **`-`, los datos estructurados**: pares de nombre y valor opcionales, que casi ningún equipo de red usa todavía.
- **El mensaje**: texto libre, en el idioma y con el estilo que eligió el fabricante.

La **severidad** tiene ocho niveles, del 0 al 7, y es la primera herramienta para no ahogarse:

| Nivel | Nombre | Qué significa | Ejemplo en una OLT |
|---|---|---|---|
| 0 | `emerg` | el equipo está inutilizable | — |
| 1 | `alert` | hay que actuar ya | falla de todas las fuentes de energía |
| 2 | `crit` | condición crítica | una tarjeta de servicio se apagó |
| 3 | `err` | error | un puerto de subida cayó |
| 4 | `warning` | advertencia | temperatura alta en una tarjeta |
| 5 | `notice` | normal, pero digno de atención | alguien cambió la configuración |
| 6 | `info` | informativo | una ONT se registró |
| 7 | `debug` | detalle para depurar | cada paso interno de un proceso |

Dos cosas conviene saber. La primera: la severidad la elige el fabricante, no el operador, y no siempre con buen criterio; hay equipos que marcan como `err` cosas que no lo son. La segunda: el **mensaje es texto libre**. Dos marcas dicen lo mismo con palabras distintas, y la misma marca cambia la redacción entre versiones de software. Eso hace que todo lo que viene después (buscar, filtrar, convertir en alarmas) dependa de entender el texto.

*Diagrama: **Una línea de syslog, campo por campo.** Arriba, la línea completa del miércoles a las 00:14:03, con cada campo subrayado en un color. Debajo, una caja por campo: la prioridad `<187>`, desarmada en facilidad `local7` (23) y severidad 3 (`err`) con la cuenta 23 × 8 + 3; la versión; la hora con su huso horario; el origen `CORE-1`; la aplicación y el identificador de mensaje; los datos estructurados vacíos; y el mensaje en texto libre. Al pie, la escala de severidades del 0 al 7, con las de arriba en rojo y las de abajo en gris: lo que el NOC mira y lo que casi nunca se mira.* ([ver el diagrama](https://aaramirez.github.io/nms/04-syslog-y-eventos.html#04-diagrama-1))

### Práctica (en la terminal): Un colector de syslog en tu computadora

Vas a armar un colector de syslog de juguete y un «equipo» que le manda líneas, los dos en tu propia computadora y en el mismo programa de **Python**. Así verás la línea tal como viaja, con su prioridad en número. Necesitas Python 3. Guarda este programa como `syslog_local.py`:

```
import logging, logging.handlers, socket, threading, time

# 1. El colector: escucha en el puerto UDP 5514 de tu propia computadora
colector = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
colector.bind(("127.0.0.1", 5514))

def escuchar():
    while True:
        datos, origen = colector.recvfrom(2048)
        print("RECIBIDO:", datos.decode(errors="replace"))

threading.Thread(target=escuchar, daemon=True).start()

# 2. El equipo: manda lineas de syslog con la facilidad local7
equipo = logging.getLogger("OLT-PRUEBA")
equipo.setLevel(logging.DEBUG)
envio = logging.handlers.SysLogHandler(address=("127.0.0.1", 5514),
                                       facility=logging.handlers.SysLogHandler.LOG_LOCAL7)
envio.setFormatter(logging.Formatter("%(name)s: %(message)s"))
equipo.addHandler(envio)

equipo.debug("detalle interno del proceso de registro")
equipo.info("la ONT 0/1/1/5 se registro")
equipo.warning("temperatura de la tarjeta 2: 68 C")
equipo.error("puerto de subida 1 DOWN: perdida de senal")
equipo.critical("fuente de energia 1 sin tension")
time.sleep(1)
```

Después ejecútalo:

```
# Windows
python syslog_local.py

# macOS y Linux
python3 syslog_local.py
```

1. Mira las cinco líneas recibidas. Cada una empieza con un número entre `<` y `>`.
2. Réstale 184 (que es 23 × 8, la facilidad `local7`) a cada número y anota la severidad que queda.
3. Cambia `LOG_LOCAL7` por `LOG_LOCAL0` (facilidad 16), vuelve a ejecutarlo y compara los números.

**Qué observar:** las prioridades van de `<191>` (debug, 7) a `<186>` (crítico, 2), siguiendo la cuenta facilidad × 8 + severidad. Python traduce sus niveles a los de syslog: su `critical` es la severidad 2. Fíjate también en lo que **falta**: estas líneas no traen hora ni nombre de equipo, como algunos equipos simples. Un colector real les pone la hora de llegada, que no es la hora en que pasó la cosa: por eso la [RFC 5424](https://www.rfc-editor.org/rfc/rfc5424) exige que el equipo ponga la suya. Y nadie confirmó nada: igual que SNMP, syslog viaja por UDP y, si una línea se pierde, nadie se entera.

## Recolección centralizada (Graylog y la pila de Elastic como ejemplos)

Cada equipo guarda en su memoria las últimas líneas de su diario, unas pocas miles. Es útil para un técnico que entra al equipo, pero no sirve para operar una red: cuando un equipo se reinicia, su diario suele perderse justo con las líneas que explicaban por qué. Y nadie puede entrar a 250 equipos, uno por uno, a leer su diario a las 00:16. Por eso todos los equipos mandan cada línea, apenas la escriben, a un **colector de syslog** (*syslog collector*) central.

El transporte tiene tres variantes:

- **UDP, puerto 514**: la tradicional y la más común. Simple y liviana, pero sin confirmación: en una tormenta, o con la red congestionada, se pierden líneas.
- **TCP**: con entrega confirmada y en orden. Si el colector no responde, el equipo puede guardar las líneas un rato y mandarlas después.
- **TLS sobre TCP, puerto 6514** ([RFC 5425](https://www.rfc-editor.org/rfc/rfc5425)): igual que TCP, pero cifrada. Los registros cuentan quién entró a qué equipo y qué cambió, así que viajar en texto plano no es buena idea fuera de una red de gestión aislada.

En Fibra Ejemplo, los registros viajan por la red de gestión, `10.10.0.0/16`, hasta los colectores del centro de datos. Y eso tiene una consecuencia que la noche del miércoles se ve clarísima: cuando se corta la troncal de la central Sur, **sus equipos siguen escribiendo en su diario, pero sus líneas ya no llegan**. Lo que explica el corte no lo escribe ningún equipo de la central Sur: lo escriben `CORE-1` y `CORE-2`, del otro lado de la fibra.

Del colector en adelante, una plataforma de registros hace cuatro trabajos:

1. **Recibir** las líneas de todos los equipos, por cualquiera de los transportes.
2. **Analizar** (*parse*) cada línea: separar sus campos (hora, origen, severidad, aplicación, mensaje) y, si hay reglas para ese tipo de mensaje, sacar del texto los datos que importan, como el nombre de la interfaz o el número de ONT.
3. **Enriquecer**: agregar datos que la línea no trae, como la central, el rol del equipo o el cliente afectado, consultando el inventario (capítulo 2).
4. **Indexar y guardar**, para que se pueda buscar en segundos entre miles de millones de líneas.

Hay varias familias de herramientas para eso, todas como ejemplos del mercado. **Graylog** es una plataforma de registros de código abierto, con versión comercial. La **pila de Elastic** (*Elastic Stack*, antes llamada ELK por Elasticsearch, Logstash y Kibana) junta un motor de búsqueda, un procesador de entrada y una interfaz de tableros. **Grafana Loki** guarda los registros más barato a cambio de búsquedas más limitadas. Y hay servicios comerciales que hacen todo eso como suscripción. Los colectores más simples, como **rsyslog** o **syslog-ng**, que vienen en casi todo Linux, reciben y guardan en archivos, y muchas veces se ponen delante de la plataforma para repartir la carga.

*Diagrama: **El viaje de una línea de syslog.** Cinco participantes, de izquierda a derecha: el router `CORE-1`, el colector, el procesador, el índice y el motor de reglas; arriba a la derecha, aparte, el SIEM del área de seguridad. El tiempo corre hacia abajo. ① A las 00:14:03, `CORE-1` manda la línea por UDP 514 y nadie le contesta. ② El colector la recibe y le anota la hora de llegada. ③ El procesador separa los campos y saca del texto la interfaz y el motivo («pérdida de señal»). ④ La enriquece con el inventario: el enlace va hacia `AGR-SUR-1`, en la central Sur. ⑤ La guarda en el índice. ⑥ El motor de reglas la compara con sus patrones y abre un evento «enlace troncal caído». ⑦ Una copia de las líneas de acceso y de cambios sale hacia el SIEM. A la derecha, las fases: el viaje y el análisis tardan milisegundos; la regla, lo que dure su ventana.* ([ver el diagrama](https://aaramirez.github.io/nms/04-syslog-y-eventos.html#04-diagrama-2))

## Buscar y filtrar en millones de líneas

Fibra Ejemplo tiene unos 250 equipos de red. En una noche tranquila, entre todos, escriben unas cinco millones de líneas al día: sesiones de clientes que empiezan y terminan, ONT que se registran, personas que entran a los equipos, procesos internos que informan que siguen vivos. En la noche del miércoles, entre las 00:14 y las 00:16, llegan más de 3.000. Encontrar la que explica todo es buscar una aguja en un pajar, y hay técnicas para eso.

**Filtrar por severidad.** Lo primero es esconder lo informativo: mostrar solo de `warning` (4) para arriba deja afuera la gran mayoría de las líneas.

**Filtrar por tiempo.** El NMS sabe a qué hora dejó de responder el `AGR-SUR-1`: las 00:14. La causa está en el minuto anterior o en el mismo minuto, no media hora antes. Una ventana de dos o tres minutos alrededor del primer síntoma reduce el pajar a unos cientos de líneas.

**Filtrar por origen.** Si la central Sur quedó aislada, sus equipos no mandaron nada desde las 00:14. Hay que buscar en los **vecinos**: los equipos del otro lado de los enlaces que se cortaron, según el mapa del capítulo 2. Aquí, `CORE-1` y `CORE-2`.

**Buscar por texto.** Las plataformas permiten buscar palabras y combinarlas: `DOWN AND (signal OR LOS)`. Como cada marca redacta distinto, conviene conocer las palabras de cada una o, mejor, que el procesador haya traducido los mensajes a campos comunes, como «tipo de evento: enlace caído».

**Mirar el silencio.** A veces la pista no está en lo que llegó, sino en lo que dejó de llegar. Un gráfico de cuántas líneas por minuto manda cada central muestra a la central Sur cayendo a cero a las 00:14. Eso, por sí solo, ya dice «aislada».

> **Laboratorio interactivo: Filtra el diluvio**
>
> Diez mil líneas de syslog de la noche del miércoles, entre las 23:30 y las 00:30. Combina filtros de severidad, de hora, de equipo y de texto hasta que la primera línea de la lista sea la que explica el corte. Mira también el gráfico de líneas por minuto de cada central: una de ellas se queda en silencio.
>
> Se usa en la página: https://aaramirez.github.io/nms/04-syslog-y-eventos.html#04-lab-1

## De mensaje a evento: reglas y patrones

Leer líneas sirve para investigar. Para **operar**, hace falta que la plataforma convierta algunas líneas en **eventos** (*events*): registros con estructura (qué pasó, en qué equipo, con qué gravedad) que el motor de alarmas puede tratar igual que un aviso SNMP. El capítulo 6 explica qué eventos se vuelven alarmas; aquí vemos cómo una línea de texto se vuelve evento.

La herramienta es la **regla** (*rule*). Una regla de syslog tiene cuatro partes:

1. **El patrón** (*pattern*): qué mensajes le interesan. Puede ser una palabra («`LINKDOWN`»), una combinación («`DOWN` y `signal`») o una **expresión regular** (*regular expression*), un patrón de texto que además saca datos del mensaje, como el nombre de la interfaz o el número de ONT.
2. **La agrupación** (*grouping*): de quién se cuentan los mensajes. Por equipo, por puerto PON, por dirección de origen.
3. **La ventana** (*window*): en cuánto tiempo se cuentan. Por ejemplo, dos minutos.
4. **El umbral** (*threshold*): cuántos mensajes hacen falta para abrir el evento.

Las reglas más simples tienen umbral 1: «cada vez que aparezca `LINKDOWN` en un router de core, abrir un evento». Pero muchas líneas solo significan algo **en cantidad**. Una ONT que pierde la señal (en las OLT suele aparecer como **LOS**, *Loss of Signal*, pérdida de señal) casi siempre es un cliente que desenchufó su equipo: no merece despertar a nadie. Veinte ONT del mismo puerto PON que pierden la señal en el mismo minuto ya no son veinte clientes desenchufando: es una fibra cortada antes del splitter. Y cuarenta intentos fallidos de entrar a un equipo en tres minutos, desde la misma dirección, son alguien probando contraseñas.

*Diagrama: **Una regla, de los mensajes al evento.** Arriba, una línea de tiempo de una madrugada en la `OLT-NORTE-1` con puntos: cada punto es una línea «LOS de ONT», coloreada por puerto PON. Casi todos están sueltos, separados por minutos. A las 03:10, en el puerto `0/3/2`, aparece un montón de puntos juntos. Debajo, la regla con sus cuatro partes en cajas: patrón «LOS de ONT», agrupar por puerto PON, ventana de 2 minutos, umbral de 8. Una ventana deslizante recorre la línea de tiempo: con los puntos sueltos nunca llega a 8; sobre el montón de las 03:10 llega a 22 y abre un evento «posible corte de fibra en el puerto 0/3/2». A la derecha, cuántos eventos abren otras reglas: con umbral 1, uno por cada punto.* ([ver el diagrama](https://aaramirez.github.io/nms/04-syslog-y-eventos.html#04-diagrama-3))

Ajustar una regla es un equilibrio. Umbral bajo y ventana larga: se detecta todo, y también mucho ruido. Umbral alto y ventana corta: poco ruido, pero se escapan los problemas que empiezan despacio. Además, una buena regla abre **un** evento y después espera: si en el minuto siguiente llegan otros veinte mensajes iguales, se suman al mismo evento en lugar de abrir veinte nuevos. Esa idea, la **deduplicación**, se desarrolla en el capítulo 6.

> **Laboratorio interactivo: Del registro a la alarma**
>
> Una madrugada de registros de la `OLT-NORTE-1`: pérdidas de señal de ONT y accesos fallidos al equipo. Elige el patrón, cómo agrupar, la ventana y el umbral, y mira en la línea de tiempo cuántos eventos abre tu regla. Busca la regla que detecta el corte de fibra de las 03:10 y el ataque de contraseñas de las 02:00 sin abrir eventos por los clientes que apagan su ONT.
>
> Se usa en la página: https://aaramirez.github.io/nms/04-syslog-y-eventos.html#04-lab-2

## Retención, volumen y costo

Los registros ocupan lugar, y el lugar cuesta. Haz la cuenta de Fibra Ejemplo: cinco millones de líneas por día, de unos 250 bytes cada una, son 1,25 GB por día en bruto. Los índices que permiten buscar rápido suelen ocupar tanto o más que los datos, y lo prudente es guardar dos copias por si falla un disco. Con eso, cada día de registros ocupa del orden de 5 GB, y un año, casi 2 TB. No es enorme, pero crece con cada equipo y, sobre todo, con el nivel de detalle.

El peligro más común es el **nivel debug**. Un técnico que diagnostica un problema pone un equipo en nivel 7 para ver cada paso interno, y se olvida de volverlo atrás. Ese solo equipo puede escribir cientos de líneas por segundo, más que el resto de la red junta. Por eso las plataformas vigilan el volumen por origen y avisan cuando un equipo se dispara.

Para que el costo no crezca sin control, los registros se guardan por niveles:

- **Caliente** (*hot*): los últimos días, en discos rápidos y con índice completo. Es donde busca el NOC.
- **Tibio** (*warm*): semanas o meses, en discos más baratos, con búsquedas más lentas.
- **Frío** (*cold*) o archivo: meses o años, comprimidos, para auditorías o investigaciones. Recuperarlos puede tardar horas.

Cuánto tiempo guardar en cada nivel no es una decisión técnica solamente. Los registros de acceso a los equipos pueden ser pedidos por auditorías internas o por la regulación de cada país, y los registros que identifican a clientes caen bajo las leyes de protección de datos. Lo decide el operador con sus áreas de seguridad y legales; la plataforma solo lo cumple.

## La hora correcta: sin NTP los registros no se pueden comparar

Volvamos a la línea del miércoles. Rodrigo la encuentra porque está a las 00:14:03, justo antes de que el `AGR-SUR-1` deje de responder a las 00:14:10. Ahora imagina que el reloj de `CORE-1` estuviera atrasado tres minutos. La línea diría 00:11:03, y la ventana de búsqueda de Rodrigo no la encontraría. O peor: imagina que mira dos equipos con relojes distintos y concluye que el síntoma ocurrió **antes** que la causa. Con relojes desparejos, el orden de los hechos es mentira.

Por eso todo equipo de una red de operador pone su reloj en hora con **NTP** (*Network Time Protocol*, protocolo de tiempo de red), definido en su versión 4 en la [RFC 5905](https://www.rfc-editor.org/rfc/rfc5905). Funciona así:

- Hay servidores de hora organizados en **estratos** (*strata*). El estrato 0 son los relojes de referencia (relojes atómicos, receptores de GPS); el estrato 1, los servidores conectados directamente a ellos; el estrato 2, los que se sincronizan con los de estrato 1, y así.
- El cliente le pregunta la hora a un servidor y anota cuatro momentos: cuándo salió su pregunta (T1), cuándo la recibió el servidor (T2), cuándo respondió el servidor (T3) y cuándo llegó la respuesta (T4). Con esos cuatro números calcula cuánto tardó el viaje y cuánto está corrido su reloj, suponiendo que la ida y la vuelta tardan lo mismo.
- No corrige de golpe: acelera o frena su reloj de a poco hasta alcanzar la hora correcta, para que el tiempo nunca salte hacia atrás.

En la práctica, NTP deja los relojes de una red bien armada a pocos milisegundos entre sí, más que suficiente para ordenar registros. Los operadores suelen tener sus propios servidores NTP en el centro de datos, sincronizados con varias fuentes externas, y todos los equipos les preguntan a ellos. Para las redes móviles, que necesitan precisión de microsegundos, existe otro protocolo, PTP, que aquí no hace falta.

Dos reglas completan el cuadro. **Todos los registros con huso horario**: lo más seguro es que la plataforma guarde todo en **UTC** (*Coordinated Universal Time*, tiempo universal coordinado) y lo muestre en la hora local. Y **el NMS vigila la hora**: un equipo cuyo reloj se desvía más de un umbral, o que perdió contacto con su servidor NTP, merece una alarma, porque todo lo que escriba desde entonces será difícil de usar.

*Diagrama: **NTP: cuatro marcas de tiempo.** Dos participantes: el router `CORE-1` como cliente y el servidor NTP del centro de datos; el tiempo corre hacia abajo. ① El cliente pregunta y anota T1 con su propio reloj. ② El servidor anota T2 al recibir y T3 al responder. ③ El cliente anota T4 al recibir la respuesta. Abajo, las dos cuentas: el viaje, (T4 − T1) − (T3 − T2), y el desvío del reloj, la mitad de [(T2 − T1) + (T3 − T4)]. Al costado, un ejemplo con números en milisegundos: viaje de 4 ms y reloj adelantado 120 ms, que el cliente corrige de a poco. En la parte inferior, dos líneas de registro de equipos con relojes desparejos, ordenadas al revés: el síntoma aparece antes que la causa.* ([ver el diagrama](https://aaramirez.github.io/nms/04-syslog-y-eventos.html#04-diagrama-4))

### Práctica (en la terminal): ¿Qué tan bien está tu reloj?

Vas a comparar el reloj de tu computadora con los servidores públicos de **pool.ntp.org**, un proyecto de voluntarios que ofrece hora gratis a todo el mundo. Solo se pregunta la hora: no se cambia nada en tu computadora.

```
# Windows
w32tm /query /status
w32tm /stripchart /computer:pool.ntp.org /samples:5 /dataonly

# macOS
sntp pool.ntp.org

# Linux
timedatectl
```

1. En Windows, el primer comando dice de dónde toma la hora tu computadora (`Origen`) y su estrato. El segundo pregunta cinco veces y muestra el desvío de tu reloj en segundos.
2. En macOS, `sntp` muestra el desvío (el número con `+` o `−`) y el margen de error.
3. En Linux, busca la línea `System clock synchronized`: dice si tu reloj se está sincronizando por NTP.
4. Anota el desvío y repite dentro de unos minutos.

**Qué observar:** el desvío suele ser de milisegundos o de pocas décimas de segundo; si es de varios segundos, tu computadora no está sincronizando. Las cinco muestras de Windows no dan exactamente lo mismo, porque cada viaje por Internet tarda distinto y NTP supone que la ida y la vuelta tardan igual. En una red de gestión, con servidores NTP propios y cercanos, ese desvío baja a pocos milisegundos. Para ordenar registros alcanza de sobra; con relojes corridos varios minutos, como los de un equipo sin NTP, una investigación como la del miércoles se vuelve imposible.

## Los registros de seguridad y el SIEM son otro uso del mismo dato

Entre las líneas de syslog hay muchas que no hablan de fallas sino de **personas**: «el usuario `admin` entró desde 10.10.200.15», «falló la contraseña tres veces», «se cambió la configuración de la interfaz 3». Para el NOC son útiles: un cambio de configuración cinco minutos antes de una caída es el primer sospechoso. Pero para el área de seguridad son la materia prima de su trabajo.

Ese trabajo se hace con un **SIEM** (*Security Information and Event Management*, gestión de información y eventos de seguridad): una plataforma que junta registros de toda la empresa, no solo de la red (servidores, cortafuegos, aplicaciones, accesos de empleados), y busca en ellos señales de ataque. Sus reglas se parecen a las del NOC, pero sus preguntas son otras: «¿alguien está probando contraseñas?», «¿un usuario entró a un equipo a una hora rara, desde un lugar raro?», «¿se borraron registros?». Ejemplos del mercado son **Wazuh**, de código abierto, y las versiones de seguridad de Elastic o de otras plataformas comerciales.

La regla práctica es simple: **el mismo dato, dos destinos**. La plataforma de registros del NOC reenvía una copia de las líneas de acceso y de cambios al SIEM, y el SIEM es de seguridad, con su propio equipo, sus propias reglas y su propia retención. El NOC no investiga ataques, y seguridad no diagnostica fibras cortadas. El curso general lo trata en su [capítulo 32, Seguridad en un telco](https://aaramirez.github.io/telco/32-seguridad-en-un-telco.html).

> **En la práctica.** Cuando investigues una falla en los registros, empieza por la hora del primer síntoma que dio el NMS y busca hacia atrás, no hacia adelante: lo que pasó después son consecuencias. Busca primero en los vecinos del equipo afectado, porque un equipo aislado no puede contar lo que le pasó. Y desconfía de una línea que parece causa pero está fuera de orden por segundos o minutos: antes de sacar conclusiones, revisa que los relojes de esos equipos estén sincronizados.

> **Un caso real.** Un operador FTTH de la región sufrió una caída intermitente de un router de agregación durante una semana: se reiniciaba de madrugada, siempre a horas distintas. Los registros del propio router no explicaban nada, porque el reinicio borraba su memoria, y la plataforma central tampoco tenía nada útil: el router mandaba sus líneas por UDP, y en el instante previo al reinicio el procesador estaba tan cargado que las últimas se perdían. La pista apareció al comparar con los registros de los vecinos y con los de la energía de la central: cada reinicio coincidía, al segundo, con una conmutación del sistema de respaldo. Pero solo después de corregir el reloj del sistema de energía, que estaba atrasado once minutos y sin NTP. El arreglo fue doble: cambiar el transporte de los routers críticos a TCP y sumar todos los equipos de energía al servidor NTP.

Lo que te llevas de este capítulo: **un registro sirve cuando está centralizado, con la hora correcta y con reglas que lo conviertan en aviso.** Suelto en cada equipo, se pierde con el primer reinicio; con relojes desparejos, cuenta la historia en desorden; y sin reglas, es un pajar donde nadie busca hasta que es tarde.

### Pruébate

- **¿Qué dos datos junta la prioridad de una línea de syslog y cómo se calcula?**
  Respuesta: La facilidad (qué parte del sistema escribe) y la severidad (qué tan grave es): prioridad = facilidad × 8 + severidad. Por ejemplo, `<187>` es `local7` (23) con severidad 3, error.
- **¿Por qué la línea que explica el corte del miércoles la escriben `CORE-1` y `CORE-2`, y no el `AGR-SUR-1`?**
  Respuesta: Porque la central Sur quedó aislada: sus equipos siguen escribiendo, pero sus líneas ya no llegan al colector. El vecino del otro lado de la fibra sí puede contar lo que vio.
- **¿Cuáles son las cuatro partes de una regla que convierte mensajes en un evento?**
  Respuesta: El patrón (qué mensajes), la agrupación (de quién se cuentan), la ventana (en cuánto tiempo) y el umbral (cuántos hacen falta).
- **¿Por qué una ONT con pérdida de señal no merece un evento, y veinte del mismo puerto PON en un minuto sí?**
  Respuesta: Una sola suele ser un cliente que apagó su equipo. Veinte del mismo puerto a la vez apuntan a algo compartido, como una fibra cortada antes del splitter.
- **¿Qué pasa con una investigación si dos equipos tienen los relojes corridos varios minutos?**
  Respuesta: Los registros quedan en desorden: una búsqueda por hora no encuentra la causa, o el síntoma parece anterior a la causa. Por eso todo equipo se sincroniza por NTP.
- **¿Qué es un SIEM y por qué recibe una copia de los registros de la red?**
  Respuesta: Es la plataforma de seguridad que junta registros de toda la empresa para detectar ataques. Recibe las líneas de acceso y de cambios de los equipos, el mismo dato que el NOC usa para otra cosa.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una expresión regular y cómo se escribe una que saque el número de ONT de un mensaje como «ONT 0/3/2/14 LOS»?
   Pista: busca «expresiones regulares grupos de captura» y prueba en regex101.com.
2. ¿Qué es la facilidad `auth` de syslog y por qué los sistemas Linux separan los registros de acceso de los demás?
   Pista: busca «syslog facility auth authpriv».
3. ¿Qué es PTP (IEEE 1588) y por qué las redes móviles necesitan una precisión de hora mucho mayor que la de NTP?
   Pista: busca «Precision Time Protocol 5G sincronización de fase».
4. ¿Qué es un índice invertido y por qué permite buscar una palabra entre miles de millones de líneas en segundos?
   Pista: busca «inverted index search engine».
5. ¿Qué exige la ley de protección de datos de tu país sobre cuánto tiempo se pueden guardar registros que identifican a personas?
   Pista: busca el nombre de la ley de datos personales de tu país y «plazo de conservación».

### Para saber más

- [RFC 5424: el protocolo syslog (inglés)](https://www.rfc-editor.org/rfc/rfc5424) · norma
- [RFC 5905: NTP versión 4 (inglés)](https://www.rfc-editor.org/rfc/rfc5905) · norma
- [Documentación de Graylog (inglés)](https://go2docs.graylog.org/current/home.htm) · herramienta
- [El proyecto pool.ntp.org](https://www.ntppool.org/es/) · herramienta
- [Gestión de red, capítulo 27 de Cómo funciona un telco](https://aaramirez.github.io/telco/27-gestion-de-red.html) · lectura
