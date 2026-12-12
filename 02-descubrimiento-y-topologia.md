---
titulo: "Descubrimiento y topología: el mapa que se dibuja solo"
curso: "NMS: la gestión de red"
posicion: "Capítulo 02 de 13"
url: https://aaramirez.github.io/nms/02-descubrimiento-y-topologia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Descubrimiento y topología: el mapa que se dibuja solo

*Antes de vigilar un equipo hay que saber que existe, qué es y con quién está conectado. Este capítulo muestra cómo el NMS recorre la red de gestión, identifica cada equipo, le pregunta por sus vecinos y arma el mapa de dependencias del que depende todo lo demás.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/nms/02-descubrimiento-y-topologia.html.

Miércoles, 00:14. Una retroexcavadora que trabaja de noche en una avenida corta el cable de fibra troncal que une la central Sur con el centro de datos de Fibra Ejemplo. Son las 00:14:03. En los dos minutos siguientes llegan al NMS más de 3.000 eventos: los dos routers del core avisan que se cayó su enlace hacia la central Sur, el router de agregación de la central Sur deja de responder, después sus seis OLT, después los dos BNG, y detrás de ellos miles de avisos de pérdida de sesión. En la pantalla de Daniela, la operadora del turno de noche, la lista de alarmas se llena más rápido de lo que puede leerla.

Lo que salva esa noche no es una herramienta mágica: es un mapa que el NMS armó semanas antes, sin que nadie lo dibujara a mano. En ese mapa dice que las seis OLT de la central Sur cuelgan del router de agregación, y que el router llega al centro de datos por dos enlaces, uno a `CORE-1` y otro a `CORE-2`, que viajan por el mismo cable. Con eso, el NMS puede decir algo mucho más útil que «3.000 problemas»: **«un problema, el cable troncal de la central Sur; todo lo demás son consecuencias»**.

Este capítulo cuenta cómo se arma ese mapa. Primero hay que **encontrar** los equipos; después, **saber qué es** cada uno; luego, **preguntarle a cada uno con quién está conectado**; y al final, convertir esas conexiones en una lista de **quién depende de quién**. El capítulo 7, el de la correlación, usa este mapa para reducir la tormenta del miércoles a una sola causa.

## Descubrir: barridos de direcciones, SNMP y credenciales

> **Imagínalo así.** Piensa en un censo. El censista no sabe quién vive en el barrio: recorre las calles casa por casa y toca cada timbre. Si alguien abre, anota que esa casa está habitada; si además lo dejan pasar, llena el formulario completo: cuántas personas, qué edades, en qué trabajan. Hay casas donde nadie abre aunque haya gente, y casas donde abren pero no quieren contestar. Y el censista lleva una credencial que lo autoriza a preguntar: sin ella, nadie le responde.

El **descubrimiento** (*discovery*) de un NMS hace ese mismo recorrido sobre la red de gestión. Tiene tres pasos.

**1. El barrido** (*sweep*). El NMS recibe una lista de rangos de direcciones donde puede haber equipos, por ejemplo la red de gestión de Fibra Ejemplo, `10.10.0.0/16`. La anotación `/16` dice cuántas direcciones abarca: 65.536 en este caso. Para no recorrerla entera de una vez, el operador la reparte en un bloque por central; en este capítulo, la central Norte usa el bloque `10.10.2.0/24`, de 256 direcciones. El NMS le manda a cada dirección un **ping** (un mensaje de eco de **ICMP**, *Internet Control Message Protocol*, protocolo de mensajes de control de Internet) y anota cuáles contestan. Es el «¿hay alguien?» del censista.

**2. La pregunta por SNMP.** A cada dirección que contestó, el NMS le hace una pregunta por **SNMP** (*Simple Network Management Protocol*, protocolo simple de gestión de red), el protocolo con que se vigila a casi todos los equipos de red (capítulo 3). Pide tres datos que todo equipo con SNMP tiene en el mismo lugar: su nombre, su descripción y su identificador de modelo. Si el equipo responde, ya no es «una dirección que contesta»: es un equipo con nombre y apellido.

**3. Las credenciales** (*credentials*). Un equipo no le contesta por SNMP a cualquiera. En la versión 2c del protocolo hace falta conocer la **comunidad** (*community*), una palabra que funciona como contraseña compartida; en la versión 3, un usuario con su clave. El NMS guarda una lista de credenciales y las prueba en orden con cada equipo nuevo hasta que una funciona, y desde entonces recuerda cuál es la de ese equipo. Si ninguna sirve, el equipo queda como «responde al ping, pero no se deja identificar».

*Diagrama: **El descubrimiento de un equipo, paso a paso.** Dos participantes: el motor de descubrimiento del NMS y una dirección del bloque de la central Norte, `10.10.2.13`; el tiempo corre hacia abajo. En el barrido (① y ②), un ping y su respuesta: hay alguien. En la identificación (③ a ⑥), el NMS pregunta por SNMP con la primera comunidad de su lista y no recibe nada (el equipo descarta las preguntas con una comunidad equivocada), espera, prueba con la segunda y recibe su nombre, su descripción y su identificador de modelo. En los vecinos (⑦ y ⑧) recorre la tabla de vecinos del equipo. Al final escribe el equipo en el inventario descubierto. A la derecha, cuánto cuesta cada fase: lo caro son las esperas por las credenciales equivocadas.* ([ver el diagrama](https://aaramirez.github.io/nms/02-descubrimiento-y-topologia.html#02-diagrama-1))

Dos detalles prácticos cambian mucho el resultado.

**El ping no es una prueba segura.** Muchos equipos, sobre todo los que dan servicio a clientes como un **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha), no contestan el ping por política de seguridad. Si el NMS solo pregunta por SNMP a los que contestan el ping, esos equipos quedan afuera del mapa. Por eso los NMS permiten configurar que se pruebe SNMP aunque el ping no responda, a cambio de un barrido más lento.

**El barrido no debe molestar.** Un NMS que manda miles de pruebas por segundo puede parecer un ataque a los ojos de un cortafuegos, o cargar a equipos con procesadores modestos. Los barridos se hacen a un ritmo limitado, de noche y solo sobre los rangos propios. Y nunca sobre redes ajenas: barrer direcciones que no son tuyas es justamente lo que hace un atacante para buscar víctimas.

Hay un segundo método que muchos NMS combinan con el barrido: el **descubrimiento por semillas** (*seed-based discovery*). Se le da al NMS un solo equipo conocido, por ejemplo el router `CORE-1`, y desde ahí sigue a los vecinos: le pregunta a `CORE-1` con quién está conectado, va a cada uno de esos vecinos, les pregunta lo mismo, y así hasta recorrer toda la red. Es como el censista que, en lugar de tocar todas las puertas, pregunta en cada casa «¿quiénes son sus vecinos?». Encuentra solo lo que está conectado, pero no pierde tiempo en direcciones vacías.

Prueba el barrido con la central Norte. Fíjate en lo que pasa con el BNG que no contesta el ping y con la comunidad equivocada.

> **Laboratorio interactivo: Barrido de red**
>
> Elige el rango, las credenciales que conoce el NMS y si prueba SNMP aunque el ping no responda. Aprieta «Descubrir» y mira cómo se recorren las 256 direcciones del bloque de la central Norte y cómo se arma el mapa con lo que se identificó. Abajo verás cuánto tardó y qué quedó sin identificar.
>
> Se usa en la página: https://aaramirez.github.io/nms/02-descubrimiento-y-topologia.html#02-lab-1

## Identificar el equipo: fabricante, modelo y rol

Cuando un equipo contesta por SNMP, el NMS le pide tres datos del grupo «sistema», que todo equipo con SNMP tiene en el mismo lugar del árbol de identificadores (el capítulo 3 explica cómo se lee ese árbol):

| Dato | Identificador (OID) | Ejemplo en la `OLT-NORTE-3` |
|---|---|---|
| `sysDescr`: la descripción libre del equipo | `1.3.6.1.2.1.1.1.0` | `Marca A GPON OLT, software 4.2.1` |
| `sysObjectID`: el identificador del modelo | `1.3.6.1.2.1.1.2.0` | `1.3.6.1.4.1.32473.1.1.16` |
| `sysName`: el nombre que le puso el operador | `1.3.6.1.2.1.1.5.0` | `OLT-NORTE-3` |

El más importante es el segundo. El **sysObjectID** es un número que el fabricante le da a cada modelo, y empieza siempre con el número del fabricante: todo lo que va debajo de `1.3.6.1.4.1` son ramas de empresas, y el número que sigue identifica a una en particular. Ese número es el **PEN** (*Private Enterprise Number*, número privado de empresa) y lo reparte la **IANA** (*Internet Assigned Numbers Authority*, autoridad de números asignados de Internet), que publica la lista completa. En el ejemplo usamos el 32473, que la IANA reservó justamente para documentación y ejemplos; los equipos reales llevan el de su fabricante.

Con el sysObjectID, el NMS busca en su catálogo qué es ese equipo y le aplica una **plantilla** (*template*): la lista de cosas que hay que vigilar en ese tipo de equipo, con sus umbrales. Una plantilla de OLT dice «vigila los puertos PON, la potencia óptica, la temperatura de las tarjetas y el enlace de subida». Una de router de agregación dice «vigila las interfaces, la memoria y los vecinos de enrutamiento». Por eso un equipo que el NMS no reconoce es un problema: queda vigilado con lo mínimo (si responde, cuánto tráfico pasa por sus puertos) y se pierde todo lo propio de su modelo.

Para un inventario más fino, el NMS recorre además la **ENTITY-MIB**, una tabla estándar donde el equipo describe sus piezas físicas: el chasis, cada tarjeta, cada fuente de energía y cada módulo óptico, con su modelo y su **número de serie** (*serial number*). Así el NMS sabe no solo que la `OLT-NORTE-3` existe, sino que tiene tal tarjeta en tal ranura.

### El rol: qué hace el equipo en la red

Que dos equipos sean del mismo modelo no quiere decir que cumplan el mismo papel. El **rol** (*role*) dice qué hace un equipo en la red: OLT, agregación, BNG, core, switch de gestión, energía. El NMS lo necesita para elegir umbrales (un enlace de core al 80 % preocupa más que el de un switch de oficina), para agrupar en los tableros y, sobre todo, para armar las dependencias del final del capítulo.

El rol rara vez lo informa el equipo. Sale de una regla, y la más usada es la **convención de nombres** (*naming convention*). En Fibra Ejemplo todo equipo se llama con su función, su central y un número, en mayúsculas: `OLT-NORTE-3`, `AGR-NORTE-1`, `BNG-NORTE-2`. Una regla de tres líneas en el NMS lee el nombre, lo parte por los guiones y deduce el rol y la central. Por eso los operadores son estrictos con los nombres: un técnico que nombra una OLT nueva `olt_norte_nueva` rompe sin querer su clasificación, sus umbrales y su lugar en el mapa.

### Práctica (en la terminal): Descubre e identifica un equipo, como un NMS

Vas a hacer los dos primeros pasos del descubrimiento: ver qué equipos conoce ya tu computadora en tu propia red, sin preguntarle a nadie, y después descubrir e identificar un servidor público que **permite** ser explorado: `scanme.nmap.org`, que el proyecto Nmap mantiene para eso. Necesitas **Nmap**, un programa libre para descubrir equipos, que se instala desde [su página de descarga](https://nmap.org/download.html). No apuntes Nmap a ninguna otra dirección: explorar equipos ajenos sin permiso no está permitido.

```
# Windows
arp -a
nmap -sn scanme.nmap.org
nmap -sV -p 22,80 scanme.nmap.org

# macOS
arp -a
nmap -sn scanme.nmap.org
nmap -sV -p 22,80 scanme.nmap.org

# Linux
ip neigh
nmap -sn scanme.nmap.org
nmap -sV -p 22,80 scanme.nmap.org
```

1. Mira la lista del primer comando. Cada línea es un equipo de tu red con el que tu computadora habló hace poco: su dirección IP y su dirección física (MAC). Busca la de tu router, que suele terminar en `.1`.
2. El segundo comando es el barrido: solo pregunta si el equipo está. Anota si dice `Host is up` y cuánto tardó.
3. El tercero es la identificación: pregunta qué programa atiende en los puertos 22 y 80 y qué versión es. Anota lo que dice la columna `VERSION`.

**Qué observar:** la lista de tu computadora no es un barrido: solo trae los equipos que hablaron hace poco, igual que un mapa que nadie actualiza. Los primeros seis caracteres de cada dirección MAC identifican al fabricante de la placa de red, otra pista que usan los NMS. El barrido de Nmap solo dice «hay alguien»; la identificación dice «es un servidor con tal programa y tal versión», que es lo que hace el NMS con el sysObjectID. Nmap identifica sin credenciales, mirando cómo responde cada servicio; un NMS, en cambio, pregunta por SNMP con credenciales, y por eso obtiene datos mucho más precisos.

## Los vecinos se presentan: LLDP y CDP

Saber qué equipos hay no alcanza. Para tener un mapa hacen falta los **enlaces**: qué puerto de qué equipo está conectado a qué puerto de cuál otro. Con 250 equipos, anotarlo a mano es imposible de mantener. La solución es que los propios equipos se presenten a sus vecinos.

> **Imagínalo así.** En un congreso, cada persona lleva una credencial colgada con su nombre y su empresa. Cuando dos se sientan juntas, cada una lee la credencial de la otra. Nadie lleva un registro central de quién se sentó con quién, pero si alguien recorre la sala y le pregunta a cada persona «¿quién está sentado a tu lado?», arma el plano completo de la sala.

El protocolo que hace de credencial es **LLDP** (*Link Layer Discovery Protocol*, protocolo de descubrimiento de la capa de enlace), definido en la norma **IEEE 802.1AB**. Funciona así:

- Cada equipo manda por **cada uno de sus puertos**, cada 30 segundos, una pequeña trama que dice quién es: su identificador de chasis, el nombre del puerto por el que sale, su nombre de sistema, qué tipo de equipo es (router, switch, puente) y su dirección de gestión.
- La trama va a una dirección especial que ningún switch reenvía. Por eso **solo la recibe el vecino directo**, el que está del otro lado del cable o de la fibra: LLDP habla de un salto, nunca de dos.
- El vecino guarda lo que recibió en su **tabla de vecinos**, con un tiempo de vida (*TTL*, *time to live*) que por omisión es de 120 segundos, cuatro veces el intervalo de envío. Si deja de recibir la trama, al vencer ese plazo borra al vecino.
- LLDP solo anuncia: nadie contesta ni confirma. Cada equipo habla y escucha por su cuenta.

Antes de LLDP, cada fabricante tenía su propio protocolo de vecinos. El más conocido es **CDP** (*Cisco Discovery Protocol*, protocolo de descubrimiento de Cisco), que hace lo mismo con un envío cada 60 segundos y un tiempo de vida de 180. Muchas redes tienen los dos encendidos, y los NMS saben leer ambos.

El NMS es el que recorre la sala. Le pide a cada equipo por SNMP su tabla de vecinos, que está en una parte estándar del árbol llamada **LLDP-MIB** (la tabla de vecinos remotos, `lldpRemTable`). Con las tablas de todos los equipos, junta las dos puntas de cada enlace: si la `OLT-NORTE-3` dice «por mi puerto de subida veo a `AGR-NORTE-1`, puerto 12» y el `AGR-NORTE-1` dice «por mi puerto 12 veo a `OLT-NORTE-3`», el enlace está confirmado por los dos lados.

*Diagrama: **LLDP: dos vecinos se presentan y el NMS lo anota.** Tres participantes: la `OLT-NORTE-3`, el `AGR-NORTE-1` y el NMS; el tiempo corre hacia abajo. En la presentación (① y ②), cada equipo manda por el enlace su trama LLDP con su nombre, el de su puerto y su tiempo de vida de 120 segundos, sin esperar respuesta; cada uno guarda al otro en su tabla de vecinos. Cada 30 segundos se repite. En la lectura (③ a ⑥), el NMS pide por SNMP la tabla de vecinos de cada equipo y recibe una fila de cada lado. Al final, el NMS dibuja el enlace en el mapa, confirmado por las dos puntas. A la derecha, las fases: la presentación ocurre todo el tiempo entre los equipos; la lectura, cuando el NMS redescubre.* ([ver el diagrama](https://aaramirez.github.io/nms/02-descubrimiento-y-topologia.html#02-diagrama-2))

LLDP tiene límites que conviene conocer. Solo ve equipos activos que lo tengan encendido: la planta pasiva de fibra, con sus splitters y sus cajas, no habla LLDP ni nada (el curso [GPON: la red óptica pasiva](https://aaramirez.github.io/gpon/temario.html) explica esa planta). Entre una OLT y sus ONT tampoco se usa LLDP: la OLT conoce a sus ONT por su propio protocolo de gestión, y el NMS las ve a través de ella. Y hay operadores que apagan LLDP en los puertos que dan hacia los clientes, para no contarle a nadie de afuera cómo es su red.

Cuando LLDP no está, el NMS tiene otras pistas: la tabla de direcciones físicas de cada switch (qué equipo se ve detrás de cada puerto), la tabla de direcciones de cada router y los vecinos de los protocolos de enrutamiento. Son pistas más indirectas, y el mapa que sale de ellas tiene más dudas.

### Práctica (en la terminal): Abre una trama LLDP real

Vas a mirar por dentro las tramas que intercambian dos equipos vecinos, en una captura de ejemplo que publica el proyecto **Wireshark**, un analizador de tráfico libre y gratuito. No capturas nada de ninguna red: solo abres un archivo.

1. Instala Wireshark desde [su página de descarga](https://www.wireshark.org/download.html).
2. Descarga la captura de ejemplo [lldp.detailed.pcap](https://wiki.wireshark.org/uploads/__moin_import__/attachments/SampleCaptures/lldp.detailed.pcap), de la [colección de capturas de ejemplo de Wireshark](https://wiki.wireshark.org/SampleCaptures), y ábrela con Wireshark.
3. Haz clic en la primera trama y, en el panel del medio, despliega *Link Layer Discovery Protocol*. Busca *Chassis Id*, *Port Id*, *Time To Live* y *System Name*.
4. Mira la columna *Time* de la lista: cada cuántos segundos llega una trama nueva.
5. Despliega la línea *Ethernet II* y anota la dirección de destino.

**Qué observar:** cada trama es una lista de campos, cada uno con su tipo, su largo y su valor, que en la norma se llaman **TLV** (*Type, Length, Value*: tipo, largo y valor). Los tres primeros (chasis, puerto y tiempo de vida) son obligatorios; el resto, como el nombre del sistema o la dirección de gestión, son opcionales y dependen del equipo. La dirección de destino es la especial que ningún switch reenvía. El tiempo de vida es varias veces mayor que el intervalo entre tramas, para que una trama perdida no borre al vecino.

## Topología física y lógica

Con los equipos identificados y los enlaces confirmados, el NMS tiene una **topología** (*topology*): el dibujo de qué está conectado con qué. Pero hay más de un dibujo posible, y confundirlos es una fuente clásica de malentendidos entre áreas.

La **topología física** es la de los cables y las fibras: qué puerto se enchufa en cuál. Es la que arma LLDP. En la central Norte, la `OLT-NORTE-3` tiene dos fibras de subida hacia el `AGR-NORTE-1`, que funcionan juntas como un solo enlace más grueso; el `AGR-NORTE-1` tiene una fibra hacia `CORE-1` y otra hacia `CORE-2`, y también fibras hacia `BNG-NORTE-1` y `BNG-NORTE-2`.

La **topología lógica** es la de los caminos por los que viaja algo: el tráfico de los clientes, las rutas, las redes virtuales. El tráfico de Internet de un cliente de la `OLT-NORTE-3` sale por su enlace de subida, cruza el `AGR-NORTE-1` sin detenerse, entra al `BNG-NORTE-1`, que lo reconoce y le aplica su plan, y recién ahí sigue hacia el core. Físicamente, el BNG está «al costado» del router de agregación; lógicamente, está «en el medio» del camino del cliente. Y el tráfico de gestión que usa el NMS hace otro camino: viaja por la red de gestión, sin pasar por el BNG.

*Diagrama: **La misma central, dibujada dos veces.** A la izquierda, la topología física de la central Norte: la `OLT-NORTE-3` unida por dos fibras al `AGR-NORTE-1`, este unido a `CORE-1`, a `CORE-2` y a los dos BNG; las dos fibras de la OLT forman un solo enlace lógico. A la derecha, la topología lógica de dos tráficos: en azul, el camino del cliente, que va de la OLT al agregador, entra al `BNG-NORTE-1` y recién después sigue al core; en rosado, el camino de la gestión, que va de la OLT al agregador y de ahí al centro de datos, donde está el NMS, sin pasar por el BNG. Los mismos equipos, dos caminos distintos.* ([ver el diagrama](https://aaramirez.github.io/nms/02-descubrimiento-y-topologia.html#02-diagrama-3))

Hay al menos tres vistas que un NOC usa a diario, y cada pregunta pide la suya:

- **Física** (capa 2): «¿qué fibra está cortada?». La usan campo e ingeniería de planta.
- **De enrutamiento** (capa 3): «¿por dónde llega el tráfico a tal destino?». La usa ingeniería de red.
- **De servicio**: «¿qué clientes y qué servicios pasan por este equipo?». La usan el NOC y atención. Ese modelo de servicio es del OSS, que sabe qué cliente está en qué puerto; el NMS lo consulta, como se ve en el capítulo 7.

Una cuarta vista, la **geográfica**, ubica todo sobre un mapa de la ciudad. Es la que necesita una cuadrilla para encontrar el corte de la retroexcavadora, y la que llevan los sistemas de planta del OSS ([capítulo 37 de «Cómo funciona un telco»](https://aaramirez.github.io/telco/37-la-planta-en-el-mapa.html)). El NMS suele mostrar sus equipos sobre un mapa, pero el trazado de cada fibra por cada calle no lo conoce.

## Dependencias padre e hijo: la base de la correlación

La topología dice qué está conectado. La **dependencia** (*dependency*) dice algo más fuerte: **qué deja de verse cuando otra cosa cae**. Y depende del lugar desde donde se mira, que es el NMS.

El NMS de Fibra Ejemplo vive en el centro de datos. Para preguntarle algo a la `OLT-NORTE-3`, su pregunta sale del centro de datos, cruza `CORE-1` (o `CORE-2`), llega al `AGR-NORTE-1` y de ahí a la OLT. Si el `AGR-NORTE-1` se apaga, la OLT puede seguir encendida y sana, pero **el NMS ya no la ve**. Entonces se dice que el `AGR-NORTE-1` es el **padre** (*parent*) de la OLT, y la OLT, su **hija** (*child*).

En el camino cuentan también los **enlaces**: entre el `AGR-NORTE-1` y la OLT hay una fibra, y si esa fibra se corta, el efecto para el NMS es el mismo que si se apagara el padre. Con las dependencias, el NMS distingue dos estados que a simple vista son iguales:

- **Caído** (*down*): el equipo no responde, pero todo lo que hay entre el NMS y él (sus padres y los enlaces que los unen) funciona. El problema está en el propio equipo.
- **Inalcanzable** (*unreachable*): el equipo no responde y algo de más arriba ya está caído: un padre, o el enlace hacia él, que el equipo del otro lado informa como caído. No se sabe nada del equipo; lo más probable es que esté bien y que la causa sea eso de arriba.

Esa diferencia es la que salva el miércoles. A las 00:14:03, `CORE-1` y `CORE-2` avisan en el mismo segundo que su enlace hacia el `AGR-SUR-1` se cayó por pérdida de señal. Con esos dos enlaces caídos, el `AGR-SUR-1` y todo lo que cuelga de él (las seis OLT, los dos BNG y el resto de los equipos de la central) quedan **inalcanzables, no caídos**: nada indica que les haya pasado algo a ellos. Y como el mapa sabe que los dos enlaces viajan por el mismo cable, lo que se llama un **grupo de riesgo compartido** (*Shared Risk Link Group*, SRLG), el NMS los junta en una sola causa: el cable. Abre **una** alarma raíz y anota las demás como consecuencias, sin despertar a nadie por cada una. Sin el mapa de dependencias, Daniela habría visto dos enlaces y una docena de equipos caídos, más miles de avisos de los clientes, todos con la misma gravedad.

*Diagrama: **El árbol de dependencias, visto desde el NMS.** Arriba, el NMS en el centro de datos; debajo, `CORE-1` y `CORE-2`, y de cada uno, un enlace hacia cada central. A la izquierda, la central Norte sana: el `AGR-NORTE-1` y, colgando de él, sus seis OLT y sus dos BNG, todos en verde. A la derecha, la central Sur el miércoles a las 00:14: sus dos enlaces, uno a cada core, viajan por el mismo cable, y una sola cruz roja sobre el cable los corta a los dos: esa es la causa. El `AGR-SUR-1`, sus seis OLT y sus dos BNG quedan en gris (inalcanzables), con una nota: una alarma raíz, la del cable, y el resto como consecuencias. Debajo de cada OLT, en tono más claro, sus puertos PON y sus ONT: el NMS no las ve una por una, sino a través de su OLT.* ([ver el diagrama](https://aaramirez.github.io/nms/02-descubrimiento-y-topologia.html#02-diagrama-4))

Tres detalles hacen que el árbol funcione en la vida real.

**La redundancia, y su trampa.** El `AGR-NORTE-1` tiene dos padres, `CORE-1` y `CORE-2`. Si cae uno, el NMS sigue viendo la central por el otro. Un equipo con dos padres solo queda inalcanzable si caen **los dos caminos**. Los NMS modelan eso con dependencias múltiples: «inalcanzable si todos los caminos hacia sus padres están caídos». La trampa es la del miércoles: dos enlaces que en el mapa parecen independientes pueden ir por el mismo cable, y una sola retroexcavadora los corta a la vez. Por eso el inventario del OSS registra qué enlaces comparten cable o canalización, y el NMS usa ese dato para no tratarlos como dos problemas.

**El orden de las preguntas.** Cuando muchos equipos dejan de responder a la vez, el NMS pregunta primero por los de arriba. Si el padre no responde, ni siquiera espera a los hijos: los marca como inalcanzables. Eso ahorra minutos en la noche del miércoles.

**Las dependencias que el mapa no ve.** Una OLT también depende de la energía de su central, y una caída de la energía apaga a todos los equipos a la vez. El árbol de la red no lo muestra: hay que agregar a mano que el sistema de energía de la central es padre de todo lo que hay en ella. Algo parecido pasa el viernes, cuando 340 ONT de la `OLT-LAGO-2` avisan a la vez: para saber si fue un apagón del barrio o un corte de fibra, el NMS necesita saber de qué puerto PON y de qué caja cuelga cada ONT, otra dependencia que LLDP no ve (capítulo 7).

Desconecta enlaces y mira qué pasa con el árbol.

> **Laboratorio interactivo: Vecinos**
>
> Haz clic en un enlace para cortarlo o reconectarlo, o en un equipo para apagarlo. Mira cómo cambia lo que el NMS puede alcanzar desde el centro de datos, quién queda caído y quién inalcanzable, y cuántas alarmas vería el NOC con dependencias y sin ellas. Prueba cortar uno solo de los dos enlaces de la central Norte hacia el core, después los dos, y después el cable de la central Sur.
>
> También puedes hacer clic (o Tab y Enter) sobre un enlace para cortarlo, o sobre un equipo para apagarlo. Se muestran tres de las seis OLT de cada central. Los dos enlaces de la central Sur van por el mismo cable (línea punteada): cortar uno corta el otro.
>
> Se usa en la página: https://aaramirez.github.io/nms/02-descubrimiento-y-topologia.html#02-lab-2

## Mantener vivo el mapa; el inventario oficial es del OSS

Un mapa descubierto una vez envejece rápido. Cada semana se instalan equipos, se cambian tarjetas, se mueven enlaces y se retiran equipos viejos. Un NMS mantiene su mapa vivo de tres maneras:

- **Redescubrimiento periódico.** Repite el barrido y la lectura de vecinos cada cierto tiempo, por ejemplo cada noche, y compara con lo que tenía.
- **Avisos de cambio.** Muchos equipos mandan un aviso cuando se reinician o cuando cambia un vecino; el NMS lo usa para redescubrir solo esa parte en el momento.
- **Altas desde el OSS.** Cuando el OSS da de alta un equipo nuevo, le avisa al NMS para que empiece a vigilarlo desde el primer día, sin esperar al barrido de la noche.

Aquí aparece una frontera importante. El NMS tiene un **inventario descubierto**: lo que la red dice que hay, hoy. El OSS tiene el **inventario oficial**: lo que el operador compró, instaló y asignó, incluidos la planta pasiva, la ubicación de cada equipo y qué cliente usa cada puerto. Son dos listas distintas, con dos dueños distintos, y **el inventario oficial es del OSS** (el curso [OSS: los sistemas que operan la red](https://aaramirez.github.io/oss/temario.html) lo explica a fondo). El NMS no lo reemplaza: lo alimenta y lo controla.

Al comparar las dos listas, cada diferencia cuenta una historia:

| Lo que pasa | Lo que puede significar |
|---|---|
| Está en la red y no en el OSS | Un equipo instalado sin registrar, o uno de prueba que alguien olvidó |
| Está en el OSS y no responde en la red | Un equipo apagado, retirado sin dar de baja o con credenciales equivocadas |
| Está en los dos, con datos distintos | Una tarjeta cambiada (otro número de serie), una versión de software nueva o un nombre mal escrito |

Esa comparación periódica se llama **reconciliación** (*reconciliation*). No la decide el NMS: el NMS detecta la diferencia y abre una tarea para que el área dueña del inventario la resuelva.

> **En la práctica.** Cuando una alarma dice «equipo inalcanzable», la primera pregunta útil no es «¿qué le pasó a este equipo?», sino «¿qué le pasó a su padre?». Mira el mapa, sube por el árbol hasta el primer equipo que sí responde, y el problema suele estar justo debajo. Y cuando algo del mapa no coincide con lo que ves en la central (un enlace que no figura, un equipo con un nombre raro), no lo corrijas en el NMS: avisa a quien lleva el inventario, porque el próximo redescubrimiento borraría tu arreglo.

> **Un caso real.** Un operador FTTH de la región migró una central completa a equipos nuevos durante un fin de semana. Los equipos nuevos llevaban los nombres de fábrica, porque el plan era renombrarlos «el lunes». Durante tres días el NMS los descubrió, pero no les pudo asignar rol ni central: quedaron vigilados con una plantilla genérica y fuera del árbol de dependencias. El martes cayó el router de agregación nuevo, y el NOC recibió decenas de alarmas sueltas de OLT sin ninguna relación entre sí. Tardaron casi una hora en ver que tenían una sola causa. Desde entonces, en ese operador ningún equipo entra a producción sin su nombre definitivo, y el NMS rechaza a los que no cumplen la convención.

Lo que te llevas de este capítulo: **sin topología no hay correlación: el mapa de dependencias es lo primero que se construye.** El barrido encuentra, SNMP identifica, LLDP conecta y las dependencias dicen qué deja de verse cuando algo cae. Todo lo que viene después, alarmas, correlación y tableros, se apoya en ese mapa.

### Pruébate

- **¿Cuáles son los tres pasos del descubrimiento?**
  Respuesta: El barrido de direcciones (¿hay alguien?), la pregunta por SNMP (¿quién eres?) y las credenciales que permiten que el equipo conteste.
- **¿Por qué un NMS puede dejar afuera del mapa a un BNG que funciona perfectamente?**
  Respuesta: Porque muchos BNG no contestan el ping por seguridad; si el NMS solo pregunta por SNMP a los que contestaron el ping, nunca le pregunta al BNG.
- **¿Para qué sirve el sysObjectID?**
  Respuesta: Identifica al fabricante (por su número privado de empresa) y al modelo. Con él el NMS elige la plantilla de lo que hay que vigilar en ese equipo.
- **¿Por qué una trama LLDP solo la recibe el vecino directo?**
  Respuesta: Porque va a una dirección especial que los switches no reenvían. LLDP siempre habla de un salto.
- **¿Qué diferencia hay entre un equipo caído y uno inalcanzable?**
  Respuesta: Caído: no responde y todo el camino hasta él (padres y enlaces) funciona, así que el problema es suyo. Inalcanzable: no responde y algo de más arriba ya está caído, así que no se sabe nada de él y la causa probable es eso de arriba.
- **¿Por qué el miércoles el NMS abre una sola alarma raíz aunque se caen dos enlaces?**
  Respuesta: Porque los dos enlaces de la central Sur viajan por el mismo cable (un grupo de riesgo compartido) y el NMS lo sabe: los junta en una sola causa, el cable, y el `AGR-SUR-1` y sus hijos quedan inalcanzables.
- **¿Quién es el dueño del inventario oficial y qué hace el NMS con él?**
  Respuesta: El OSS. El NMS aporta el inventario descubierto, compara las dos listas y avisa las diferencias para que el área dueña las resuelva.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué significa la notación `/16` o `/24` de una red y cómo se calcula cuántas direcciones abarca?
   Pista: busca «notación CIDR máscara de subred».
2. ¿Qué es ARP y qué guarda la tabla de direcciones físicas (FDB) de un switch?
   Pista: busca «ARP table» y «MAC address table forwarding database».
3. ¿Qué son OSPF e IS-IS, y por qué sus vecinos sirven para armar la topología de capa 3?
   Pista: busca «OSPF neighbor adjacency».
4. ¿Qué es una agregación de enlaces (LACP) y cómo hace que dos fibras funcionen como un solo enlace?
   Pista: busca «IEEE 802.3ad LACP».
5. ¿Qué es una CMDB en ITIL y en qué se parece y en qué se diferencia del inventario de un OSS?
   Pista: busca «configuration management database ITIL».

### Para saber más

- [Link Layer Discovery Protocol (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Link_Layer_Discovery_Protocol) · lectura
- [Números privados de empresa de la IANA (inglés)](https://www.iana.org/assignments/enterprise-numbers/) · referencia
- [RFC 6933: ENTITY-MIB versión 4 (inglés)](https://www.rfc-editor.org/rfc/rfc6933) · norma
- [Descubrimiento automático en LibreNMS (inglés)](https://docs.librenms.org/Extensions/Auto-Discovery/) · herramienta
- [Descubrimiento de red en Zabbix (inglés)](https://www.zabbix.com/documentation/current/en/manual/discovery/network_discovery) · herramienta
