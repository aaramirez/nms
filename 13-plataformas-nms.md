---
titulo: "Plataformas NMS: elegir, desplegar y automatizar"
curso: "NMS: la gestión de red"
posicion: "Capítulo 13 de 13"
url: https://aaramirez.github.io/nms/13-plataformas-nms.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Plataformas NMS: elegir, desplegar y automatizar

*Un NMS es software que hay que elegir, instalar, dimensionar, duplicar y vigilar como cualquier otro sistema crítico. Este capítulo cierra el curso con la plataforma: código abierto o comercial, colectores en cada central, cuántos datos entran por segundo, qué pasa si el propio NMS se cae y cómo se conecta con el resto de los sistemas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/nms/13-plataformas-nms.html.

Miércoles, 00:16. La correlación del NMS ya convirtió 3.214 eventos en una sola alarma: «central Sur aislada». Durante todo el curso dimos por hecho que esa pantalla estaba ahí. Pero la pantalla es un programa que corre en unos servidores del centro de datos, que guarda sus datos en un disco, que recibe esos 3.000 eventos por una red y que, como todo programa, se puede caer.

Ahora imagina dos variantes de esa noche. En la primera, la tormenta de eventos llena la cola del servidor del NMS y el programa se detiene a las 00:15. Nadie lo nota: la pantalla sigue mostrando el último dibujo, todo en verde. Daniela se entera del corte a las 00:45, cuando el centro de atención la llama porque los teléfonos no paran. En la segunda variante pasa lo mismo, pero a las 00:17 suena el teléfono de guardia de Daniela con un mensaje que no viene del NMS: «el NMS dejó de dar señales de vida». Pierde dos minutos, no treinta.

La diferencia entre las dos noches no está en el software que se eligió, sino en cómo se desplegó. Este capítulo trata de eso: cómo se elige una plataforma, cómo se reparte por la red, cuánto tiene que aguantar, quién la vigila a ella y cómo se conecta con el resto de los sistemas del operador. El [capítulo 29 de «Cómo funciona un telco»](https://aaramirez.github.io/telco/29-las-plataformas-de-gestion-en-la-practica.html) presenta las herramientas en una lectura corta; aquí se ven por dentro.

> **Imagínalo así.** Piensa en el sistema de alarmas de un edificio grande. Hay sensores en cada piso, una central en el sótano que los escucha y una empresa de seguridad que recibe los avisos. Si alguien corta el cable de la central, los sensores pueden seguir sonando, pero nadie se entera. Por eso las buenas centrales mandan cada pocos minutos una señal de «sigo viva» a la empresa de seguridad, y es la empresa la que se preocupa si esa señal deja de llegar. Y en cada piso hay una cajita que guarda lo que pasó, por si la conexión con el sótano se corta un rato.

## Código abierto o plataforma comercial

Las plataformas de monitoreo de red se reparten en dos familias, con muchas variantes en el medio.

El **código abierto** (*open source*) es software cuyo código se publica y que se puede usar sin pagar licencia, bajo las condiciones de su licencia. Cuatro ejemplos públicos muy usados:

- **Zabbix**: una plataforma completa, con colectores, base de datos relacional, motor de alarmas, tableros y notificaciones. Habla SNMP, recibe traps y tiene plantillas listas para equipos de muchas marcas. La empresa que lo desarrolla vende soporte y capacitación.
- **LibreNMS**: nacido para redes. Descubre equipos solo por SNMP y LLDP (capítulo 2), dibuja la topología y trae soporte para cientos de modelos de routers, switches y OLT.
- **Prometheus**: un sistema de métricas pensado para servidores y aplicaciones, cada vez más usado en redes. Guarda los datos en una **base de series de tiempo** (*time series database*), una base hecha para guardar números con su hora, y deja las alarmas a un componente aparte, Alertmanager.
- **Grafana**: no recolecta nada; dibuja tableros con los datos de otros (Prometheus, Zabbix, bases de datos). Es la vitrina de muchas de estas plataformas (capítulo 10).

Las **plataformas comerciales** se compran o se alquilan con una licencia que suele cobrarse por equipo, por métrica o por usuario. Ejemplos públicos del mercado son PRTG, SolarWinds y las plataformas de gestión de los grandes fabricantes de equipos de red. A cambio del precio traen soporte con plazos, modelos de equipos ya cargados y, muchas veces, funciones que el código abierto deja para armar: correlación avanzada, reportes listos, integración con el sistema de gestión del fabricante (el EMS del capítulo 1). Hay una tercera forma, el **software como servicio** (*Software as a Service*, SaaS): la plataforma corre en la nube del proveedor y se paga una cuota mensual.

|  | Código abierto | Comercial (instalado) | Software como servicio |
|---|---|---|---|
| Licencia | Sin costo, con las reglas de su licencia | Por equipo, métrica o usuario | Cuota mensual |
| Quién lo opera | El equipo propio | El equipo propio, con soporte del proveedor | El proveedor |
| Adaptación | Total, si hay gente que sepa | La que permita el producto | Poca |
| Dónde están los datos | En casa | En casa | En la nube del proveedor |
| Riesgo principal | Depender de pocas personas que lo saben mantener | Depender del proveedor y de su precio | Que la red de gestión tenga que salir a Internet |

No hay una respuesta correcta para todos. Muchos operadores medianos combinan: un NMS de código abierto para vigilar toda la red, el EMS de cada fabricante para el detalle, y Grafana para los tableros. Lo que sí es igual en todos los caminos es lo que sigue en este capítulo: hay que repartirlo, dimensionarlo, duplicarlo y vigilarlo.

## Arquitectura distribuida: colectores por región

Un NMS chico vive en un solo servidor: pregunta a todos los equipos, guarda, alarma y dibuja. Funciona hasta que la red crece o se reparte en varias ciudades. Ahí aparecen dos problemas. El primero es la **carga**: un solo servidor no alcanza para preguntarle a todo cada minuto. El segundo es la **distancia**: cada pregunta SNMP y cada respuesta cruzan la red troncal, y si la troncal se corta, el NMS se queda ciego justo donde más necesita ver.

La solución es separar el trabajo en dos capas. Los **colectores** (*collectors*, también *pollers* o *proxies*) son programas livianos que se instalan cerca de los equipos, por ejemplo uno en cada central. Cada uno pregunta a los equipos de su zona, recibe sus avisos, y manda los resultados, ya resumidos y comprimidos, al **servidor central**, que guarda, correlaciona, alarma y dibuja. Los nombres cambian: Zabbix los llama *proxies*, LibreNMS habla de *distributed pollers*, y en Prometheus se arma con un servidor en cada región que reenvía sus datos al central.

*Diagrama: **El NMS de Fibra Ejemplo, repartido.** A la derecha, el centro de datos con el servidor central del NMS (dos nodos), su base de datos y los tableros, junto a los routers `CORE-1` y `CORE-2`. A la izquierda, las ocho centrales, cada una con su router de agregación, sus OLT y un colector pequeño que les pregunta por la red de gestión `10.10.0.0/16`. Los colectores mandan sus datos al centro de datos por la misma red troncal que usan los clientes, en su propia VLAN de gestión. La central Sur está resaltada: el miércoles, su troncal se cortó y su colector quedó aislado, guardando datos. Afuera de todo, arriba, un monitoreo externo que solo escucha el latido del NMS.* ([ver el diagrama](https://aaramirez.github.io/nms/13-plataformas-nms.html#13-diagrama-1))

En Fibra Ejemplo hay un colector en cada una de las ocho centrales, una máquina virtual pequeña junto al router de agregación. Cada uno vigila los equipos de su central y las ONT que ven sus OLT. El de la central Sur, por ejemplo, vigila doce: `AGR-SUR-1`, `BNG-SUR-1` y `BNG-SUR-2`, de `OLT-SUR-1` a `OLT-SUR-6`, y `SWG-SUR-1`, `ENE-SUR-1` y `AMB-SUR-1`. Esa decisión tiene tres ventajas:

- **Reparte la carga**: el servidor central no hace preguntas; recibe resultados.
- **Ahorra red**: el sondeo, que es lo que más tráfico mueve, se queda dentro de la central.
- **Aguanta un corte**: si la troncal de una central se corta, su colector sigue preguntando y **guarda los datos en su memoria local** hasta que vuelve el enlace. Eso pasó el miércoles: el colector de la central Sur quedó aislado de 00:14 a 03:41, siguió midiendo y, cuando los enlaces subieron, mandó las tres horas y media que tenía guardadas. El análisis posterior del viernes (capítulo 12) tuvo las gráficas completas de la central Sur durante el corte.

*Diagrama: **Un colector durante un corte.** Cuatro participantes: los equipos de la central Sur, el colector de la central Sur, la red troncal y el servidor central del NMS; el tiempo corre hacia abajo. ① El colector pregunta a los equipos cada minuto y ② manda los resultados al servidor central. ③ A las 00:14 se corta la troncal: los envíos fallan. ④ El servidor central deja de recibir datos del colector y lo marca como no disponible: esa ausencia es parte de la alarma raíz. ⑤ El colector sigue preguntando y guarda todo en su memoria local. ⑥ A las 03:41 vuelve el enlace y el colector manda lo guardado, ⑦ el servidor lo acomoda en su hora y las gráficas quedan sin huecos. A la derecha, las fases: normal, aislado y recuperación.* ([ver el diagrama](https://aaramirez.github.io/nms/13-plataformas-nms.html#13-diagrama-2))

El colector tiene su propio límite: cuánto guarda. Zabbix, por ejemplo, permite configurar cuántas horas de datos retiene un proxy sin conexión; si el corte dura más, lo más viejo se pierde. Es un número que se elige pensando en el peor corte razonable.

## Escala: equipos, métricas por segundo y almacenamiento

¿Cuánto tiene que aguantar un NMS? La pregunta no es cuántos equipos vigila, sino **cuántos valores por segundo** le llegan. Cada número que el NMS lee de un equipo (el tráfico de un puerto, la temperatura de una tarjeta, la potencia de una ONT) es una **métrica** (*metric*), y cada lectura es un valor. La cuenta es simple:

**valores por segundo = equipos × métricas por equipo ÷ intervalo de sondeo en segundos**

Fibra Ejemplo vigila unos 250 equipos. Un router de agregación con decenas de puertos puede tener cientos de métricas; un sistema de energía, pocas. Con un promedio de 400 métricas por equipo leídas cada minuto, son 250 × 400 ÷ 60 ≈ 1.670 valores por segundo. Las ONT se suman aparte: el NMS no les pregunta a ellas, sino a cada OLT por sus ONT. Si de cada una de las cien mil ONT se leen seis datos cada quince minutos (estado, potencia recibida y emitida, temperatura y tráfico de subida y bajada), son 100.000 × 6 ÷ 900 ≈ 670 valores por segundo más. En total, unos 2.300 valores por segundo, las 24 horas.

Eso es un dato por segundo para el procesador y otro para el disco. ¿Cuánto ocupa? Depende de cómo se guarde:

- En una **base relacional**, como la que usa Zabbix, cada valor numérico ocupa unos 90 bytes, según su documentación. 2.300 valores por segundo son unos 200 millones al día: casi 18 GB diarios, y unos 1,6 TB para tres meses de historia.
- En una **base de series de tiempo** comprimida, como la de Prometheus, cada valor ocupa de 1 a 2 bytes, porque guarda solo cuánto cambió cada número respecto del anterior. Los mismos tres meses caben en unas decenas de gigabytes.

Las plataformas relacionales compensan con las **tendencias** (*trends*): guardan cada valor unos días y después solo el promedio, el mínimo y el máximo de cada hora, que ocupan mucho menos. Para mirar la capacidad del año pasado (capítulo 10) alcanza con las tendencias; para el análisis posterior del miércoles hacía falta el detalle minuto a minuto.

> **Laboratorio interactivo: Dimensiona el monitoreo**
>
> Mueve los equipos, las métricas por equipo y el intervalo de sondeo, las ONT y cada cuánto se leen, los días de historia y el tipo de base de datos. Mira cuántos valores por segundo entran, cuántos colectores hacen falta y cuánto disco ocupa la historia. Empieza con los números de Fibra Ejemplo y prueba qué pasa si las ONT se leen cada minuto.
>
> Números de ejemplo: 90 bytes por valor es la cifra típica que da la documentación de Zabbix para una base relacional; 1 a 2 bytes, la de Prometheus. La capacidad de un colector, 1.500 valores por segundo, es una cifra de ejemplo para una máquina virtual pequeña.
>
> Se usa en la página: https://aaramirez.github.io/nms/13-plataformas-nms.html#13-lab-1

Dos detalles completan la escala. Uno: **la tormenta no es el promedio**. El miércoles llegaron 3.214 eventos en dos minutos, encima del sondeo normal. Un NMS se dimensiona para el peor momento, con colas que aguanten el pico sin perder eventos ni caerse. Dos: **el colector también tiene límite**. En el laboratorio se usa como ejemplo un colector pequeño que procesa 1.500 valores por segundo; la documentación de cada plataforma da sus cifras según el hardware.

## Quién vigila al vigilante

El NMS es el único sistema que avisa cuando otro sistema se cae. ¿Quién avisa cuando se cae él? Si nadie, el operador tiene un punto ciego del tamaño de toda la red, y lo peor es que no lo sabe: una pantalla congelada en verde se parece mucho a una red sana.

Hay tres defensas, y conviene tener las tres.

**Alta disponibilidad** (*high availability*). El servidor central se duplica: dos nodos con los mismos datos, uno activo y otro en espera. Si el activo deja de responder, el otro toma su lugar en uno o dos minutos. Zabbix lo trae desde su versión 6.0 como un clúster de servidores; con Prometheus se corren dos servidores idénticos que leen lo mismo, y su Alertmanager se arma en grupo para no mandar avisos repetidos. La base de datos también se duplica, porque un servidor en espera sin datos no sirve.

**El latido hacia afuera** (*heartbeat*, también llamado *dead man's switch*, el «interruptor del hombre muerto» de los trenes, que frena si el conductor suelta la palanca). El NMS manda cada minuto una señal de «sigo vivo» a un servicio de monitoreo **externo**, que no corre en el mismo centro de datos ni depende de la misma red. El servicio externo no busca fallas: solo espera la señal. Si deja de llegar durante unos minutos, llama al guardia. Prometheus lo trae como costumbre: una alarma llamada `Watchdog` que está siempre disparada y que viaja por toda la cadena de avisos; si un día deja de llegar, es la cadena la que está rota.

**El monitoreo desde afuera**. Además del latido, un servicio externo puede probar cada pocos minutos lo que ve un cliente: si responde el portal, si resuelve el servidor de nombres, si se llega a Internet desde una red de prueba. Si el NMS no ve una falla porque él mismo está ciego, el monitoreo externo sí la ve.

*Diagrama: **El latido del NMS.** Cuatro participantes: el NMS, el servicio de monitoreo externo, el sistema de guardias y Daniela; el tiempo corre hacia abajo. ① Cada minuto, el NMS manda «sigo vivo» y ② el servicio externo reinicia su reloj. ③ A las 00:15 el NMS se detiene y los latidos dejan de llegar. ④ El reloj del servicio externo vence a los dos minutos. ⑤ El servicio externo dispara un aviso al sistema de guardias, que ⑥ llama a Daniela: «el NMS no da señales de vida». ⑦ Daniela pasa al plan B: revisa a mano y llama a Rodrigo. A la derecha, las fases: normal, silencio y aviso.* ([ver el diagrama](https://aaramirez.github.io/nms/13-plataformas-nms.html#13-diagrama-3))

Un punto fino del miércoles: el NMS no se cayó, pero **dejó de ver** la central Sur, porque la red de gestión de la central viaja por la misma troncal que se cortó. Para el NMS, el colector de la central Sur y todos sus equipos desaparecieron a la vez. La correlación lo interpretó bien, porque sabía de qué enlace colgaba la central (capítulo 7). Pero muestra un riesgo de diseño: si la gestión viaja por el mismo camino que el servicio, el NMS se queda ciego exactamente donde hay falla. Algunos operadores agregan a cada central una salida de gestión de respaldo por otro medio, como un enlace de radio o una conexión de otro proveedor, para seguir viéndola aunque se corte la troncal.

Ponlo a prueba. En el laboratorio, el NMS se cae en plena tormenta y tú decides qué defensas tenía.

> **Laboratorio interactivo: ¿Quién vigila al vigilante?**
>
> El miércoles a las 00:14 se corta la troncal Sur, y a las 00:15 el servidor del NMS se cae por la tormenta. Activa o desactiva las defensas: un segundo servidor en espera, el latido hacia un monitoreo externo y la memoria local del colector de la central Sur. Mira a qué hora se entera el NOC, cuántos minutos estuvo ciego y qué datos se perdieron para el análisis del viernes.
>
> Tiempos de ejemplo: el segundo servidor toma el lugar del primero en 2 minutos; el latido avisa a los 2 minutos sin señal; sin ningún aviso, el NOC se entera cuando el centro de atención llama por los reclamos.
>
> Se usa en la página: https://aaramirez.github.io/nms/13-plataformas-nms.html#13-lab-2

## Respuestas automáticas a alarmas

Un runbook (capítulo 12) es una lista de pasos que una persona sigue. Muchos de esos pasos son mecánicos: hacer un ping desde dos routers, consultar el RADIUS, mirar si hay una ventana de mantenimiento. Si son mecánicos, los puede hacer el NMS en el mismo segundo en que se activa la alarma. Eso es una **respuesta automática** (*automated response* o *auto-remediation*).

Las respuestas automáticas se ordenan de menos a más riesgo:

1. **Juntar pruebas**: el NMS corre los pasos de diagnóstico del runbook y pega los resultados en el ticket. Cuando Daniela abre la alarma, ya sabe que los dos routers del core no llegan a la `AGR-SUR-1`. No cambia nada en la red, así que casi no tiene riesgo.
2. **Avisar y registrar**: abrir el ticket (capítulo 11), notificar a la guardia (capítulo 8), avisar al centro de atención con la plantilla del runbook.
3. **Arreglos acotados**: reiniciar un proceso trabado en un servidor, limpiar un disco que se llenó de registros, volver a pedir un dato. Son cambios chicos, reversibles y con un efecto conocido.
4. **Cambios en la red**: mover tráfico a otra ruta, apagar un puerto que sube y baja, reiniciar una tarjeta. Aquí el riesgo es real: una respuesta automática equivocada, repetida en cien equipos, puede hacer más daño que la falla.

*Diagrama: **Una respuesta automática con freno.** Cuatro participantes: el NMS, el motor de automatización, la red y el NOC; el tiempo corre hacia abajo. ① Se activa la alarma «central Sur aislada». ② El NMS dispara el runbook automático. ③ El motor hace ping desde `CORE-1` y `CORE-2` y consulta el RADIUS, ④ recibe los resultados y ⑤ los pega en el ticket. ⑥ Para el paso que cambiaría la red, el motor no actúa: propone la acción y ⑦ espera la aprobación de una persona del NOC. A la derecha, una regla en un recuadro: juntar pruebas y avisar, sola; cambiar la red, con permiso.* ([ver el diagrama](https://aaramirez.github.io/nms/13-plataformas-nms.html#13-diagrama-4))

Por eso las respuestas automáticas llevan **frenos**: un límite de cuántas veces pueden actuar por hora, un modo «proponer» antes del modo «hacer», un registro de cada acción y una forma rápida de apagarlas. Un buen camino es empezar por los niveles 1 y 2, que ahorran minutos todas las noches sin riesgo, y subir de nivel solo con lo que ya se probó muchas veces a mano.

El paso siguiente, en el que el sistema detecta, decide y actúa sobre la red y los servicios sin una persona en el medio, se llama **lazo cerrado** (*closed loop*). No es del NMS: necesita el modelo de servicios y el control de la configuración, que son del OSS. Está en el capítulo [Hacia la red autónoma](https://aaramirez.github.io/oss/12-hacia-la-red-autonoma.html) del curso OSS.

## Integración por APIs con el OSS, el ACS y la mesa de tickets

El NMS no trabaja solo. Le pide datos a otros sistemas y les manda los suyos, casi siempre por **API** (*Application Programming Interface*, interfaz de programación de aplicaciones), la puerta que un programa ofrece para que otros le pidan cosas. Hay dos formas de usarla. En una, el NMS **pregunta** cada cierto tiempo («¿hay equipos nuevos en el inventario?»). En la otra, el NMS **avisa** apenas pasa algo, llamando a una dirección que el otro sistema le dio: eso se llama **webhook** (gancho web), y es la forma en que salen los tickets y las notificaciones.

Las integraciones típicas del NMS de un operador de fibra:

- **Con el OSS**: el NMS lee del inventario qué equipos existen, de qué depende cada uno y qué servicios y clientes cuelgan de él. Con eso la correlación sabe a cuántos clientes afecta una alarma (capítulo 7). En sentido contrario, le manda al OSS las alarmas para que calcule el impacto en los servicios. En telecomunicaciones, el TM Forum define una API estándar para pasar alarmas entre sistemas, la **TMF642**. El modelo de servicio y el análisis de impacto están en el capítulo [Gestión de servicio](https://aaramirez.github.io/oss/10-gestion-de-servicio.html) del curso OSS.
- **Con el ACS**: el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración) gestiona los equipos de las casas y sabe cosas que la OLT no ve, como el Wi-Fi o el estado de cada dispositivo. El NMS puede pedirle esos datos cuando una alarma toca a un cliente, o el ACS puede avisarle cuando miles de equipos dejan de reportarse a la vez. Cómo se recolectan esos datos es tema del curso [Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html).
- **Con la mesa de tickets**: abrir, actualizar y resolver tickets desde las alarmas, y guardar el número del ticket junto a la alarma (capítulo 11).
- **Con las guardias y el chat**: mandar cada alarma al sistema de notificaciones y recibir de vuelta el reconocimiento (capítulo 8).

*Diagrama: **El NMS y sus vecinos.** En el centro, el NMS. A su alrededor, cuatro sistemas unidos por flechas con el nombre de lo que viaja: el OSS (le da inventario y dependencias; recibe alarmas, con la API TMF642 como estándar), el ACS (le da datos del equipo de la casa), la mesa de tickets (recibe pedidos de ticket por webhook y devuelve el número) y el sistema de guardias (recibe alarmas y devuelve reconocimientos). Las flechas continuas son avisos que el NMS manda apenas pasa algo; las punteadas, consultas que hace cada cierto tiempo. Abajo, el monitoreo externo, que solo recibe el latido.* ([ver el diagrama](https://aaramirez.github.io/nms/13-plataformas-nms.html#13-diagrama-5))

Una regla de oro para todas: **cada dato tiene un dueño**. El inventario oficial es del OSS; el NMS lo copia y lo usa, pero si encuentra un equipo que el inventario no tiene, no lo agrega por su cuenta: avisa, para que se corrija en el OSS. Si cada sistema corrige a los otros a su manera, en un año nadie sabe cuál es el dato verdadero.

### Práctica (en la terminal): Levanta tu propio NMS y mira cómo alarma

Vas a correr **Zabbix** en tu computadora con **Docker** (una herramienta que ejecuta programas empaquetados en contenedores, sin instalarlos en el sistema), agregarle el agente SNMP simulado del capítulo 3 y ver la alarma cuando el agente deja de responder. Necesitas **Docker Desktop** en Windows o macOS, o Docker en Linux, y **Python 3**. Todo corre en tu computadora y no toca ninguna red ajena. Si hiciste la práctica del capítulo 3, ya tienes el simulador: usa el mismo.

```
# Windows (PowerShell, con Docker Desktop)
docker network create zabbix-net
docker run --name postgres-server -e POSTGRES_USER=zabbix -e POSTGRES_PASSWORD=zabbix_pwd -e POSTGRES_DB=zabbix --network zabbix-net -d postgres:16
docker run --name zabbix-server -e DB_SERVER_HOST=postgres-server -e POSTGRES_USER=zabbix -e POSTGRES_PASSWORD=zabbix_pwd -e POSTGRES_DB=zabbix --add-host=host.docker.internal:host-gateway --network zabbix-net --init -d zabbix/zabbix-server-pgsql:alpine-7.0-latest
docker run --name zabbix-web -e ZBX_SERVER_HOST=zabbix-server -e DB_SERVER_HOST=postgres-server -e POSTGRES_USER=zabbix -e POSTGRES_PASSWORD=zabbix_pwd -e POSTGRES_DB=zabbix -e PHP_TZ=America/Bogota --network zabbix-net -p 8080:8080 -d zabbix/zabbix-web-nginx-pgsql:alpine-7.0-latest
py -m venv snmp-env
snmp-env\Scripts\pip install snmpsim pysmi
snmp-env\Scripts\snmpsim-command-responder --agent-udpv4-endpoint=0.0.0.0:1161

# macOS y Linux
docker network create zabbix-net
docker run --name postgres-server -e POSTGRES_USER=zabbix -e POSTGRES_PASSWORD=zabbix_pwd -e POSTGRES_DB=zabbix --network zabbix-net -d postgres:16
docker run --name zabbix-server -e DB_SERVER_HOST=postgres-server -e POSTGRES_USER=zabbix -e POSTGRES_PASSWORD=zabbix_pwd -e POSTGRES_DB=zabbix --add-host=host.docker.internal:host-gateway --network zabbix-net --init -d zabbix/zabbix-server-pgsql:alpine-7.0-latest
docker run --name zabbix-web -e ZBX_SERVER_HOST=zabbix-server -e DB_SERVER_HOST=postgres-server -e POSTGRES_USER=zabbix -e POSTGRES_PASSWORD=zabbix_pwd -e POSTGRES_DB=zabbix -e PHP_TZ=America/Bogota --network zabbix-net -p 8080:8080 -d zabbix/zabbix-web-nginx-pgsql:alpine-7.0-latest
python3 -m venv snmp-env
snmp-env/bin/pip install snmpsim pysmi
snmp-env/bin/snmpsim-command-responder --agent-udpv4-endpoint=0.0.0.0:1161
```

1. Espera uno o dos minutos a que el servidor cree su base de datos (`docker logs zabbix-server` dice cuándo terminó). El último comando deja corriendo el simulador en esa terminal; la primera vez tarda unos segundos en indexar sus datos.
2. Abre `http://localhost:8080` y entra con el usuario `Admin` y la clave `zabbix`, la de fábrica de la imagen.
3. En *Data collection* → *Hosts* → *Create host*, crea un equipo llamado `simulado`, con la plantilla *Generic by SNMP* y una interfaz SNMP con la dirección `host.docker.internal`, el puerto `1161` y SNMPv2. Deja la comunidad que propone Zabbix, la macro `{$SNMP_COMMUNITY}`, que vale `public` de fábrica: la misma del simulador.
4. Espera unos minutos y mira *Monitoring* → *Latest data*: aparecen los valores que el simulador responde, como la descripción del equipo y su tiempo encendido.
5. En el equipo, abre *Triggers* → *Create trigger* y usa el constructor de la expresión: elige un ítem numérico, la función `last()` y un límite que el valor actual ya supere. Guarda y mira *Monitoring* → *Problems*.
6. Detén el simulador con Ctrl+C y espera unos cinco minutos.
7. Al terminar, borra todo con `docker rm -f zabbix-web zabbix-server postgres-server` y `docker network rm zabbix-net`.

**Qué observar:** el equipo pasa de gris a verde cuando Zabbix logra la primera lectura SNMP: es el descubrimiento más simple. En *Latest data* cada fila es una métrica con su último valor y su hora: es lo que el colector manda a la base. Tu disparador aparece en *Problems* apenas el valor cruza el límite, con su severidad y su hora. Cuando detienes el simulador, aparece otro problema, el de la plantilla, que avisa que no hay datos SNMP: es la alarma de «equipo que no responde» del capítulo 6. Aquí todo corre en un solo servidor, sin colectores ni alta disponibilidad; en una red real, cada una de esas piezas es una decisión de este capítulo. Las versiones de las imágenes cambian; si un nombre de menú no coincide, la documentación de Zabbix 7.0 tiene el mismo recorrido con capturas.

## Costos y riesgos de cada camino

Elegir una plataforma es elegir qué costos y qué riesgos se aceptan. El precio de la licencia es lo más visible y casi nunca lo más grande. El **costo total** de un NMS durante cinco años suma, además de la licencia:

- **Hardware o nube**: los servidores centrales, los colectores, el disco para la historia y su respaldo.
- **Personas**: quién lo instala, lo actualiza, agrega los modelos de equipos nuevos, escribe las reglas y arregla las integraciones. En el código abierto, este es el costo principal.
- **Soporte**: el contrato con el proveedor, o con una empresa que da soporte al software libre.
- **Migración**: cambiar de NMS es caro. Las plantillas, las reglas, las integraciones y la historia no se mudan solas. Por eso la primera elección pesa durante años.

Y cada camino trae su riesgo principal:

- **Código abierto**: que el conocimiento quede en dos personas. Si se van, nadie sabe por qué una regla está escrita así. La defensa es documentar y tener el NMS mismo bajo control de versiones: plantillas, reglas y tableros guardados como archivos.
- **Comercial**: quedar atado al proveedor, a su ritmo de mejoras y a su precio en la renovación. La defensa es exigir APIs abiertas y la posibilidad de exportar los datos.
- **Software como servicio**: los datos de la red viven afuera y la red de gestión tiene que salir a Internet, con lo que eso implica para la seguridad. Y si se corta el enlace del operador hacia la nube, el NMS queda del otro lado.

Un riesgo es común a todos: **subestimar el NMS como sistema**. Un operador que dedica meses a elegir la herramienta y una tarde a decidir dónde corre, cómo se duplica y quién lo vigila, tiene un NMS que funcionará muy bien hasta la primera noche difícil.

> **Un caso real.** Un operador FTTH de la región tenía su NMS en un solo servidor del centro de datos, con su base en el mismo disco. Una madrugada, una tormenta de eventos por un corte llenó el disco con registros y el NMS se detuvo. La pantalla quedó congelada en verde durante casi una hora, hasta que el centro de atención llamó al NOC por la cantidad de reclamos. En el análisis posterior se decidieron tres cambios: separar la base en otro disco con alarma de espacio, poner un segundo servidor en espera y contratar un servicio externo que esperara el latido del NMS cada minuto. El último fue el más barato y, según el propio equipo, el que más tranquilidad dio.

> **En la práctica.** Si te toca participar en la elección de un NMS, pide la cuenta de valores por segundo y de almacenamiento antes de mirar pantallas: muchas comparaciones se definen ahí. Si trabajas en el NOC, pregunta cuál es el plan B si el NMS se cae y qué te avisa si eso pasa: si la respuesta es «nada», es la primera mejora. Si trabajas en sistemas, trata al NMS como lo que es, un sistema crítico, con sus copias de respaldo, sus actualizaciones probadas y su propio monitoreo. Y si estás en finanzas o en compras, mira el costo de las personas que lo operan, no solo el de la licencia.

Lo que te llevas de este capítulo cabe en una frase: **el monitoreo es un sistema crítico más: se dimensiona, se duplica y se vigila desde afuera.** Se dimensiona con la cuenta de valores por segundo y de disco, pensando en la tormenta y no en el promedio. Se duplica para que la caída de un servidor no deje al NOC ciego. Y se vigila desde afuera, porque el único sistema que no puede avisar que se cayó es el que se cayó. Con eso termina el curso: de la torre de control del capítulo 1 a la torre que también tiene quien la mire.

### Pruébate

- **¿Por qué Fibra Ejemplo pone un colector en cada central en vez de preguntar todo desde el centro de datos?**
  Respuesta: Para repartir la carga, para que el sondeo no cruce la troncal y para que, si la troncal se corta, el colector siga midiendo y guarde los datos hasta que vuelva el enlace.
- **Con 250 equipos, 400 métricas cada uno y sondeo cada minuto, ¿cuántos valores por segundo entran?**
  Respuesta: 250 × 400 ÷ 60 ≈ 1.670 valores por segundo.
- **¿Por qué una base de series de tiempo ocupa mucho menos disco que una relacional para los mismos datos?**
  Respuesta: Porque comprime: guarda cuánto cambió cada número respecto del anterior, con 1 a 2 bytes por valor, frente a unos 90 bytes por valor en una relacional.
- **¿Qué es el latido hacia afuera y por qué no basta con la alta disponibilidad?**
  Respuesta: Es una señal periódica de «sigo vivo» que el NMS manda a un servicio externo, que avisa si deja de llegar. La alta disponibilidad cubre la caída de un servidor, pero no una falla de todo el centro de datos, de la red o de la cadena de avisos; el latido sí la detecta, porque viene de afuera.
- **¿Por qué el NMS no veía la central Sur el miércoles aunque no se había caído?**
  Respuesta: Porque la red de gestión de la central viajaba por la misma troncal que se cortó: el colector y los equipos de la central quedaron aislados del NMS.
- **¿Qué respuestas automáticas conviene implementar primero y por qué?**
  Respuesta: Las que juntan pruebas y avisan (ping, consultas, ticket, notificaciones), porque ahorran minutos sin cambiar la red. Los cambios en la red van después, con frenos y aprobación.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué obliga la licencia AGPL a quien modifica un programa y lo ofrece como servicio por la red, y por qué la eligieron varios proyectos de monitoreo?
   Pista: busca «AGPLv3 network use clause».
2. ¿Cómo comprime Prometheus las series de tiempo y de dónde viene la técnica que usa?
   Pista: busca «Gorilla time series compression».
3. ¿Qué es un quórum y por qué los clústeres de alta disponibilidad suelen tener un número impar de nodos?
   Pista: busca «split brain quorum cluster».
4. ¿Qué es la monitorización sintética y en qué se diferencia de la monitorización de usuarios reales?
   Pista: busca «synthetic monitoring vs real user monitoring».
5. ¿Qué es la observabilidad y en qué se diferencia del monitoreo clásico de métricas y alarmas?
   Pista: busca «observability vs monitoring».

### Para saber más

- [Las plataformas de gestión en la práctica, capítulo 29 de Cómo funciona un telco](https://aaramirez.github.io/telco/29-las-plataformas-de-gestion-en-la-practica.html) · lectura
- [Zabbix con contenedores (documentación de Zabbix 7.0, inglés)](https://www.zabbix.com/documentation/7.0/en/manual/installation/containers) · referencia
- [Proxies de Zabbix: monitoreo distribuido (inglés)](https://www.zabbix.com/documentation/7.0/en/manual/distributed_monitoring/proxies) · referencia
- [Alta disponibilidad del servidor Zabbix (inglés)](https://www.zabbix.com/documentation/current/en/manual/concepts/server/ha) · referencia
- [Sondeo distribuido en LibreNMS (inglés)](https://docs.librenms.org/Extensions/Distributed-Poller/) · referencia
- [Almacenamiento de Prometheus (inglés)](https://prometheus.io/docs/prometheus/latest/storage/) · referencia
