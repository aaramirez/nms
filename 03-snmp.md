---
titulo: "SNMP a fondo: preguntar, contar y recibir avisos"
curso: "NMS: la gestión de red"
posicion: "Capítulo 03 de 13"
url: https://aaramirez.github.io/nms/03-snmp.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# SNMP a fondo: preguntar, contar y recibir avisos

*Casi todo lo que un NMS sabe de un equipo lo sabe porque se lo preguntó por SNMP, o porque el equipo se lo avisó por SNMP. Este capítulo abre el protocolo: el árbol donde vive cada dato, los contadores y su trampa, las consultas, los avisos, las versiones y lo que cuesta preguntar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/nms/03-snmp.html.

Lunes, 21:40. En el capítulo 1 viste cómo el enlace de subida de la `OLT-NORTE-3` hacia el `AGR-NORTE-1` llegaba al 96 % y la pantalla de Daniela se ponía naranja. El número que disparó todo, 9,6 **Gbps** (*gigabits per second*, gigabits por segundo), no lo mandó la OLT. La OLT no sabe cuánto tráfico tiene: solo sabe cuántos bytes pasaron por su puerto desde que se encendió. Alguien tuvo que preguntarle ese número dos veces, restar y dividir.

Ese alguien habló **SNMP** (*Simple Network Management Protocol*, protocolo simple de gestión de red). Es el protocolo más viejo y más usado para vigilar equipos: nació a fines de los años ochenta y hoy lo hablan routers, switches, OLT, servidores, impresoras y hasta los rectificadores de energía de una central. El curso general lo presentó en su [capítulo 27, Gestión de red](https://aaramirez.github.io/telco/27-gestion-de-red.html): el gestor, el agente, la MIB y las operaciones básicas, con una primera consulta a un agente público. Aquí lo abrimos por dentro, con lo que hace falta para leer una consulta, entender un número raro en un gráfico o discutir con un fabricante por qué su equipo no contesta.

## Gestor, agente y MIB: el inspector con su formulario

> **Imagínalo así.** Imagina un inspector que visita fábricas. Lleva un formulario impreso, igual para todas: «nombre de la fábrica», «cantidad de máquinas», «horas trabajadas desde la última visita». En cada fábrica hay un encargado que conoce las respuestas y las anota cuando el inspector pregunta. El formulario es el mismo en todo el país, así que el inspector puede comparar fábricas distintas. Y si algo grave pasa entre visita y visita, el encargado no espera: llama por teléfono a la oficina del inspector.

SNMP tiene exactamente esas tres piezas:

- El **gestor** (*manager*) es el inspector: el programa que pregunta. En Fibra Ejemplo vive en los colectores del NMS, en el centro de datos.
- El **agente** (*agent*) es el encargado: un programa pequeño dentro de cada equipo que contesta las preguntas y avisa cuando algo grave pasa.
- La **MIB** (*Management Information Base*, base de información de gestión) es el formulario: la lista de todo lo que el agente sabe contestar, con el nombre de cada dato, su tipo y si se puede leer o también cambiar.

Gestor y agente se hablan con mensajes cortos sobre **UDP** (*User Datagram Protocol*, protocolo de datagramas de usuario), que manda cada mensaje sin abrir una conexión y sin confirmar la entrega. El agente escucha las preguntas en el **puerto** 161; el gestor escucha los avisos en el 162. Que UDP no confirme fue una decisión a propósito: cuando la red está fallando, que es justo cuando más se necesita vigilarla, un mensaje suelto tiene más chances de pasar que una conversación que necesita varios intercambios. El precio es que una pregunta o una respuesta se puede perder, y el gestor tiene que reintentar.

En Fibra Ejemplo, todas esas preguntas viajan por la red de gestión, separada de la de los clientes, con direcciones `10.10.0.0/16`. Así, un enlace de clientes saturado como el del lunes no impide que el NMS siga preguntando.

*Diagrama: **Gestor, agente y MIB.** A la izquierda, en el centro de datos, el gestor: un colector del NMS. A la derecha, en la central Norte, la `OLT-NORTE-3` con su agente SNMP y, dentro del agente, la MIB como un formulario con renglones: nombre, tiempo encendido, contadores de cada puerto, potencia de cada ONT. Entre los dos, la red de gestión. Las preguntas van del gestor al puerto UDP 161 del agente y sus respuestas vuelven; los avisos salen del agente hacia el puerto UDP 162 del gestor, sin que nadie pregunte. Abajo, una nota: el agente lee sus datos del propio equipo en el momento de contestar.* ([ver el diagrama](https://aaramirez.github.io/nms/03-snmp.html#03-diagrama-1))

## El árbol de identificadores (OID) y cómo se lee

Cada renglón del formulario tiene un número único llamado **OID** (*Object Identifier*, identificador de objeto). Los OID forman un árbol que es uno solo para todo el mundo, administrado como las direcciones postales: cada organización recibe una rama y reparte sus propias sub-ramas sin pedirle permiso a nadie.

Lee de izquierda a derecha el OID del contador de bytes que salen por un puerto, `1.3.6.1.2.1.31.1.1.1.10.1`:

| Número | Nombre | Qué es |
|---|---|---|
| `1` | `iso` | la organización internacional de normas |
| `3` | `org` | organizaciones reconocidas |
| `6` | `dod` | el Departamento de Defensa de EE. UU., donde nació Internet |
| `1` | `internet` | la rama de Internet |
| `2` | `mgmt` | gestión: lo que definen las normas |
| `1` | `mib-2` | la MIB estándar |
| `31` | `ifMIB` | el módulo de interfaces ampliado |
| `1.1.1` | `ifXTable` → `ifXEntry` | la tabla de interfaces y una fila genérica |
| `10` | `ifHCOutOctets` | la **columna**: bytes que salieron, en 64 bits |
| `1` | — | el **índice**: la interfaz número 1 |

Las dos últimas partes son la clave para leer cualquier tabla. Todo lo que va antes del índice nombra **qué dato** (la columna); el índice dice **de cuál fila**. En la tabla de interfaces, el índice es el **ifIndex**, un número que el equipo le asigna a cada interfaz. En la `OLT-NORTE-3`, el 1 es el primer enlace de subida; otra OLT puede numerar distinto, y por eso el NMS siempre lee primero el nombre de cada índice antes de usarlo.

Cuando el dato no está en una tabla sino que es único, como el nombre del equipo, el índice es un `0`: `sysName.0`, que es `1.3.6.1.2.1.1.5.0`.

La otra rama importante es `1.3.6.1.4.1`, `enterprises`: debajo de ella, cada fabricante tiene su número, el **PEN** (*Private Enterprise Number*, número privado de empresa, capítulo 2), y define ahí todo lo que es solo suyo. En este curso usamos el 32473, el número reservado para ejemplos.

*Diagrama: **El árbol de OID, de la raíz al contador.** Arriba, la raíz y el camino común `iso.org.dod.internet` (`1.3.6.1`). De ahí salen dos ramas. A la izquierda, `mgmt.mib-2` (`1.3.6.1.2.1`), lo estándar: `system` con el nombre y el tiempo encendido, `interfaces` con la tabla clásica, e `ifMIB` con la tabla ampliada, abierta como una planilla de filas (una por interfaz) y columnas (nombre, bytes que entran, bytes que salen, velocidad). La celda de `ifHCOutOctets` del enlace de subida está resaltada con su OID completo. A la derecha, `private.enterprises` (`1.3.6.1.4.1`), con la rama de ejemplo 32473 de la marca A: temperatura de las tarjetas y potencia de cada ONT. Una nota dice: columna + índice = un dato.* ([ver el diagrama](https://aaramirez.github.io/nms/03-snmp.html#03-diagrama-2))

Con el árbol en la cabeza, recorre el de una OLT simulada.

> **Laboratorio interactivo: Navegador de MIB**
>
> Despliega las ramas del árbol de la `OLT-NORTE-3` y haz clic en una columna para copiar su OID a la consola. Prueba GET, GETNEXT y el recorrido completo (walk), y mira cuántas preguntas cuesta cada uno. Misión: encuentra el contador de bytes que **salen** por el primer enlace de subida y pídelo con un GET. Pista: un GET sobre una columna sin índice no trae nada.
>
> Se usa en la página: https://aaramirez.github.io/nms/03-snmp.html#03-lab-1

## Contadores y medidores, y el desborde de los contadores de 32 bits

Cada dato de la MIB tiene un **tipo** (*syntax*), y el tipo dice cómo interpretarlo. Los que más aparecen en un NOC son estos:

| Tipo | Qué es | Ejemplo |
|---|---|---|
| `Counter32` y `Counter64` | Un **contador** (*counter*): solo sube, y al llegar al máximo vuelve a cero | bytes que entraron por un puerto |
| `Gauge32` | Un **medidor** (*gauge*): sube y baja, como un termómetro | ancho de banda configurado, ONT conectadas |
| `TimeTicks` | Tiempo en centésimas de segundo | `sysUpTime`, el tiempo encendido |
| `INTEGER` | Un número entero; a veces una lista de estados | `ifOperStatus`: 1 = arriba, 2 = abajo |
| `OCTET STRING` | Texto o bytes | el nombre o la descripción |
| `OBJECT IDENTIFIER` | Otro OID | `sysObjectID`, el modelo |

La diferencia entre contador y medidor es la que más errores causa. Un medidor se lee y se usa tal cual: la temperatura es 41 °C. Un contador leído una sola vez no dice nada útil: que por un puerto hayan salido 482 billones de bytes desde que se encendió el equipo no dice si hoy está lleno o vacío. Lo que importa es **cuánto creció entre dos lecturas**:

**tráfico (bits por segundo) = (lectura 2 − lectura 1) × 8 ÷ segundos entre lecturas**

Es el cálculo del lunes: entre las 21:35 y las 21:40 el contador del enlace creció 360.000 millones de bytes; por 8 son 2,88 billones de bits, divididos por 300 segundos, 9,6 Gbps.

### El desborde: el cuentakilómetros que vuelve a cero

Un contador no puede crecer para siempre: tiene un número fijo de bits. Un `Counter32` llega como máximo a 4.294.967.295 (2³² − 1) y en el siguiente byte vuelve a 0, como el cuentakilómetros de un auto viejo que pasa de 99.999 a 00.000. A eso se le llama **desborde** o **vuelta** (*wrap*).

Si el contador volvió a cero **una vez** entre dos lecturas, la segunda lectura es menor que la primera, y el NMS lo nota y corrige sumando 2³². Pero si dio **dos vueltas o más**, no hay forma de saberlo: la resta da un número razonable y completamente equivocado. ¿Cuánto tarda en dar la vuelta? Depende de la velocidad:

- A 10 **Mbps** (*megabits per second*, megabits por segundo), casi una hora: lecturas cada cinco minutos, sin problema.
- A 1 Gbps lleno, unos 34 segundos: con lecturas cada cinco minutos, el contador da unas nueve vueltas entre lectura y lectura.
- A 10 Gbps lleno, como el enlace del lunes, unos **3,4 segundos**.

Por eso existen los contadores de 64 bits, los que llevan **HC** (*High Capacity*, alta capacidad) en el nombre: `ifHCInOctets` y `ifHCOutOctets`. Un `Counter64` en un enlace de 10 Gbps lleno tarda unos 470 años en dar la vuelta. La norma de la MIB de interfaces, la [RFC 2863](https://www.rfc-editor.org/rfc/rfc2863), obliga a tener contadores de bytes de 64 bits en toda interfaz de más de 20 Mbps, y también de paquetes a partir de 650 Mbps. Los contadores de 32 bits siguen existiendo por compatibilidad, y un NMS mal configurado que los use en un enlace rápido dibuja gráficos que parecen razonables y mienten.

Hay otra forma en que un contador vuelve a cero: **cuando el equipo se reinicia**. Si la segunda lectura es menor que la primera y además el `sysUpTime` también bajó, no fue una vuelta: el equipo se reinició, y esa medida se descarta.

> **Laboratorio interactivo: De contador a tráfico**
>
> Mueve el tráfico real del enlace, el intervalo entre lecturas y el tipo de contador. El gráfico muestra cómo crece el contador y dónde caen las dos lecturas; abajo, la cuenta que hace el NMS. Con 32 bits, sube el tráfico hasta que el contador dé más de una vuelta entre lecturas y mira cómo el NMS calcula un tráfico falso sin darse cuenta.
>
> Se usa en la página: https://aaramirez.github.io/nms/03-snmp.html#03-lab-2

## Consultar: GET, GETNEXT, GETBULK y el recorrido completo (walk)

SNMP tiene pocas operaciones de consulta, y cada mensaje lleva una o varias **variables** (*variable bindings*): pares de OID y valor. En la pregunta, el valor va vacío; en la respuesta, lleno.

- **GET**: «dame el valor de este OID exacto». Hay que conocer el OID completo, con su índice. Si no existe, el agente responde `noSuchObject` (esa columna no existe en este equipo) o `noSuchInstance` (la columna existe, pero esa fila no).
- **GETNEXT**: «dame el **siguiente** OID que tengas después de este». Es la operación ingeniosa del protocolo: permite recorrer una tabla sin saber cuántas filas tiene ni cuáles son sus índices. Se pregunta por la columna sin índice, el agente devuelve la primera fila; se pregunta por esa, devuelve la segunda; y así.
- **GETBULK**: la versión 2 agregó «dame los siguientes **N** de una vez». Hace lo mismo que muchos GETNEXT seguidos en un solo intercambio. Su parámetro clave es la cantidad de repeticiones (*max-repetitions*).
- El **recorrido** (*walk*) no es una operación del protocolo, sino una costumbre de los programas: repetir GETNEXT o GETBULK hasta que la respuesta se sale de la rama pedida, o hasta que el agente dice `endOfMibView` (no tengo nada más).

La diferencia de costo es enorme. La `OLT-NORTE-3` tiene unas ochenta interfaces, entre puertos PON y enlaces. Recorrer cinco columnas de su tabla con GETNEXT son unas 400 idas y vueltas por la red; con GETBULK de 25 repeticiones, unas 16. Por eso los colectores modernos usan GETBULK siempre que el equipo lo acepta.

*Diagrama: **Tres formas de preguntar.** Dos participantes: el gestor y el agente de la `OLT-NORTE-3`; el tiempo corre hacia abajo. En el GET (① y ②), el gestor pide `sysName.0` y recibe `OLT-NORTE-3`. En el recorrido con GETNEXT (③ a ⑧), pide la columna `ifName` sin índice y recibe la fila 1 (`uplink-1`), pide la fila siguiente y recibe la 2 (`uplink-2`), y así hasta que la respuesta pertenece a otra columna y el recorrido termina. En el GETBULK (⑨ y ⑩), una sola pregunta con 25 repeticiones trae 25 filas de golpe. A la derecha, las idas y vueltas que cuesta cada forma: 1, una por fila, y una por cada 25 filas.* ([ver el diagrama](https://aaramirez.github.io/nms/03-snmp.html#03-diagrama-3))

### Cuando no hay respuesta

Como UDP no confirma, el gestor nunca sabe si su pregunta llegó. Espera un **tiempo de espera** (*timeout*), típicamente de uno a tres segundos, y si no hay respuesta, **reintenta** (*retries*) una o dos veces. Recién después de agotar los reintentos marca al equipo como «no responde». Esos números importan: un tiempo de espera muy corto marca como caídos a equipos lentos pero sanos; uno muy largo hace que la detección de un equipo caído tarde minutos. Y una credencial equivocada se ve igual que un equipo apagado: en las versiones 1 y 2c, el agente descarta en silencio una pregunta con la comunidad equivocada.

### Práctica (en la terminal): Recorre un agente SNMP simulado en tu computadora

Vas a correr **snmpsim**, un simulador de agentes SNMP de código abierto, en tu propia computadora, y a preguntarle con las herramientas de **Net-SNMP**, las más usadas para consultar por SNMP desde la terminal. Todo pasa dentro de tu computadora (la dirección `127.0.0.1`): no le preguntas nada a ningún equipo ajeno. Necesitas Python 3. En Windows, abre los comandos en **WSL** (*Windows Subsystem for Linux*, el Linux integrado de Windows) con Ubuntu. Usa una terminal para el simulador, que queda corriendo, y otra para las preguntas.

```
# Windows (en WSL, con Ubuntu)
sudo apt install snmp python3-venv
python3 -m venv ~/snmplab
~/snmplab/bin/pip install snmpsim pysmi
~/snmplab/bin/snmpsim-command-responder --agent-udpv4-endpoint=127.0.0.1:1161
snmpwalk -v2c -c public 127.0.0.1:1161 1.3.6.1.2.1.1
snmpget -v2c -c public 127.0.0.1:1161 1.3.6.1.2.1.1.3.0
snmpbulkwalk -v2c -c public -Cr25 127.0.0.1:1161 1.3.6.1.2.1.2.2.1
snmpget -v2c -c otra 127.0.0.1:1161 1.3.6.1.2.1.1.5.0

# macOS (con Homebrew)
brew install net-snmp
python3 -m venv ~/snmplab
~/snmplab/bin/pip install snmpsim pysmi
~/snmplab/bin/snmpsim-command-responder --agent-udpv4-endpoint=127.0.0.1:1161
snmpwalk -v2c -c public 127.0.0.1:1161 1.3.6.1.2.1.1
snmpget -v2c -c public 127.0.0.1:1161 1.3.6.1.2.1.1.3.0
snmpbulkwalk -v2c -c public -Cr25 127.0.0.1:1161 1.3.6.1.2.1.2.2.1
snmpget -v2c -c otra 127.0.0.1:1161 1.3.6.1.2.1.1.5.0

# Linux (Debian o Ubuntu)
sudo apt install snmp python3-venv
python3 -m venv ~/snmplab
~/snmplab/bin/pip install snmpsim pysmi
~/snmplab/bin/snmpsim-command-responder --agent-udpv4-endpoint=127.0.0.1:1161
snmpwalk -v2c -c public 127.0.0.1:1161 1.3.6.1.2.1.1
snmpget -v2c -c public 127.0.0.1:1161 1.3.6.1.2.1.1.3.0
snmpbulkwalk -v2c -c public -Cr25 127.0.0.1:1161 1.3.6.1.2.1.2.2.1
snmpget -v2c -c otra 127.0.0.1:1161 1.3.6.1.2.1.1.5.0
```

1. Lanza el simulador con el comando `snmpsim-command-responder` y espera a que diga `Listening at UDP/IPv4 endpoint 127.0.0.1:1161`. La primera vez tarda un rato: arma un índice de sus datos de ejemplo.
2. En la otra terminal, el `snmpwalk` recorre la rama `system`. Cuenta los datos y busca el tipo de cada uno: `STRING`, `OID`, `Timeticks`, `INTEGER`.
3. Ejecuta el `snmpget` del tiempo encendido dos veces, con unos segundos de diferencia, y resta.
4. El `snmpbulkwalk` recorre la tabla de interfaces con GETBULK de 25 repeticiones. Mira cómo los OID terminan en `.1`, `.2`: son los índices de las filas.
5. El último comando usa una comunidad equivocada. Mira cuánto tarda en rendirse.

**Qué observar:** la comunidad `public` es la que elige qué datos de ejemplo contesta el simulador: SNMP v2c no tiene usuarios, solo esa palabra, que viaja sin cifrar. El tiempo encendido es un `Timeticks`: la resta entre tus dos lecturas, dividida por 100, son los segundos que pasaron. En la tabla de interfaces cada columna se recorre entera antes de pasar a la siguiente, porque GETNEXT sigue el orden del árbol. Y con la comunidad equivocada no hay ningún mensaje de error: solo `Timeout: No Response`, después de los reintentos, exactamente lo que ve un NMS frente a una credencial mala o un equipo apagado. Al terminar, detén el simulador con Ctrl+C.

## Avisar sin que pregunten: TRAP e INFORM

Preguntar cada cinco minutos tiene un punto ciego: lo que pasa entre una pregunta y la siguiente. Para eso SNMP tiene avisos que el agente manda por su cuenta, al puerto 162 del gestor.

- **TRAP**: el agente avisa y se olvida. No espera respuesta, así que si el mensaje se pierde, nadie se entera.
- **INFORM**: el mismo aviso, pero el gestor **confirma** que lo recibió. Si la confirmación no llega, el agente lo repite unas cuantas veces.

Un aviso de la versión 2c lleva siempre dos variables al principio: el `sysUpTime` del equipo (para saber cuándo pasó) y el `snmpTrapOID`, el OID que dice **qué** pasó. Después vienen las variables que lo explican. Los avisos estándar más comunes son `coldStart` y `warmStart` (el equipo arrancó), `linkDown` y `linkUp` (un puerto se cayó o volvió; llevan el `ifIndex` del puerto) y `authenticationFailure` (alguien preguntó con una comunidad equivocada). Los fabricantes agregan los suyos.

Así llega el aviso del martes. A las 14:05, la ONT de la casa 1203 se queda sin energía y alcanza a mandar su **último aviso** (*dying gasp*, «último aliento») a su OLT por la fibra. La ONT no habla SNMP con el NMS: lo que hace la OLT es convertir ese aviso en un TRAP de su marca, con el puerto PON y el número de ONT, y mandarlo al NMS. Un segundo después, el NMS ya sabe que esa casa se quedó sin luz, sin esperar a la próxima ronda de preguntas. El capítulo 7 cuenta qué hace con él.

*Diagrama: **TRAP frente a INFORM.** Dos participantes: el agente de la `OLT-NORTE-3` y el gestor; el tiempo corre hacia abajo. Arriba, un TRAP `linkDown` (①) que se pierde en el camino: el agente no se entera y el gestor nunca lo recibe. En el medio, el mismo aviso como INFORM (②): también se pierde, pero el agente espera la confirmación, no la recibe y lo repite (③); esta vez llega y el gestor responde con la confirmación (④). Abajo, el TRAP del martes (⑤): la OLT avisa el último aliento de una ONT, con su puerto PON y su número. A la derecha, el costo: el TRAP es un solo mensaje; el INFORM, al menos dos, y el agente tiene que guardar cada aviso hasta que lo confirmen.* ([ver el diagrama](https://aaramirez.github.io/nms/03-snmp.html#03-diagrama-4))

¿Por qué no se usa siempre INFORM? Porque el agente tiene que guardar cada aviso hasta recibir la confirmación, y en una tormenta, con miles de avisos, eso le ocupa memoria y le agrega tráfico justo cuando la red está peor. En la práctica, muchos operadores usan TRAP y se cubren con el sondeo: si un TRAP se pierde, la próxima ronda de preguntas descubre igual que el puerto está caído. Avisos y sondeo se complementan; ninguno alcanza solo.

## Versiones 1, 2c y 3: de la comunidad en texto plano al usuario con cifrado

SNMP tiene tres versiones en uso, y la diferencia está casi toda en la seguridad:

|  | v1 | v2c | v3 |
|---|---|---|---|
| Año | 1990 ([RFC 1157](https://www.rfc-editor.org/rfc/rfc1157)) | 1996 ([RFC 1901](https://www.rfc-editor.org/rfc/rfc1901)) | 2002 ([RFC 3411](https://www.rfc-editor.org/rfc/rfc3411) a [3418](https://www.rfc-editor.org/rfc/rfc3418)) |
| Quién puede preguntar | quien sepa la comunidad | quien sepa la comunidad | un usuario con su clave |
| ¿Viaja cifrado? | no | no | puede (con privacidad) |
| Contadores de 64 bits y GETBULK | no | sí | sí |
| INFORM | no | sí | sí |

En v1 y v2c, la **comunidad** es una palabra que viaja **sin cifrar** dentro de cada mensaje. Cualquiera que vea pasar un mensaje la lee, y con ella puede preguntar todo lo que quiera, o cambiar valores si la comunidad tiene permiso de escritura. Las comunidades de fábrica más conocidas, `public` para leer y `private` para escribir, son lo primero que prueba un atacante.

SNMPv3 reemplaza la comunidad por el **modelo de seguridad basado en usuarios** (*User-based Security Model*, USM), con tres niveles:

- **noAuthNoPriv**: solo un nombre de usuario, sin clave. Casi no se usa.
- **authNoPriv**: cada mensaje va firmado con una clave (por ejemplo, con **SHA**, *Secure Hash Algorithm*, algoritmo de resumen seguro), así que nadie puede falsificarlo ni modificarlo, pero el contenido se ve.
- **authPriv**: firmado y además cifrado (por ejemplo, con **AES**, *Advanced Encryption Standard*, el estándar de cifrado avanzado). Es el recomendado.

A pesar de eso, v2c sigue muy extendido: es más simple, todos los equipos lo soportan y consume menos procesador. Las reglas mínimas cuando se usa son las de siempre: cambiar las comunidades de fábrica, aceptar preguntas solo desde las direcciones de los colectores, no habilitar escritura y dejar que viaje solo por la red de gestión, nunca por la de clientes.

## MIB estándar (IF-MIB) y MIB del fabricante

La MIB no es un archivo que viaja por la red: es un **documento** que describe el formulario, escrito en un lenguaje formal llamado **SMI** (*Structure of Management Information*, estructura de la información de gestión). El agente tiene los datos; el gestor necesita el documento para saber cómo se llama cada número y cómo interpretarlo. Así se define, algo resumida, la columna del contador del lunes en la IF-MIB ([RFC 2863](https://www.rfc-editor.org/rfc/rfc2863)):

```
ifHCOutOctets OBJECT-TYPE
    SYNTAX      Counter64
    MAX-ACCESS  read-only
    STATUS      current
    DESCRIPTION
        "The total number of octets transmitted out of the
        interface, including framing characters."
    ::= { ifXEntry 10 }
```

Se lee de arriba abajo: el nombre, el tipo (`Counter64`), el acceso (solo lectura), si está vigente, una explicación en palabras y, al final, dónde cuelga del árbol: la columna 10 de la fila genérica de `ifXTable`.

Las **MIB estándar** las publica el **IETF** (*Internet Engineering Task Force*, grupo de trabajo de ingeniería de Internet) como RFC, y son iguales para todas las marcas. Las que más usa un NMS de operador son:

- **SNMPv2-MIB**: el grupo `system` (nombre, descripción, tiempo encendido) y los avisos básicos.
- **IF-MIB**: la tabla de interfaces, con su estado y sus contadores.
- **ENTITY-MIB**: las piezas físicas, con sus números de serie (capítulo 2).
- **LLDP-MIB**: los vecinos (capítulo 2).
- **HOST-RESOURCES-MIB**: procesador, memoria y discos de servidores.

Las **MIB del fabricante** cuelgan de `enterprises` y traen lo que no está en ninguna norma. En el mundo de la fibra eso es mucho: la potencia que recibe cada ONT, su distancia, su estado de registro, la temperatura de cada módulo óptico. No hay una MIB estándar de GPON: la norma que define cómo la OLT gestiona a sus ONT, la UIT-T G.988 (**OMCI**, *ONU Management and Control Interface*, interfaz de gestión y control de la ONU), funciona entre la OLT y la ONT, no entre la OLT y el NMS. Así que cada marca publica su propia MIB, y el NMS necesita cargar la de cada marca y la de cada versión de software, porque a veces cambian. El curso [OLT: la cabecera de la red de fibra](https://aaramirez.github.io/olt/temario.html) cuenta qué vigila una OLT por dentro.

Cuando el NMS no tiene cargada la MIB de un equipo, igual puede preguntarle, pero ve solo números: `1.3.6.1.4.1.32473.1.2.2.1.4.1.1 = -2140` en lugar de «potencia recibida de la ONT 1 del puerto 1: −21,40 dBm». Cargar y mantener las MIB de cada marca es parte del trabajo silencioso de un equipo de monitoreo.

## El costo de preguntar: intervalos, carga del equipo y del colector

Preguntar no es gratis, ni para el equipo ni para el NMS.

**Para el equipo.** El agente SNMP corre en el procesador de control del equipo, el mismo que maneja el enrutamiento o el registro de las ONT. El tráfico de los clientes no pasa por ese procesador, pero las preguntas sí. Recorrer tablas enormes cada minuto puede ponerlo al límite, y los fabricantes publican cuántas consultas por segundo aguanta cada modelo. Por eso los agentes suelen darle a SNMP baja prioridad: ante una carga alta, contestan tarde, y un gestor con un tiempo de espera corto los marca como caídos sin que lo estén.

**Para el NMS.** Haz la cuenta de Fibra Ejemplo. Si el NMS lee de cada ONT, a través de su OLT, tres datos (estado, potencia recibida y potencia transmitida), con 100.000 ONT son 300.000 valores. Cada cinco minutos, eso es 1.000 valores por segundo solo de ONT, sin contar las interfaces de los 250 equipos. Con GETBULK de 50 valores por respuesta, unos 20 intercambios por segundo, todo el día. Y si se quisiera leer cada minuto, el número se multiplica por cinco.

De ahí salen las reglas con que se elige el **intervalo de sondeo** (*polling interval*):

- **Cinco minutos** es el estándar de hecho para tráfico e interfaces. Viene de las primeras herramientas de gráficos de tráfico de los años noventa y sigue siendo un buen equilibrio.
- **Uno o dos minutos** para lo crítico: enlaces de core, de agregación y las subidas de las OLT.
- **Quince minutos a una hora** para lo que cambia lento: inventario, versiones de software, temperatura de un rectificador.
- **Nunca más rápido de lo que la pregunta necesita.** Si un dato se mira en un gráfico diario, leerlo cada diez segundos solo gasta procesador y disco.

Cuando hace falta ver más fino que eso, por ejemplo los picos de veinte segundos que el promedio de cinco minutos esconde, el camino ya no es preguntar más seguido, sino que el equipo empuje los datos: la telemetría del capítulo 5.

> **En la práctica.** Cuando un gráfico muestra algo raro, primero desconfía del número, no de la red. Un pico imposible (un enlace de 10 Gbps que «pasó» 40 Gbps) suele ser un contador que volvió a cero por un reinicio, mal corregido. Un enlace rápido que muestra tráfico bajo y parejo puede estar leyendo un contador de 32 bits. Un hueco en el gráfico es un rato sin respuesta, no un tráfico cero. Y si un equipo «se cae» cada vez que hay mucha carga y vuelve solo, revisa el tiempo de espera del colector antes de mandar a un técnico.

> **Un caso real.** Un operador FTTH de la región incorporó un modelo nuevo de OLT y lo agregó al NMS con la plantilla de la OLT anterior, que leía la tabla de ONT completa cada minuto. Las OLT nuevas, con el doble de ONT por equipo, empezaron a contestar cada vez más lento. El colector, con un tiempo de espera de un segundo, las marcaba como caídas varias veces por noche, y el NOC recibía alarmas de equipos que estaban perfectamente. La solución fue doble: usar GETBULK con más repeticiones, para hacer menos preguntas, y separar los datos por velocidad: el estado de cada ONT cada cinco minutos y su potencia óptica cada quince. Las falsas caídas desaparecieron y el procesador de las OLT bajó a la mitad.

Lo que te llevas de este capítulo: **preguntar cada cierto tiempo y escuchar los avisos: SNMP combina las dos formas de enterarse.** El sondeo da los números y descubre al equipo que calló; los avisos llegan en el momento en que algo pasa. El árbol de OID hace que todos los equipos se pregunten igual, los contadores necesitan dos lecturas y 64 bits, y cada pregunta tiene un costo que se elige con cuidado.

### Pruébate

- **¿Qué hace cada una de las tres piezas de SNMP?**
  Respuesta: El gestor pregunta (vive en el NMS), el agente contesta y avisa (vive en cada equipo) y la MIB describe qué datos existen, cómo se llaman y de qué tipo son.
- **En el OID `1.3.6.1.2.1.31.1.1.1.10.1`, ¿qué parte dice qué dato es y qué parte dice de qué fila?**
  Respuesta: Todo hasta el 10 nombra la columna (`ifHCOutOctets`, bytes que salieron); el último 1 es el índice, la interfaz número 1.
- **¿Por qué un contador de 32 bits no sirve en un enlace de 10 Gbps leído cada cinco minutos?**
  Respuesta: Porque lleno da la vuelta en unos 3,4 segundos: entre dos lecturas da decenas de vueltas, y la resta da un número equivocado sin que el NMS pueda notarlo.
- **¿Qué diferencia hay entre GETNEXT y GETBULK?**
  Respuesta: GETNEXT trae el siguiente OID; GETBULK trae los siguientes N en un solo intercambio. Para recorrer una tabla grande, GETBULK ahorra muchas idas y vueltas.
- **¿Qué diferencia hay entre un TRAP y un INFORM?**
  Respuesta: El TRAP se manda y se olvida; el INFORM espera la confirmación del gestor y se repite si no llega.
- **¿Qué tiene SNMPv3 que no tienen v1 y v2c?**
  Respuesta: Usuarios con clave en lugar de una comunidad en texto plano, mensajes firmados y, en el nivel authPriv, cifrados.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es ASN.1 y qué son las reglas de codificación BER con que viajan los mensajes SNMP?
   Pista: busca «ASN.1 BER SNMP encoding».
2. ¿Qué es la VACM de SNMPv3 y cómo permite que un usuario vea solo algunas ramas del árbol?
   Pista: busca «View-based Access Control Model [RFC 3415](https://www.rfc-editor.org/rfc/rfc3415)».
3. ¿Qué significan los «engine ID» de SNMPv3 y por qué hay que conocerlos para recibir INFORM?
   Pista: busca «SNMPv3 engineID discovery».
4. ¿Qué fue MRTG y por qué el intervalo de cinco minutos se volvió un estándar de hecho?
   Pista: busca «MRTG Tobi Oetiker historia».
5. ¿Qué es un dBm y cómo se pasa de miliwatts a dBm?
   Pista: busca «dBm decibelios milivatio fórmula».

### Para saber más

- [RFC 3416: las operaciones de SNMP versión 2 (inglés)](https://www.rfc-editor.org/rfc/rfc3416) · norma
- [RFC 2863: la MIB de interfaces (inglés)](https://www.rfc-editor.org/rfc/rfc2863) · norma
- [RFC 3414: el modelo de seguridad de SNMPv3 (inglés)](https://www.rfc-editor.org/rfc/rfc3414) · norma
- [Documentación de snmpsim, el simulador de agentes (inglés)](https://docs.lextudio.com/snmpsim/) · herramienta
- [Gestión de red, capítulo 27 de Cómo funciona un telco](https://aaramirez.github.io/telco/27-gestion-de-red.html) · lectura
