# NMS: la gestión de red

> Cómo un operador vigila miles de equipos las 24 horas: descubrimiento y topología, SNMP, syslog y telemetría, alarmas y correlación, notificaciones, rendimiento y capacidad, tickets y la operación de un NOC.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/nms/

---

# Tabla de contenido

*Los 13 capítulos con sus secciones y sus laboratorios. Está en revisión: todavía puede cambiar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/nms/temario.html.

## Parte 1 · Ver la red

Qué es un NMS, qué parte de la gestión le toca y cómo arma solo el mapa de lo que vigila.

### 01. Ver una red que no se ve: qué es un NMS

Las piezas de un sistema de gestión de red, quién lo usa y qué parte del trabajo es suya y cuál es de otros sistemas.

- La analogía de la torre de control: radares, avisos y un registro de todo lo que pasó
- El mapa en una página: el resumen de «Cómo funciona un telco» y dónde encaja este curso
- FCAPS: el NMS es dueño de las fallas y el rendimiento; la configuración y la activación son del OSS (curso OSS) y la contabilidad del BSS (curso BSS)
- Las piezas: colectores, base de datos, motor de alarmas, tableros, notificaciones y tickets
- El sistema del fabricante (EMS) frente al NMS multimarca
- Quién lo usa: NOC, soporte, ingeniería, campo y gerencia
- El operador ficticio y la semana en el NOC que recorren el curso

**Laboratorios**

- El viaje de un dato: sigue un contador desde el puerto de un equipo hasta la alarma y el tablero
- ¿EMS, NMS u OSS?: clasifica quince tareas según el sistema que las hace

**Lo que te llevas:** El NMS no arregla la red: la hace visible, a tiempo y sin ruido.

### 02. Descubrimiento y topología: el mapa que se dibuja solo

Encontrar los equipos, saber qué son y cómo se conectan, para luego saber qué depende de qué.

- Descubrir: barridos de direcciones, SNMP y credenciales
- Identificar el equipo: fabricante, modelo y rol
- Los vecinos se presentan: LLDP y CDP
- Topología física y lógica
- Dependencias padre e hijo: la base de la correlación
- Mantener vivo el mapa; el inventario oficial es del OSS

**Laboratorios**

- Barrido de red: lanza un descubrimiento sobre un rango y mira cómo se arma el mapa
- Vecinos: conecta y desconecta enlaces y mira cómo cambian la topología y las dependencias

**Lo que te llevas:** Sin topología no hay correlación: el mapa de dependencias es lo primero que se construye.

## Parte 2 · Cómo hablan los equipos

Preguntar, escuchar y suscribirse: SNMP, syslog, telemetría y flujos de tráfico.

### 03. SNMP a fondo: preguntar, contar y recibir avisos

El protocolo más usado para vigilar equipos: el árbol de la MIB, los contadores, las consultas y los avisos.

- Gestor, agente y MIB: la analogía del inspector con su formulario
- El árbol de identificadores (OID) y cómo se lee
- Contadores y medidores, y el desborde de los contadores de 32 bits
- Consultar: GET, GETNEXT, GETBULK y el recorrido completo (walk)
- Avisar sin que pregunten: TRAP e INFORM
- Versiones 1, 2c y 3: de la comunidad en texto plano al usuario con cifrado
- MIB estándar (IF-MIB) y MIB del fabricante
- El costo de preguntar: intervalos, carga del equipo y del colector

**Laboratorios**

- Navegador de MIB: recorre el árbol de un equipo simulado y encuentra el contador de tráfico de un puerto
- De contador a tráfico: toma dos lecturas, calcula los megabits por segundo y provoca el desborde de un contador de 32 bits

**Prácticas**

- Corre un agente SNMP simulado (snmpsim) en tu computadora y recórrelo con `snmpwalk` y `snmpget`. Qué observar: la estructura del árbol, el tipo de cada valor y cómo crecen los contadores entre dos lecturas

**Lo que te llevas:** Preguntar cada cierto tiempo y escuchar los avisos: SNMP combina las dos formas de enterarse.

### 04. Syslog y eventos: el diario de cada equipo

Los mensajes que escribe cada equipo, cómo se juntan en un solo lugar y cómo se convierten en eventos útiles.

- El formato de syslog: severidad, origen y mensaje
- Recolección centralizada (Graylog y la pila de Elastic como ejemplos)
- Buscar y filtrar en millones de líneas
- De mensaje a evento: reglas y patrones
- Retención, volumen y costo
- La hora correcta: sin NTP los registros no se pueden comparar
- Los registros de seguridad y el SIEM son otro uso del mismo dato

**Laboratorios**

- Filtra el diluvio: diez mil líneas de registros de una noche; arma filtros hasta encontrar la causa
- Del registro a la alarma: escribe una regla que convierta un patrón de mensajes en una alarma y mira cuántas dispara

**Lo que te llevas:** Un registro sirve cuando está centralizado, con la hora correcta y con reglas que lo conviertan en aviso.

### 05. Telemetría y flujos: cuando el equipo empuja los datos

Por qué preguntar cada cinco minutos ya no alcanza, cómo se suscribe uno a los datos y cómo se ve quién usa cada enlace.

- Lo que el sondeo cada cinco minutos no ve
- Telemetría en tiempo real: suscribirse y recibir (gNMI)
- Modelos YANG y OpenConfig: datos con estructura
- Frecuencia, volumen y bases de series de tiempo (Prometheus e InfluxDB como ejemplos)
- Flujos de tráfico: NetFlow, IPFIX y sFlow
- Los datos del equipo del cliente se recolectan por el ACS, en el curso Gestión remota de equipos

**Laboratorios**

- Sondeo frente a telemetría: un pico de veinte segundos satura un enlace; mira qué ve cada método
- ¿Quién usa el enlace?: abre los flujos de un enlace saturado y encuentra a los mayores consumidores

**Lo que te llevas:** Cuanto más fino el dato, mejor se ve la red, y más cuesta guardarlo: se elige la frecuencia según la pregunta.

## Parte 3 · Alarmas

De miles de eventos a pocas alarmas, de pocas alarmas a una causa, y de la causa a la persona correcta.

### 06. Alarmas: eventos, severidades y ciclo de vida

Qué convierte un evento en una alarma, cómo se gradúa su gravedad y cómo se evita que el ruido tape lo importante.

- Evento frente a alarma
- Severidades: crítica, mayor, menor, advertencia y despejada
- El ciclo de vida: activa, reconocida, despejada y cerrada
- Umbrales fijos, con histéresis y dinámicos
- Alarmas que suben y bajan (*flapping*) y la deduplicación
- Silenciar durante el mantenimiento planificado
- La fatiga de alarmas: cuando el NOC deja de mirar

**Laboratorios**

- Ajusta el umbral: mueve el umbral y la histéresis sobre una señal real y mira cuántas alarmas salen
- Enlace inestable: un puerto sube y baja; aplica deduplicación y retardo y mira cuántas alarmas quedan

**Lo que te llevas:** Una alarma que no exige una acción es ruido; el ruido apaga la atención del NOC.

### 07. Correlación y causa raíz: de mil alarmas a una

Agrupar alarmas por topología, tiempo y patrón para encontrar la causa y saber a cuántos clientes afecta.

- La tormenta de alarmas: un corte, cientos de avisos
- Correlación por topología: si el padre cae, los hijos no son la causa
- Correlación por tiempo y por patrón
- Último aliento frente a pérdida de señal: luz o fibra (presentado en el capítulo 45 de «Cómo funciona un telco»)
- Causa raíz y síntomas
- Enriquecer con el inventario: clientes y servicios afectados (el modelo de servicio es del OSS)
- Correlación con aprendizaje automático; los modelos son tema de Datos e IA

**Laboratorios**

- Tormenta: llegan trescientas alarmas de un corte troncal; aplica reglas de correlación y encuentra la causa
- ¿Luz o fibra?: mira el patrón de avisos por caja y por puerto PON y decide si es un apagón o un corte

**Lo que te llevas:** Correlacionar es preguntar qué tienen en común las alarmas antes de atender cada una.

### 08. Notificar a la persona correcta: escalamiento y guardias

Quién se entera de cada alarma, por qué canal, en cuánto tiempo y qué pasa si nadie responde.

- Canales: correo, SMS, chat y llamada
- Reglas de ruteo por tipo de alarma, zona y horario
- Escalar por tiempo: si nadie reconoce, sube un nivel
- Guardias, turnos y relevo
- Agrupar y silenciar para no despertar a nadie por ruido
- Herramientas de guardias del mercado como ejemplos

**Laboratorios**

- Árbol de escalamiento: configura quién recibe cada alarma y simula una falla a las tres de la mañana con el primer guardia dormido

**Lo que te llevas:** Cada alarma importante tiene un dueño, un plazo y un siguiente nivel si el plazo vence.

## Parte 4 · Rendimiento y capacidad

Medir para ver la degradación antes de la caída y para decidir cuándo ampliar.

### 09. Rendimiento: indicadores, tendencias y línea base

Utilización, errores, pérdida, latencia y potencia óptica: qué medir, cómo resumirlo y cómo ver lo que se está degradando.

- Los indicadores de red: utilización, errores, pérdida, latencia y potencia óptica
- Promedio frente a percentil 95: el número que engaña
- Línea base y anomalías: lo normal de cada equipo a cada hora
- La degradación antes de la caída: la potencia óptica que baja de a poco
- Indicadores de experiencia del cliente
- Reportes periódicos y quién los lee

**Laboratorios**

- El promedio que engaña: compara el promedio y el percentil 95 de un enlace durante un día y mira cuál muestra la congestión
- Potencia que cae: sigue la tendencia de una ONT y estima cuándo cruzará el umbral

**Lo que te llevas:** El mejor incidente es el que se ve venir: la tendencia avisa antes que la alarma.

### 10. Capacidad y tableros: decidir con datos

Proyectar cuándo se llena un enlace o un puerto PON y armar tableros que cada audiencia entienda.

- Tendencias de utilización y proyección
- Cuándo ampliar un enlace o un puerto PON (la asignación de recursos es del OSS)
- Tableros por audiencia: NOC, ingeniería y gerencia
- Cómo se diseña un buen tablero: pocos números, contexto y colores con significado
- Grafana y los tableros de las plataformas como ejemplos
- Disponibilidad medida; el reporte contractual de SLA está en el curso OSS

**Laboratorios**

- Proyecta el enlace: mueve el crecimiento mensual y mira la fecha en que el enlace se satura
- Arma el tablero del NOC: elige qué paneles mostrar y mira si un incidente simulado se detecta a tiempo

**Lo que te llevas:** Un tablero responde una pregunta concreta para una persona concreta; si no, es decoración.

## Parte 5 · El NOC

Las personas, los tickets y los procesos que convierten una alarma en una solución, y las plataformas que lo sostienen.

### 11. El ticket: del aviso a la solución

Incidente, problema y cambio: cómo nace un ticket, cómo se agrupan los de un corte masivo y cómo se cierra con su causa.

- Incidente, problema y cambio (ITIL) en palabras simples
- Tickets automáticos desde una alarma
- El ticket masivo y los tickets hijos de los clientes que llaman (los canales de atención están en «Cómo funciona un call center»)
- Estados, prioridades y plazos
- Diagnosticar y escalar a campo (la orden de trabajo es del OSS)
- Cerrar con causa raíz
- Herramientas como ejemplos: GLPI, Jira Service Management y osTicket

**Laboratorios**

- Ticket padre e hijos: llegan cuarenta llamadas durante un corte; vincúlalas al ticket masivo y mira qué ve cada agente
- Reloj del plazo: mueve prioridades y tiempos de espera y mira qué tickets vencen su plazo

**Lo que te llevas:** Un corte, un ticket padre: los clientes se suman a la causa en vez de crear cuarenta investigaciones.

### 12. El NOC por dentro: turnos, procedimientos y comunicación

Cómo se organiza un centro de operaciones de red, cómo se maneja un incidente mayor y cómo se aprende de cada uno.

- Niveles, turnos de 24 horas y relevo
- Procedimientos escritos (*runbooks*)
- El incidente mayor: quién coordina, quién diagnostica y quién comunica
- Avisar a atención al cliente y a los clientes antes de que llamen
- Mantenimiento planificado y ventanas
- El análisis posterior sin culpables
- Indicadores: tiempo hasta detectar, hasta reconocer y hasta resolver (MTTD, MTTA y MTTR)

**Laboratorios**

- Una noche en el NOC: maneja un corte troncal de punta a punta, decide a quién llamar y qué comunicar, y mira el tiempo y los clientes afectados
- Calcula los indicadores: con el registro de un mes de incidentes, calcula MTTD, MTTA y MTTR y encuentra dónde se pierde más tiempo

**Lo que te llevas:** En un incidente mayor, coordinar y comunicar importa tanto como diagnosticar.

### 13. Plataformas NMS: elegir, desplegar y automatizar

Código abierto o comercial, colectores distribuidos, escala, quién vigila al vigilante y las respuestas automáticas.

- Código abierto (Zabbix, LibreNMS, Prometheus y Grafana) frente a plataformas comerciales
- Arquitectura distribuida: colectores por región
- Escala: equipos, métricas por segundo y almacenamiento
- Quién vigila al vigilante: la alta disponibilidad del monitoreo
- Respuestas automáticas a alarmas; el lazo cerrado completo está en el curso OSS
- Integración por APIs con el OSS, el ACS y la mesa de tickets
- Costos y riesgos de cada camino

**Laboratorios**

- Dimensiona el monitoreo: mueve equipos, métricas e intervalos, y mira cuántos colectores y cuánto disco hacen falta
- ¿Quién vigila al vigilante?: haz caer el NMS durante un corte y mira qué se pierde con y sin un monitoreo externo

**Prácticas**

- Levanta Zabbix o LibreNMS con Docker en tu computadora, agrega el agente SNMP simulado del capítulo de SNMP y crea un umbral. Qué observar: el descubrimiento, la primera gráfica y la alarma cuando el valor cruza el umbral

**Lo que te llevas:** El monitoreo es un sistema crítico más: se dimensiona, se duplica y se vigila desde afuera.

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

---

# Notificar a la persona correcta: escalamiento y guardias

*Una alarma que nadie ve es igual a no tener alarma, y mil avisos a todo el mundo son igual de inútiles. Este capítulo sigue el camino de la alarma hasta el celular de la persona correcta: por qué canal, con qué reglas, en cuánto tiempo y qué pasa si a las tres de la mañana nadie contesta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/nms/08-notificaciones-y-guardias.html.

Es miércoles, son las 00:14 y una retroexcavadora que trabaja de noche en una avenida corta la fibra troncal entre la central Sur y el centro de datos de Fibra Ejemplo. En dos minutos llegan al NMS más de 3.000 eventos: equipos de la central Sur que dejan de responder, sesiones que se pierden, avisos de todo tipo. El capítulo 7 mostró cómo la correlación reduce esa tormenta a una sola causa: «se cortó el enlace troncal de la central Sur». Ahora falta la otra mitad del trabajo: **que se entere la persona que puede hacer algo**.

En el NOC, Daniela, la operadora del turno de noche, ve la pantalla ponerse roja. Pero Daniela no puede ir a empalmar una fibra ni cambiar la ruta del tráfico en el core: para eso está Rodrigo, el ingeniero de guardia de esta semana, que a esa hora duerme en su casa con el celular de guardia en la mesa de luz. Y como la falla deja sin servicio a miles de clientes, también tiene que enterarse Beatriz, la jefa de turno del NOC, que coordina los incidentes mayores.

La noche puede salir de dos maneras. En la buena, Rodrigo recibe **una** llamada automática que le dice qué pasó y dónde, la reconoce con una tecla y a las 00:25 ya está conectado; Beatriz recibe su propio aviso y abre el incidente mayor. En la mala, el NMS manda un SMS por cada uno de los 3.000 eventos a una lista de cuarenta personas, o un correo que alguien leerá a las ocho de la mañana. Las dos noches tienen el mismo NMS. Lo que cambia es cómo se configuraron las **notificaciones**. Este capítulo trata de eso.

> **Imagínalo así.** Piensa en el piso de un hospital de noche. Las enfermeras están despiertas y recorren las salas: son el NOC. El médico de guardia duerme en una habitación del mismo hospital con un buscapersonas. Si un paciente empeora, la enfermera no despierta a todos los médicos del edificio: llama al de guardia de esa especialidad. Si en diez minutos no contesta, llama al segundo de guardia, y si tampoco, al jefe de servicio. Y nadie despierta al cirujano porque un paciente pidió un vaso de agua: eso lo resuelve la enfermera. El hospital funciona porque está escrito quién atiende qué, a qué hora, por qué medio y qué pasa si no contesta.

## Canales: correo, SMS, chat y llamada

Una **notificación** (*notification*) es el mensaje que sale del NMS hacia una persona para avisarle de una alarma. El NMS no la confunde con la alarma misma: la alarma vive en el NMS, con su severidad y su ciclo de vida (capítulo 6); la notificación es solo la forma de que alguien se entere. Una misma alarma puede producir varias notificaciones, a distintas personas y por distintos medios, o ninguna.

Cada medio se llama **canal** (*channel*), y cada uno tiene su tecnología, su velocidad y su capacidad de despertar a alguien:

| Canal | Cómo sale | Cuánto tarda | ¿Despierta a alguien? | ¿Se puede reconocer? | Para qué sirve |
|---|---|---|---|---|---|
| Correo | **SMTP** (*Simple Mail Transfer Protocol*, protocolo simple de transferencia de correo) | De segundos a horas, según cuándo se lea | No | No, salvo que se responda | Reportes, alarmas menores, constancia escrita |
| Chat | Un **webhook** (*webhook*, llamada HTTP que un sistema le hace a otro cuando pasa algo) hacia la sala del equipo | Segundos | No, de noche nadie mira | A veces, con un botón | El NOC y los equipos en horario de trabajo |
| Aviso en la app de guardias | **Notificación push** (*push notification*) por los servicios de Apple (APNs) o de Google (FCM) | Segundos | Sí, si está configurada como alerta crítica | Sí, con un botón | Guardias, a cualquier hora |
| SMS | Un proveedor de mensajería, por **SMPP** (*Short Message Peer-to-Peer*, el protocolo con que los sistemas entregan mensajes a la red celular) o por su API | De segundos a minutos; no garantiza la entrega | A veces | Respondiendo un código | Respaldo cuando no hay datos móviles |
| Llamada automática | Un proveedor de voz o una central telefónica, con una voz sintética que lee la alarma | Segundos | Sí | Sí, «marque 1 para reconocer» | Lo crítico de noche |

Dos ideas salen de la tabla. La primera es que **el canal se elige según la urgencia y la hora**, no según la costumbre. Un correo está bien para avisar que un enlace pasó el 70 % un martes a la tarde; a las tres de la mañana, un correo es como no avisar. La segunda es que lo importante no es que el mensaje salga, sino que alguien diga «lo tengo».

Ese «lo tengo» se llama **reconocer** (*acknowledge*, a menudo abreviado *ack*). Reconocer no arregla nada: dice «esta alarma ya tiene dueño, no sigan buscando a otro». En el capítulo 6, «reconocida» era uno de los estados de la alarma; aquí se ve para qué sirve. Mientras nadie reconoce, el sistema sigue avisando y, pasado un plazo, busca a otra persona. Por eso los canales que permiten reconocer (la app de guardias y la llamada) son los que se usan para lo crítico, y los que no (el correo y el SMS simple) sirven de respaldo o de constancia.

*Diagrama: **De la alarma a la persona.** Se lee de izquierda a derecha. A la izquierda, el motor de alarmas del NMS entrega cada alarma con sus etiquetas (severidad, dominio, central, clientes afectados). En el centro, el sistema de notificaciones aplica tres cosas en orden: las reglas de ruteo, que deciden a quién va; el calendario de guardias, que dice quién es esa persona hoy; y la política de escalamiento, que dice qué hacer si no contesta. A la derecha, los cinco canales con su tecnología debajo, y las tres personas del NOC de Fibra Ejemplo que los reciben. La flecha que vuelve de la persona al centro es el «reconocer»: detiene el escalamiento y queda registrada en la alarma.* ([ver el diagrama](https://aaramirez.github.io/nms/08-notificaciones-y-guardias.html#08-diagrama-1))

Hay un detalle que se olvida hasta el día en que hace falta: **el canal también puede fallar**. Si el sistema de notificaciones sale a Internet por el mismo enlace que acaba de cortarse, o si el proveedor de SMS tiene un mal día, el aviso no llega. Por eso lo crítico se manda por dos caminos que no dependan entre sí (por ejemplo, la app y una llamada) y el propio sistema de notificaciones se vigila desde afuera, un tema del capítulo 13.

Prueba un canal de verdad desde tu computadora.

### Práctica (en la terminal): Mándate una alarma al celular

Vas a usar **ntfy**, un servicio libre y gratuito que entrega notificaciones push a un celular o a un navegador a partir de un simple pedido HTTP. No necesita cuenta. Funciona por **temas** (*topics*): quien conozca el nombre del tema puede leerlo, así que inventa uno difícil de adivinar (por ejemplo, `nms-prueba-` seguido de ocho números al azar) y no mandes ningún dato real.

1. Abre `https://ntfy.sh/` seguido de tu tema en el navegador (o instala la app ntfy en tu celular y suscríbete a ese tema). Deja la página abierta.
2. Manda un aviso de prioridad baja y otro urgente. Cambia `nms-prueba-12345678` por tu tema.

```
# Windows (PowerShell)
curl.exe -H "Title: Aviso menor" -H "Priority: low" -d "Enlace de prueba al 70 %" ntfy.sh/nms-prueba-12345678
curl.exe -H "Title: Alarma critica" -H "Priority: urgent" -H "Tags: rotating_light" -d "Equipo de prueba no responde" ntfy.sh/nms-prueba-12345678

# macOS y Linux
curl -H "Title: Aviso menor" -H "Priority: low" -d "Enlace de prueba al 70 %" ntfy.sh/nms-prueba-12345678
curl -H "Title: Alarma critica" -H "Priority: urgent" -H "Tags: rotating_light" -d "Equipo de prueba no responde" ntfy.sh/nms-prueba-12345678
```

3. Compara cómo aparece cada uno en la pantalla y, si usas la app, cómo suena.

**Qué observar:** el aviso sale con un solo pedido HTTP, que es lo mismo que hace un NMS cuando llama a un servicio de notificaciones. La prioridad cambia cómo lo muestra el celular: el urgente suena y queda arriba; el de prioridad baja aparece en silencio. Fíjate en lo que falta: no hay botón para reconocer ni nadie que reintente si no lo lees, y cualquiera que adivine el tema puede leerlo. Las herramientas de guardias que se ven al final del capítulo agregan justamente eso: identidad, reconocimiento, reintentos y escalamiento.

## Reglas de ruteo por tipo de alarma, zona y horario

Con cientos de alarmas por día y varias personas posibles, alguien tiene que decidir quién recibe cada una. Esa decisión no la toma una persona en el momento: la toman unas **reglas de ruteo** (*routing rules*) escritas de antemano, que el sistema aplica en milisegundos.

Las reglas leen las **etiquetas** (*labels*) que trae cada alarma: pares de nombre y valor que el NMS le pega al crearla. Una alarma del miércoles a la noche podría llevar estas:

```
alarma: enlace troncal caído
severidad: critica
dominio: transporte
central: sur
impacto: masivo (unos 12.000 clientes)
horario: no_habil
```

Las reglas preguntan por esas etiquetas, en orden, como un árbol de decisiones. Las preguntas más comunes son cuatro:

- **¿Qué tan grave es?** La severidad del capítulo 6. Una crítica busca a alguien ya; una advertencia espera al reporte de la mañana.
- **¿De qué es?** El **dominio** (*domain*): transporte, acceso (OLT y ONT), BNG, servidores, energía. Cada dominio tiene su equipo y su guardia.
- **¿Dónde?** La central o la zona. Un operador con varias ciudades puede tener cuadrillas y guardias distintas por región.
- **¿Cuándo?** Horario hábil o no hábil. A las diez de la mañana, una alarma mayor va a la sala de chat del equipo, que está trabajando; a la medianoche, la misma alarma espera al NOC y solo despierta a alguien si dura más de media hora.

A eso se suma una pregunta de negocio: **¿a quién afecta?** Si la alarma lleva clientes con un acuerdo de nivel de servicio, como la Farmacia Las Acacias o el Colegio Los Álamos del curso [OSS](https://aaramirez.github.io/oss/temario.html), la regla puede subir la prioridad o sumar al área de empresas. El dato de qué clientes cuelgan de cada equipo viene del inventario del OSS; el NMS lo usa para enriquecer la alarma, como se vio en el capítulo 7.

Así quedan, simplificadas, las reglas de Fibra Ejemplo, recorridas con su semana en el NOC:

| Alarma de la semana | Etiquetas que decide | A quién va | Por qué canal |
|---|---|---|---|
| Lunes, 21:40: el enlace de subida de la `OLT-NORTE-3` hacia la `AGR-NORTE-1` llega al 96 % | mayor · transporte · norte · no hábil | La pantalla y la sala de chat del NOC, donde Daniela lo ve y le avisa a Rodrigo; un ticket para ingeniería de capacidad por la mañana | Chat y ticket. No dispara llamadas: el servicio sigue andando y la solución no es de esa noche |
| Martes, 14:05: la ONT de la casa 1203 manda su último aviso (*dying gasp*) | advertencia · acceso · un solo cliente | Nadie: queda registrada en el historial del equipo | Ninguno. Si el cliente llama, el agente ve el evento |
| Miércoles, 00:14: corte troncal entre la central Sur y el centro de datos | crítica · transporte · sur · miles de clientes | Rodrigo (guardia de transporte) y Beatriz (incidente mayor); aviso a atención al cliente | Llamada y app a los dos; chat y pantalla del NOC |
| Viernes, 19:30: corte de luz en un barrio de la central Lago, 340 ONT avisan a la vez | mayor · energía · lago | El NOC, que confirma con la distribuidora eléctrica y avisa a atención | Pantalla y chat. No se manda cuadrilla de fibra: es un apagón |

Dos mecanismos completan las reglas. El **ruteo por defecto** (*default route*) es la regla final que atrapa todo lo que ninguna otra atrapó: sin ella, una alarma de un equipo nuevo, mal etiquetado, se pierde en silencio. Y la opción de **seguir evaluando** (*continue*): normalmente la primera regla que coincide se queda con la alarma, pero a veces conviene que una alarma vaya a dos lugares, como el corte del miércoles, que va a la guardia de transporte y, además, a la jefa de turno.

*Diagrama: **El árbol de ruteo de Fibra Ejemplo.** La raíz, a la izquierda, recibe todas las alarmas. Cada rama pregunta por una etiqueta: primero la severidad, después el dominio, el número de clientes afectados y el horario. Las hojas, a la derecha, son los destinos: la guardia de cada dominio, la jefa de turno, la sala de chat del NOC, el ticket para el día siguiente y el reporte semanal. Las cuatro alarmas de la semana recorren el árbol con su color: el corte del miércoles toma dos caminos porque su regla dice «seguir evaluando»; la ONT del martes termina en el reporte y no despierta a nadie. La rama de abajo, punteada, es el ruteo por defecto.* ([ver el diagrama](https://aaramirez.github.io/nms/08-notificaciones-y-guardias.html#08-diagrama-2))

En muchas herramientas estas reglas se escriben como texto, lo que permite revisarlas, guardarlas en un repositorio y probarlas antes de usarlas. Así se vería una parte del árbol en el formato de **Alertmanager**, el componente de avisos del proyecto Prometheus, que se usa aquí solo como ejemplo:

```
route:
  receiver: noc-chat            # ruteo por defecto
  group_by: [alarma, central]
  routes:
    - matchers: [severidad="critica"]
      receiver: guardia-del-dominio
      continue: true
    - matchers: [severidad="critica", impacto="masivo"]
      receiver: jefa-de-turno
    - matchers: [severidad="mayor", horario="habil"]
      receiver: chat-del-equipo
```

No hace falta aprender el formato. Basta con ver que cada regla es una pregunta sobre etiquetas y una respuesta con un destino. Si las etiquetas están mal puestas (una OLT sin su central, una alarma sin dominio), las reglas no tienen con qué decidir. Por eso el descubrimiento y el inventario del capítulo 2 importan también aquí.

## Escalar por tiempo: si nadie reconoce, sube un nivel

Las reglas deciden a quién avisar primero. Falta lo que pasa si esa persona no contesta. Para eso está la **política de escalamiento** (*escalation policy*): una lista ordenada de niveles, cada uno con su destinatario, su canal y su **plazo para reconocer**. Si el plazo vence sin que nadie diga «lo tengo», la notificación sube al nivel siguiente.

La política de Fibra Ejemplo para las alarmas críticas tiene cuatro niveles:

1. **Guardia primaria del dominio** (esta semana, Rodrigo en transporte): aviso en la app y, si en 5 minutos no reconoce, llamada automática. Plazo total: 15 minutos.
2. **Guardia secundaria del dominio**: el mismo esquema. Plazo: 15 minutos.
3. **Jefa de turno del NOC** (Beatriz): llamada directa. Decide a quién más llamar.
4. **Gerente de operaciones**: llamada. A este nivel casi nunca se llega; que exista obliga a los otros tres a funcionar.

Dentro de cada nivel, el sistema **repite** el aviso cada pocos minutos, porque una persona dormida no siempre despierta con el primer sonido. Y el plazo se mide desde la primera notificación de ese nivel, no desde la alarma.

*Diagrama: **Una alarma crítica a las tres de la mañana, nivel por nivel.** Cuatro participantes: el sistema de notificaciones, Rodrigo (guardia primaria), la guardia secundaria y Beatriz; el tiempo corre hacia abajo. En el nivel 1 (① a ③), el sistema manda el aviso a la app de Rodrigo, lo repite a los 5 minutos y lo llama a los 10; nadie contesta. A los 15 minutos vence el plazo y la notificación sube (④). En el nivel 2 (⑤ y ⑥), la guardia secundaria recibe el aviso, lo reconoce con un botón a los 4 minutos y el escalamiento se detiene. En paralelo (⑦), Beatriz recibe un aviso informativo porque la alarma es masiva. A la izquierda, la hora de cada mensaje; a la derecha, cuánto duró cada nivel. El plazo de cada nivel es el que marca cuánto se pierde si alguien no contesta.* ([ver el diagrama](https://aaramirez.github.io/nms/08-notificaciones-y-guardias.html#08-diagrama-3))

Hay dos escalamientos distintos y conviene no confundirlos. El que se acaba de describir es por **reconocimiento**: busca un dueño. El otro es por **resolución**: si la alarma ya tiene dueño pero lleva una hora sin novedades, el sistema avisa a la jefa de turno, no para buscar a otro ingeniero sino para que alguien con más autoridad decida si hace falta ayuda. En «Cómo funciona un telco», el capítulo 31, [El NOC](https://aaramirez.github.io/telco/31-el-noc.html), los llama escalamiento funcional (pasar el caso a quien sabe más) y jerárquico (avisar a las jefaturas). Los plazos de resolución y su relación con los tickets se ven en el capítulo 11.

Reconocer tiene sus trampas. Una persona puede reconocer dormida, para que el teléfono deje de sonar, y volver a dormirse. Por eso muchas políticas piden, además del reconocimiento, una señal de trabajo en un plazo corto: una nota en el ticket, un mensaje en la sala del incidente. Si no llega, la alarma vuelve a escalar.

Ahora arma tú la política y mira qué pasa cuando el primer guardia no despierta.

> **Laboratorio interactivo: Árbol de escalamiento**
>
> Es jueves a las 03:00 y la `OLT-ESTE-2` deja de responder: unos 2.000 clientes sin servicio. Elige a quién va el primer aviso, por qué canal y cuánto se espera antes de escalar, y decide si hay un segundo y un tercer nivel. Con la casilla marcada, Rodrigo duerme con el teléfono en silencio y no contesta nada. Mira en la línea de tiempo quién recibe cada aviso, quién reconoce y cuántos minutos de clientes sin servicio cuesta cada decisión.
>
> **Jueves, 03:00.** Alarma crítica: la `OLT-ESTE-2` deja de responder y unos 2.000 clientes quedan sin servicio. Daniela la ve en el NOC, pero hace falta un ingeniero para recuperarla.
>
> Supuestos del laboratorio: una persona dormida pero localizable reconoce una llamada en 2 minutos y una alerta crítica de la app en 4; con SMS despierta recién con el segundo aviso; el correo no despierta a nadie. Después de reconocer, conectarse y diagnosticar lleva 15 minutos y recuperar la OLT a distancia, 20 más. A las 08:00 llega el turno de la mañana de ingeniería.
>
> Se usa en la página: https://aaramirez.github.io/nms/08-notificaciones-y-guardias.html#08-lab-1

## Guardias, turnos y relevo

El NOC trabaja por **turnos** (*shifts*): siempre hay alguien despierto mirando las pantallas, las 24 horas, como Daniela en el turno de noche. Cómo se organizan esos turnos, sus niveles y su relevo es tema del capítulo 12. Este capítulo se ocupa de la otra mitad: la **guardia** (*on-call*), las personas que no están en el NOC pero tienen que estar disponibles para atender lo que el NOC no puede resolver. Rodrigo no pasa la noche en la central; duerme en su casa, con el celular de guardia cargado, a menos de media hora de una computadora y con acceso remoto a la red.

Las guardias se organizan en una **rotación** (*rotation*): una lista de personas que se turnan, casi siempre por semanas. En cada dominio hay una guardia **primaria**, que recibe el primer aviso, y una **secundaria**, que la cubre si no contesta o si el incidente necesita dos personas. Un esquema común es que la secundaria de esta semana sea la primaria de la siguiente: así llega con contexto.

Para el sistema de notificaciones, la rotación es un **dato**: un calendario que responde a cada momento la pregunta «¿quién está de guardia ahora en transporte?». Las reglas de ruteo no dicen «avisar a Rodrigo»; dicen «avisar a la guardia primaria de transporte», y el calendario dice que esta semana es Rodrigo. Cuando alguien cambia un día con un compañero o se enferma, se registra un **reemplazo** (*override*) en el calendario, y las alarmas lo siguen solas. Si el cambio se arregla por un chat y nadie lo carga, a las tres de la mañana el sistema llama al que ya no está de guardia.

*Diagrama: **Una semana de guardias.** Siete columnas, de lunes a domingo. Arriba, los turnos del NOC, siempre cubiertos. Debajo, las dos filas de guardia de transporte: Rodrigo en la primaria toda la semana y la secundaria en la fila de abajo; el jueves aparece un reemplazo, marcado con otro color, porque la secundaria cambió su día con un compañero. Debajo, Beatriz como jefa de turno de guardia para incidentes mayores. Las marcas rojas son las alarmas de la semana que despertaron a alguien: solo dos, el miércoles a las 00:14 y el jueves a las 03:00. Las grises son las que llegaron al NOC sin despertar a nadie. El rombo del lunes a las 09:00 es el relevo de la guardia.* ([ver el diagrama](https://aaramirez.github.io/nms/08-notificaciones-y-guardias.html#08-diagrama-4))

La guardia cansa, y una guardia cansada atiende peor. Por eso los operadores serios miden la **carga de guardia**: cuántas veces se despertó a alguien, a qué hora y cuántas de esas veces la alarma exigía de verdad una acción. El libro de **SRE** (*Site Reliability Engineering*, ingeniería de confiabilidad de sitios) de Google, que recoge cómo trabajan sus equipos de guardia, propone como límite unos dos incidentes por turno de guardia de doce horas, para que cada uno pueda atenderse bien y analizarse después. Las guardias también se compensan, con pago o con descanso, y se reparten entre suficientes personas para que a cada una le toque cada varias semanas.

El **relevo** (*handover*) de la guardia, cuando termina la semana de uno y empieza la del otro, se hace con una lista corta y por escrito:

- Alarmas e incidentes abiertos, con su estado y quién los tiene.
- Mantenimientos programados para la semana que empieza (capítulo 12).
- Problemas que se repitieron y que pueden volver a sonar.
- Cambios en las reglas o en el calendario.
- Una **prueba de guardia**: el sistema le manda un aviso de prueba a la persona que entra, y ella lo reconoce. Así se confirma que su teléfono, su app y su número están bien cargados antes de que haga falta.

## Agrupar y silenciar para no despertar a nadie por ruido

Una guardia que recibe cuarenta avisos en una noche deja de leerlos. Es la **fatiga de alarmas** del capítulo 6, en su versión más cara: la que despierta a alguien. El sistema de notificaciones tiene tres herramientas para evitarla, que se suman a la correlación del capítulo 7.

**Agrupar** (*grouping*). En vez de mandar un aviso por cada alarma, el sistema junta en un solo mensaje las que comparten ciertas etiquetas, por ejemplo la misma causa o la misma central. Lo hace con tres tiempos. Espera unos segundos antes del primer aviso, para que lleguen las alarmas hermanas (en Alertmanager, `group_wait`, por omisión 30 segundos). Manda las novedades del grupo a lo sumo cada tantos minutos (`group_interval`, 5 minutos). Y recuerda que el grupo sigue abierto cada varias horas (`repeat_interval`, 4 horas). El miércoles, los 3.000 eventos de la central Sur se convierten en una alarma raíz y muchos síntomas, y el guardia recibe un solo aviso: «Corte troncal Sur–centro de datos: 1 causa, unas 300 alarmas asociadas, impacto masivo».

**Inhibir** (*inhibition*). Mientras una alarma está activa, se callan las notificaciones de otras que dependen de ella. Si el enlace troncal de la central Sur está caído, no tiene sentido avisar por cada OLT de esa central que dejó de responder: se sabe por qué. La inhibición usa el mapa de dependencias del capítulo 2. Las alarmas inhibidas siguen existiendo y se ven en la pantalla del NOC; lo único que no hacen es mandar avisos.

**Silenciar** (*silencing*). Durante un mantenimiento planificado, las alarmas esperadas de los equipos que se tocan no notifican a nadie. El capítulo 6 explicó cómo se silencian en el NMS; en el sistema de notificaciones, el silencio tiene la misma regla de oro: **siempre con hora de fin**. Un silencio sin vencimiento es una alarma apagada para siempre.

*Diagrama: **Del ruido a un aviso.** Cuatro barras de arriba abajo, una por etapa, con el número del miércoles a las 00:14 a la derecha. Eventos que llegan al NMS: más de 3.000. Alarmas que abre el motor después de deduplicar y aplicar umbrales: unas 300. Alarmas que notifican después de correlacionar e inhibir: 1. Avisos que reciben las personas después de agrupar: 2, uno para Rodrigo y uno para Beatriz. Las barras están en escala logarítmica: cada marca es diez veces menos que la anterior. Debajo, en gris, lo que habría pasado sin las tres herramientas: unos 300 avisos a cada persona de la lista.* ([ver el diagrama](https://aaramirez.github.io/nms/08-notificaciones-y-guardias.html#08-diagrama-5))

La herramienta más importante no es técnica: es **revisar el ruido**. Una vez por semana, alguien del NOC mira todas las notificaciones que despertaron a una persona y se pregunta, de cada una, si exigía una acción a esa hora. Si no la exigía, se cambia la regla: se baja la severidad, se mueve al horario hábil o se agrupa con otra. En cada revisión, la guardia duerme un poco mejor y las alarmas que quedan pesan más.

> **Un caso real.** Un operador FTTH de la región tenía configurado que cada alarma crítica mandara un SMS a todo el equipo de ingeniería, unas quince personas, «para que nadie se pierda nada». Durante un corte grande, cada una recibió cientos de mensajes en una hora; varias apagaron el teléfono para poder dormir, y a la mañana siguiente nadie sabía con certeza quién había atendido el corte ni a qué hora. El operador cambió a una rotación de guardia primaria y secundaria por dominio, con un solo aviso agrupado por causa y reconocimiento obligatorio. Los avisos nocturnos bajaron a unos pocos por semana, y cada uno quedó con un nombre y una hora. La lección: avisar a todos es una forma de no avisar a nadie.

## Herramientas de guardias del mercado como ejemplos

Casi todo lo de este capítulo puede hacerlo el propio NMS. **Zabbix**, por ejemplo, tiene «acciones» con pasos de escalamiento: el paso 1 manda un correo, el paso 2, a los quince minutos, un mensaje a otro grupo, y así. **LibreNMS** tiene reglas de alerta y «transportes» hacia correo, chat y otros servicios. Y **Alertmanager**, en el mundo de Prometheus, se dedica justamente a rutear, agrupar, inhibir y silenciar.

Lo que estos sistemas suelen hacer peor es la parte humana: calendarios de guardia con reemplazos, llamadas de voz, reconocer desde el celular, reportes de carga por persona. Para eso existen las **plataformas de gestión de guardias** (*on-call management*), que reciben las alarmas de uno o varios NMS y se ocupan de que lleguen a una persona. Algunos ejemplos públicos del mercado, sin que ninguno sea «el que usa» un operador en particular:

- **PagerDuty**, una de las más conocidas, con políticas de escalamiento, calendarios y app con alertas críticas.
- **Opsgenie**, de Atlassian, que su fabricante está integrando dentro de Jira Service Management.
- **Splunk On-Call** (antes VictorOps), **iLert** y **Squadcast**, con funciones parecidas.
- Del lado del código abierto, **Alertmanager** para el ruteo y la agrupación, combinado con servicios de mensajería como **ntfy** o con la propia app de chat del equipo.

Todas funcionan con la misma arquitectura de la figura del principio, y se conectan con el NMS de la misma forma: el NMS les hace un pedido HTTP con la alarma en **JSON** (*JavaScript Object Notation*, notación de objetos de JavaScript), un formato de texto con campos con nombre, y la plataforma devuelve el reconocimiento por el mismo camino. Así se vería el aviso del miércoles al salir del NMS:

```
POST /v1/alertas HTTP/1.1
Content-Type: application/json

{
  "alarma": "enlace troncal caido",
  "estado": "activa",
  "severidad": "critica",
  "etiquetas": {"dominio": "transporte", "central": "sur", "impacto": "masivo", "clientes": 12000},
  "inicio": "00:14:03",
  "causa_correlacionada": true,
  "alarmas_asociadas": 300,
  "enlace": "nms.ejemplo.com/alarmas/482113"
}
```

A la hora de elegir, las preguntas que importan son pocas: ¿llama de verdad por teléfono en el país del operador?, ¿la app suena con el teléfono en silencio?, ¿se puede reconocer sin abrir una computadora?, ¿el calendario acepta reemplazos fáciles?, ¿cuánto cuesta por persona de guardia?, y ¿qué pasa si la plataforma misma se cae? El capítulo 13 vuelve sobre esa última, porque el sistema que avisa también hay que vigilarlo.

> **En la práctica.** Si trabajas en atención al cliente, el aviso que te llega en un incidente mayor, como el del miércoles, sale de estas mismas reglas: una rama del árbol manda a tu área un resumen sin detalles técnicos («falla masiva en la zona Sur, en revisión, próxima actualización en 30 minutos»). Cómo se usa ese aviso para responder llamadas está en el curso [Cómo funciona un call center](https://aaramirez.github.io/call-center/temario.html). Si trabajas en ingeniería y vas a entrar a una rotación de guardia, pide tres cosas antes de tu primera semana: la prueba de guardia en tu teléfono, la lista de reglas que te pueden despertar y el último relevo por escrito.

Este capítulo cierra la parte de alarmas con una idea simple: **cada alarma importante tiene un dueño, un plazo y un siguiente nivel si el plazo vence.** Sin dueño, la alarma es de todos y de nadie; sin plazo, nadie sabe cuándo preocuparse; sin siguiente nivel, un teléfono en silencio deja a dos mil clientes esperando hasta la mañana.

### Pruébate

- **¿Qué diferencia hay entre una alarma y una notificación?**
  Respuesta: La alarma vive en el NMS, con su severidad y su ciclo de vida. La notificación es el mensaje que sale hacia una persona para que se entere; una alarma puede producir varias o ninguna.
- **¿Por qué un correo no sirve para una alarma crítica a las tres de la mañana?**
  Respuesta: Porque nadie lo lee hasta que se despierta y abre la computadora, y porque no permite reconocer. Para lo crítico de noche se usan canales que despiertan y que permiten decir «lo tengo»: la app de guardias con alerta crítica o la llamada automática.
- **¿Qué detiene el escalamiento: reconocer o resolver?**
  Respuesta: Reconocer. Al reconocer, la alarma tiene dueño y deja de buscar a otra persona. El reloj de la resolución sigue corriendo, y si pasa mucho tiempo sin novedades puede haber un escalamiento por resolución hacia la jefatura.
- **¿Por qué las reglas dicen «la guardia primaria de transporte» y no «Rodrigo»?**
  Respuesta: Porque quién está de guardia cambia cada semana y con cada reemplazo. Las reglas apuntan al rol y el calendario de guardias dice qué persona lo cubre en cada momento.
- **El miércoles llegaron más de 3.000 eventos. ¿Qué tres herramientas del sistema de notificaciones evitan que Rodrigo reciba miles de avisos?**
  Respuesta: Agrupar (un solo aviso por causa), inhibir (callar las alarmas que dependen del enlace caído) y, en los mantenimientos, silenciar con hora de fin. Todo eso se suma a la correlación del NMS.
- **¿Para qué sirve la prueba de guardia en el relevo?**
  Respuesta: Para confirmar, antes de que haga falta, que el teléfono, la app y el número de la persona que entra reciben los avisos y que ella sabe reconocerlos.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo funcionan las «alertas críticas» de iOS y Android, que suenan aunque el teléfono esté en silencio, y por qué Apple exige un permiso especial para usarlas?
   Pista: busca «iOS critical alerts entitlement».
2. ¿Qué es un SMSC y por qué un SMS puede llegar con minutos de retraso o no llegar?
   Pista: busca «SMSC store and forward».
3. ¿Cómo convierte un sistema de llamadas automáticas un texto en voz y cómo detecta que la persona marcó «1»?
   Pista: busca «text-to-speech» y «DTMF».
4. ¿Qué dicen las leyes laborales de tu país sobre la disponibilidad fuera del horario de trabajo y su compensación?
   Pista: busca «guardias pasivas» o «tiempo de disponibilidad» junto con el nombre de tu país.
5. ¿Por qué un webhook debería firmarse o autenticarse, y qué podría hacer alguien que lo imite?
   Pista: busca «webhook HMAC signature».

### Para saber más

- [Being On-Call, del libro Site Reliability Engineering de Google (inglés)](https://sre.google/sre-book/being-on-call/) · lectura
- [Alertmanager: agrupación, inhibición y silencios (documentación de Prometheus, inglés)](https://prometheus.io/docs/alerting/latest/alertmanager/) · referencia
- [Guía pública de respuesta a incidentes de PagerDuty (inglés)](https://response.pagerduty.com/) · lectura
- [Publicar notificaciones con ntfy (inglés)](https://docs.ntfy.sh/publish/) · herramienta
- [El NOC, capítulo 31 de Cómo funciona un telco](https://aaramirez.github.io/telco/31-el-noc.html) · lectura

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

---

# El ticket: del aviso a la solución

*Una alarma dice que algo pasa; un ticket dice quién se ocupa, desde cuándo, con qué plazo y cómo terminó. Este capítulo sigue los tickets de la semana del NOC de Fibra Ejemplo, desde el que abre el NMS solo hasta el ticket padre que reúne cuarenta llamadas de un mismo corte.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/nms/11-tickets.html.

Miércoles, 00:22. Hace ocho minutos que una retroexcavadora cortó la fibra troncal que une la central Sur de Fibra Ejemplo con el centro de datos. El NMS ya redujo la tormenta de 3.214 eventos a una sola causa (el capítulo 7 cuenta cómo) y Daniela, la operadora del turno de noche, ya sabe qué pasó. Pero en el centro de atención el teléfono empieza a sonar. Un cliente de Los Pinos dice que se quedó sin Internet en medio de una película. Otro, dos calles más allá, dice lo mismo. Al cuarto de hora ya son quince.

Si cada agente abre un caso nuevo para cada llamada, el NOC recibe quince investigaciones de un problema que ya está investigando, y cada agente le pide a cada cliente que reinicie su router, que no tiene nada que ver. Si en cambio existe **un** expediente del corte, y cada llamada se cuelga de él, el agente ve en su pantalla «falla masiva en su zona» y el cliente cuelga en un minuto sabiendo qué pasa.

Ese expediente se llama **ticket**. Este capítulo explica qué es, cómo nace, cómo se agrupan los de un corte y cómo se cierra, con los tickets de la semana del NOC que recorre el curso.

## Incidente, problema y cambio, en palabras simples

> **Imagínalo así.** Piensa en la guardia de un hospital. Llega un paciente con fiebre: lo atienden, le bajan la fiebre y se va a casa. Eso es apagar el incendio. Si en una semana llegan treinta pacientes del mismo barrio con la misma fiebre, alguien tiene que preguntarse por qué: ¿el agua? Esa investigación no cura a nadie esa noche, pero evita los próximos treinta. Y si resulta que es el agua, la solución es cambiar una cañería, una obra que se planifica, se aprueba y se hace con cuidado para no dejar sin agua a todo el barrio.

Un **ticket** (*ticket*, también «caso» o «expediente») es un registro con número que dice qué pasó, a quién le pasó, quién lo tiene, en qué estado está, qué plazo tiene y qué se hizo. Todo lo que el NOC hace queda escrito en uno. La forma más usada de ordenarlos viene de **ITIL** (*Information Technology Infrastructure Library*, biblioteca de infraestructura de tecnologías de la información), un conjunto de buenas prácticas para operar servicios de tecnología. ITIL distingue tres clases de ticket, que son las tres partes de la analogía:

- **Incidente** (*incident*): una interrupción o una degradación del servicio que hay que **restablecer** cuanto antes. El paciente con fiebre. La meta es que el cliente vuelva a tener servicio, aunque la causa de fondo quede pendiente.
- **Problema** (*problem*): la **causa de fondo** de uno o varios incidentes, la que hay que encontrar para que no se repitan. La pregunta por el agua. La meta no es la rapidez sino que no vuelva a pasar.
- **Cambio** (*change*): una modificación planificada de la red o de un sistema: agregar un enlace, cambiar una tarjeta, actualizar el software de una OLT. La cañería nueva. La meta es hacerlo sin romper nada.

La semana del NOC de Fibra Ejemplo tiene los tres. El lunes a las 21:40, el enlace de subida de la `OLT-NORTE-3` hacia el router de agregación `AGR-NORTE-1` llega al 96 %: es un incidente de rendimiento, el `INC-24081`, que se mitiga esa noche moviendo parte del tráfico. Pero ingeniería ve que el enlace se llena todas las noches desde hace un mes: eso es un problema, el `PRB-0409`, cuya causa es simple, la OLT creció y su enlace no. La solución es un cambio, el `CHG-1187`: agregar un segundo enlace de subida en una ventana de mantenimiento (capítulo 12).

*Diagrama: **Incidente, problema y cambio.** Tres columnas de izquierda a derecha. A la izquierda, los incidentes del enlace saturado de la `OLT-NORTE-3`: varias noches seguidas con el mismo aviso, cada uno con su ticket que se restablece y se cierra. Al centro, el problema `PRB-0409`, que junta esos incidentes y pregunta por la causa: la OLT creció y su enlace de subida no. A la derecha, el cambio `CHG-1187`, el segundo enlace, que se planifica, se aprueba y se hace en una ventana. Debajo de cada columna, la pregunta que responde: «¿cómo vuelve el servicio?», «¿por qué pasa?» y «¿cómo lo arreglamos sin romper nada?».* ([ver el diagrama](https://aaramirez.github.io/nms/11-tickets.html#11-diagrama-1))

La distinción parece burocrática, pero cambia lo que se mide. Un incidente se mide por cuánto tardó en volver el servicio; un problema, por cuántos incidentes evitó; un cambio, por si salió bien a la primera. Un NOC que solo maneja incidentes vive apagando el mismo incendio todas las noches.

## Tickets automáticos desde una alarma

¿Quién abre el ticket? Puede abrirlo una persona: un agente de atención cuando llama un cliente, o un operador del NOC cuando ve algo raro. Pero la mayoría de los tickets del NOC los abre **el propio NMS**, sin que nadie escriba nada.

El mecanismo es una regla en el motor de alarmas: «si se activa una alarma de tal tipo y tal severidad, y sigue activa después de tantos minutos, abre un ticket en la mesa de ayuda». La **mesa de ayuda** (*service desk*) es el sistema donde viven los tickets. El NMS le habla por su **API** (*Application Programming Interface*, interfaz de programación de aplicaciones), la puerta que un programa ofrece para que otros programas le pidan cosas: le manda un pedido con el equipo, la alarma, la severidad y la hora, y la mesa le devuelve el número del ticket nuevo. El NMS guarda ese número junto a la alarma, para que la historia quede unida.

El viaje completo tiene más pasos de los que parece:

1. El NMS detecta la condición y activa la alarma (capítulo 6).
2. La correlación la marca como causa o como síntoma (capítulo 7). **Solo las causas abren ticket**; los síntomas se cuelgan de la causa.
3. La regla espera un rato corto, por ejemplo tres minutos, por si la alarma se despeja sola: un enlace que parpadea no merece un ticket.
4. El NMS pide el ticket a la mesa de ayuda por su API. Si ya hay un ticket abierto para la misma alarma, en vez de abrir otro **le agrega una nota**: es la deduplicación del capítulo 6, aplicada a los tickets.
5. La mesa de ayuda asigna el ticket a una cola (NOC, transmisión, energía) según el tipo de equipo, y notifica al guardia (capítulo 8).
6. Cuando la alarma se despeja, el NMS se lo dice a la mesa, que pasa el ticket a «resuelto». **No lo cierra solo**: alguien confirma que el servicio volvió y anota la causa.

*Diagrama: **Un ticket automático, de la alarma al cierre.** Cuatro participantes arriba: el equipo, el NMS, la mesa de ayuda y el NOC; el tiempo corre hacia abajo. ① El equipo deja de responder o manda un aviso. ② El NMS activa la alarma, la correlaciona y espera unos minutos. ③ El NMS pide el ticket por la API y ④ la mesa le devuelve su número. ⑤ La mesa asigna el ticket a la cola del NOC y avisa al guardia, que ⑥ lo reconoce. ⑦ Cuando la alarma se despeja, el NMS lo informa y ⑧ la mesa pasa el ticket a resuelto. ⑨ El operador confirma el servicio, anota la causa y cierra. A la derecha, las fases: detectar, registrar, atender y cerrar.* ([ver el diagrama](https://aaramirez.github.io/nms/11-tickets.html#11-diagrama-2))

No toda alarma merece ticket. El martes a las 14:05, la ONT de la casa 1203 manda su **último aviso** (*dying gasp*, «último aliento»), el mensaje que alcanza a enviar cuando se queda sin energía. Es un solo cliente, la causa casi seguro está dentro de su casa y el NOC no puede hacer nada. Abrir un ticket del NOC sería ruido. Lo útil es que el evento quede registrado **en la ficha del cliente**: si llama, el agente verá «último aviso a las 14:05, sin energía» y sabrá qué preguntar. Esa misma tarde el cliente llama: un interruptor de su casa había saltado. El agente abre un ticket individual, el `INC-24102`, lo resuelve por teléfono y lo cierra con la causa «energía en el domicilio».

La regla general: **el NMS abre tickets por lo que el operador tiene que hacer algo**, y deja registrado todo lo demás para que esté a mano cuando alguien pregunte.

> **Un caso real.** Un operador FTTH de la región conectó su NMS a la mesa de ayuda con una regla simple: toda alarma crítica abre un ticket. La primera noche de un corte de fibra abrió más de doscientos, uno por cada ONT sin luz, y el turno pasó la madrugada cerrándolos a mano en vez de atender el corte. La regla se cambió por dos: solo la alarma marcada como causa abre ticket, y las demás se agregan como notas al ticket de su causa. Desde entonces, un corte de un puerto PON abre un ticket, no doscientos.

## El ticket masivo y los tickets de los clientes que llaman

Volvamos a la madrugada del miércoles. El NMS abrió a las 00:16 el ticket `INC-24117`, «central Sur aislada: caídos los dos enlaces hacia el centro de datos». Es un **ticket masivo** (*major ticket* o *master ticket*, ticket padre): el que representa la causa y del que cuelgan todos los demás.

Los clientes no saben nada de eso. Llaman, y cada llamada entra por el centro de atención, donde un agente abre un ticket para registrarla: es un **ticket hijo** (*child ticket*). La clave es que ese ticket hijo no se investiga por su cuenta: se **vincula** al padre. Para eso, la pantalla del agente consulta la mesa de ayuda con el dato que identifica dónde está el cliente: su central, su OLT, su puerto PON. Si hay un ticket masivo abierto que cubre esa zona, se lo muestra.

Lucía, la agente de atención que toma una de esas llamadas, ve en su pantalla un recuadro rojo: «Falla masiva `INC-24117` en la central Sur, desde las 00:14. Causa probable: corte de fibra. Hora de solución: en evaluación. Próxima actualización: 01:00». No le pide al cliente que reinicie nada. Le dice qué pasó, que todavía no hay hora de solución y que recibirá un aviso cuando vuelva el servicio. Vincula el ticket hijo al padre y cuelga en un minuto.

*Diagrama: **Un corte, un ticket padre.** Arriba, el ticket masivo `INC-24117` de la central Sur, con su causa, su estado y la hora de la próxima actualización. De él cuelgan los tickets hijos de los clientes que llaman, cada uno con su hora y su central. A la izquierda, lo que pasa sin padre: cada llamada se vuelve una investigación separada que llega al NOC. A la derecha, lo que pasa con padre: cuando el padre se resuelve, los hijos se resuelven con él y cada cliente recibe el aviso. Abajo, tres llamadas de esa noche desde fuera de la central Sur: no se vinculan, porque su problema es otro.* ([ver el diagrama](https://aaramirez.github.io/nms/11-tickets.html#11-diagrama-3))

El ticket padre resuelve tres cosas a la vez:

- **El NOC investiga una vez.** Cuarenta llamadas son cuarenta registros, pero una sola investigación.
- **El cierre es en cascada.** Cuando el padre se resuelve, la mesa de ayuda resuelve todos sus hijos y dispara el aviso a cada cliente que llamó.
- **El impacto se mide.** La cantidad de hijos dice cuánto dolió la falla. Una caída a medianoche con cuarenta llamadas en media hora es grande; la misma caída sin llamadas quizá afectó a pocos.

Hay un riesgo: vincular de más. De las cuarenta llamadas de esa media hora, tres venían de otras centrales: una clienta de la central Norte con un problema de Wi-Fi, un cliente de la central Este al que se le había soltado un cable y otro de la central Oeste con la luz roja encendida en su ONT. Si el agente los cuelga del padre «porque hay una falla grande», nadie los atiende y, cuando el padre se cierre, recibirán un aviso de «servicio restablecido» de algo que nunca tuvieron. Por eso la vinculación se hace **por zona**, no por intuición: la pantalla compara la ubicación del cliente con la zona del ticket masivo.

La pantalla del agente, la central telefónica que avisa con un mensaje grabado y los demás canales son el tema de [Cómo funciona un call center](https://aaramirez.github.io/call-center/temario.html); aquí importa lo que ve el NOC.

> **Laboratorio interactivo: Ticket padre e hijos**
>
> Llegan cuarenta llamadas durante el corte del miércoles. Elige cómo trabaja la mesa: sin ticket padre, con padre y vinculación a mano, o con padre y vinculación automática por zona. Mueve el reloj de la noche y mira cuántas investigaciones llegan al NOC, cuánto tiempo gastan los agentes y qué ve Lucía en su pantalla cuando eliges una llamada. Fíjate en las tres llamadas que no son del corte.
>
> Los tiempos por llamada son de ejemplo: unos 8 minutos cuando el agente no sabe de la falla (pide reiniciar, prueba y abre un caso) y unos 2 minutos cuando la pantalla le muestra el ticket masivo.
>
> Se usa en la página: https://aaramirez.github.io/nms/11-tickets.html#11-lab-1

## Estados, prioridades y plazos

Un ticket no está «abierto» o «cerrado» sin más: pasa por estados, y cada estado dice quién tiene que mover la pelota. Los nombres cambian entre herramientas, pero casi todas usan estos:

| Estado | Qué significa | Quién tiene la pelota |
|---|---|---|
| Nuevo | Recién creado, nadie lo tomó | La cola del NOC |
| Asignado | Tiene un responsable | Esa persona |
| En curso | Alguien está trabajando en él | Esa persona |
| En espera | Falta algo que no depende del NOC: el cliente, un proveedor, la empresa eléctrica | Un tercero |
| Resuelto | El servicio volvió | El que confirma |
| Cerrado | Confirmado, con causa anotada; ya no se toca | Nadie |

*Diagrama: **El ciclo de vida de un ticket.** Seis estados en fila, de nuevo a cerrado, unidos por flechas: nuevo, asignado, en curso, resuelto y cerrado, con «en espera» colgando de «en curso» y volviendo a él. Sobre cada flecha, quién la mueve: la mesa al asignar, el técnico al empezar, el NMS cuando la alarma se despeja, el operador al confirmar. Una flecha punteada vuelve de «resuelto» a «en curso»: el ticket se reabre si el cliente dice que sigue sin servicio. Debajo, una barra con el reloj del plazo: corre en verde en los estados del NOC y se detiene, en gris, mientras el ticket está en espera.* ([ver el diagrama](https://aaramirez.github.io/nms/11-tickets.html#11-diagrama-4))

La **prioridad** dice qué se atiende primero. No se elige a ojo: se calcula con dos preguntas. **Impacto** (*impact*): ¿a cuántos clientes o servicios afecta? **Urgencia** (*urgency*): ¿qué tan rápido empeora, o qué tan crítico es lo afectado? La combinación da la prioridad, de P1 (la más alta) a P4. Un ejemplo de tabla, con plazos internos de un operador inventado:

| Prioridad | Ejemplo de la semana | Respuesta | Restablecer |
|---|---|---|---|
| P1 | La central Sur aislada (miércoles) | 15 min | 4 h |
| P2 | Un barrio sin energía, 340 ONT (viernes) | 30 min | 8 h |
| P3 | Un enlace al 96 % (lunes) | 2 h | 24 h |
| P4 | Un cliente sin servicio por su propia luz (martes) | 8 h | 72 h |

Esos plazos son el **acuerdo de nivel operativo** interno: lo que el NOC se compromete a cumplir. Un cliente empresa puede tener además un **SLA** (*Service Level Agreement*, acuerdo de nivel de servicio) por contrato. La Farmacia Las Acacias, por ejemplo, tiene reparación en 8 horas: si llama el jueves porque navega lento, su ticket hereda ese plazo aunque la tabla diga 24 horas para un P3. Manda el plazo más corto. El cálculo de la disponibilidad contractual y las penalidades es del OSS, en el capítulo [Gestión de servicio](https://aaramirez.github.io/oss/10-gestion-de-servicio.html) de su curso.

El reloj del plazo tiene una regla que genera muchas discusiones: **se detiene mientras el ticket está en espera de un tercero**. El viernes a las 19:30 se corta la luz en un barrio de la central Lago y 340 ONT de la `OLT-LAGO-2`, repartidas en 12 puertos PON, mandan su último aviso a la vez. El NOC abre el `INC-24166`, confirma con la empresa eléctrica que se quemó un transformador y pasa el ticket a «en espera». La luz vuelve a las 04:10 del sábado: más de ocho horas después. Si el reloj no se detuviera, el ticket vencería un plazo que el NOC no podía cumplir. Pero si se detiene sin control, cualquier ticket incómodo termina «en espera». Por eso cada pausa lleva su motivo y queda registrada.

> **Laboratorio interactivo: Reloj del plazo**
>
> Cinco tickets de la semana, cada uno con su prioridad y su historia. Cambia la prioridad de cada uno, decide si el reloj se detiene en espera y mueve la demora del turno: el tiempo que tarda el NOC en tomar un ticket una noche cargada. Mira qué tickets vencen su plazo y por cuánto.
>
> Plazos internos de ejemplo. Respuesta: P1 15 min, P2 30 min, P3 2 h, P4 8 h. Restablecer: P1 4 h, P2 8 h, P3 24 h, P4 72 h. Si el cliente tiene contrato, manda el plazo más corto.
>
> Se usa en la página: https://aaramirez.github.io/nms/11-tickets.html#11-lab-2

### Práctica (en la terminal): Lee tickets reales de un servicio público

Muchas empresas publican sus incidentes en una **página de estado** (*status page*), y esas páginas tienen una API que entrega los mismos datos en **JSON** (*JavaScript Object Notation*, notación de objetos de JavaScript), un formato de texto con campos con nombre. Vas a leer los últimos incidentes de GitHub como si fueran tickets: solo lees, no cambias nada. En macOS y Linux necesitas Python 3, que casi siempre viene instalado.

```
# Windows (PowerShell)
(Invoke-RestMethod https://www.githubstatus.com/api/v2/incidents.json).incidents | Select-Object -First 8 impact,status,created_at,resolved_at,name | Format-Table
(Invoke-RestMethod https://www.githubstatus.com/api/v2/incidents.json).incidents[0].incident_updates | Select-Object status,created_at,body | Format-List

# macOS y Linux
curl -s https://www.githubstatus.com/api/v2/incidents.json | python3 -c "import sys,json;[print(i['impact'],i['status'],i['created_at'],i['resolved_at'],i['name']) for i in json.load(sys.stdin)['incidents'][:8]]"
curl -s https://www.githubstatus.com/api/v2/incidents.json | python3 -c "import sys,json;[print(u['status'],u['created_at'],u['body'][:90]) for u in json.load(sys.stdin)['incidents'][0]['incident_updates']]"
```

1. El primer comando lista los últimos ocho incidentes: su impacto, su estado, cuándo se abrieron y cuándo se resolvieron. Calcula a ojo cuánto duró cada uno.
2. El segundo muestra la historia del más reciente: cada actualización con su estado y su hora, de la última a la primera.
3. Compara el impacto (`none`, `minor`, `major`, `critical`) con la duración: ¿los críticos duran más o menos que los menores?

**Qué observar:** cada incidente es un ticket: tiene número, impacto (su prioridad), estados con nombre (`investigating`, `identified`, `monitoring`, `resolved`) y una hora para cada cambio de estado. Con `created_at` y `resolved_at` ya puedes calcular cuánto tardó en resolverse, que es el indicador del capítulo 12. Los incidentes cambian todos los días, así que tu lista será distinta de la de otra persona. Lo que no vas a ver es la parte interna: a quién se asignó y qué ticket de problema se abrió después. Eso queda en la mesa de ayuda.

## Diagnosticar y escalar a campo

Con el ticket asignado, empieza el diagnóstico. El operador del NOC junta pruebas sin moverse de su silla: las alarmas del equipo y de sus vecinos en la topología (capítulo 2), las gráficas de tráfico y de potencia óptica (capítulo 9), los registros del equipo (capítulo 4) y, si hace falta, pruebas a distancia como un ping desde el router del core o una lectura de la OLT. Todo lo que encuentra va al ticket como nota, con su hora. Una nota buena dice qué se miró, qué se vio y qué se descarta: «ping desde `CORE-1` y `CORE-2` hacia `AGR-SUR-1`: sin respuesta por las dos rutas. Descartado un problema de un solo enlace».

Cuando el NOC no alcanza, **escala** (*escalation*). Hay dos direcciones:

- **Escalamiento funcional**: el ticket pasa a quien sabe más de ese tema. Del operador al ingeniero de guardia (Rodrigo, en el curso), de él al especialista de transmisión o al fabricante del equipo.
- **Escalamiento jerárquico**: se avisa a una jefatura porque el incidente es grande o lleva demasiado tiempo. Beatriz, la jefa de turno, recibe ese aviso en los incidentes mayores.

Cuando la causa está en la calle, hace falta una persona en el lugar: una fibra cortada, una caja abierta, una batería agotada en un gabinete. Ahí el ticket del NOC pide una **orden de trabajo** (*work order*): el pedido formal para que una cuadrilla vaya, con la dirección, lo que se sabe y lo que hay que llevar. La orden no la maneja el NOC: la crea y la sigue el OSS, que agenda, despacha y recibe el cierre del técnico. El NOC solo necesita dos cosas de ella: que el número de la orden quede en el ticket y que el ticket se entere cuando la orden se cierra. Los detalles del despacho están en el capítulo [Fuerza de campo](https://aaramirez.github.io/oss/09-fuerza-de-campo.html) del curso OSS y en [Gestión de servicio en campo](https://aaramirez.github.io/gestion-de-servicio-en-campo/temario.html).

*Diagrama: **Escalar a campo.** Cinco participantes: el NOC, la mesa de ayuda, el OSS, la cuadrilla y el NMS; el tiempo corre hacia abajo. ① El NOC concluye que la causa está en la calle y lo anota en el ticket. ② La mesa de ayuda pide una orden de trabajo al OSS con la ubicación y lo que se sabe. ③ El OSS devuelve el número de la orden, que queda en el ticket. ④ El OSS despacha la cuadrilla. ⑤ La cuadrilla repara y cierra la orden con fotos y mediciones. ⑥ El NMS ve que los enlaces suben y despeja las alarmas. ⑦ El OSS avisa a la mesa que la orden se cerró, y ⑧ el NOC confirma el servicio y pasa el ticket a resuelto. A la derecha, las fases: diagnosticar, pedir, reparar y confirmar.* ([ver el diagrama](https://aaramirez.github.io/nms/11-tickets.html#11-diagrama-5))

Un detalle que ahorra horas: **la orden debe llevar lo que el NOC ya sabe**. En la madrugada del miércoles, Rodrigo pidió una medición con **OTDR** (*Optical Time-Domain Reflectometer*, reflectómetro óptico en el dominio del tiempo) desde la central Sur, que ubicó el corte del cable a 4,8 km. Esa distancia, puesta en el mapa de la ruta, apuntaba a una obra vial. La cuadrilla no tuvo que buscar: fue directo.

## Cerrar con causa raíz

Cerrar un ticket no es apretar un botón. Un cierre bien hecho tiene cuatro partes:

1. **Confirmación del servicio**: no basta con que la alarma se despeje. El operador mira que las sesiones de los clientes volvieron en el BNG y que el tráfico recuperó su nivel normal. En un ticket individual, se confirma con el cliente.
2. **Código de causa** (*cause code*): una categoría elegida de una lista fija, como «corte de fibra por terceros», «falla de energía comercial», «falla de hardware», «configuración» o «sin falla encontrada». La lista fija permite contar después.
3. **Descripción de la solución**: qué se hizo, en lenguaje que otro entienda dentro de seis meses.
4. **Vínculos**: al ticket padre o a los hijos, a la orden de trabajo, al problema si se abrió uno, al cambio si hizo falta.

El código de causa parece un trámite, pero es la materia prima de la gestión de problemas. Si en un trimestre los cortes de fibra por terceros suman el 40 % de los minutos sin servicio, hay una conversación que tener con las obras viales de la ciudad. Si «sin falla encontrada» crece, quizá el diagnóstico está fallando. Y si nadie elige bien el código, esas preguntas no tienen respuesta.

El ticket `INC-24117` se cerró a las 04:10 con causa «corte de fibra por terceros» y una nota: «los dos enlaces hacia el centro de datos van por el mismo cable». Esa nota abrió el problema `PRB-0412`. El incidente terminó esa madrugada; el problema sigue abierto hasta que la central Sur tenga dos caminos que no puedan cortarse con un mismo golpe. El capítulo 12 cuenta la noche completa y la reunión donde se decidió eso.

> **En la práctica.** Si trabajas en atención, antes de abrir un ticket mira si el cliente está dentro de una falla masiva y vincúlalo: te ahorra la conversación del reinicio y le asegura el aviso cuando vuelva el servicio. Si trabajas en el NOC, escribe notas que otro pueda seguir a las tres de la mañana y elige el código de causa con cuidado. Si trabajas en gerencia o en finanzas, pide los tickets agrupados por código de causa: dicen dónde se pierden las horas sin servicio y qué problema conviene atacar primero.

## Herramientas como ejemplos: GLPI, Jira Service Management y osTicket

Las mesas de ayuda del mercado hacen todo lo de este capítulo con nombres distintos. Tres ejemplos públicos muestran el abanico:

- **GLPI** es de código abierto y combina tickets con inventario de equipos. Tiene tickets padre e hijo, plazos por prioridad con pausa en espera y una API REST.
- **Jira Service Management**, de Atlassian, es comercial y está en la nube o en servidores propios. Ordena los tickets por tipo (incidente, problema, cambio) y tiene vínculos entre ellos, reglas de automatización y plazos con pausas configurables.
- **osTicket** es de código abierto y más simple: tickets, colas, plazos y respuestas por correo. Sirve como punto de partida para equipos chicos.

Hay otras plataformas grandes, como ServiceNow o BMC Helix, más usadas en empresas de gran tamaño. En telecomunicaciones existe además una forma estándar de que los sistemas se pasen tickets: la API **TMF621** del TM Forum, la asociación de la industria que define las interfaces del OSS. Un NMS, un OSS y una mesa de ayuda que la hablan pueden intercambiar tickets sin integraciones hechas a medida.

¿Cómo se conecta el NMS con ellas? Casi todos los NMS del mercado traen integraciones listas o permiten armarlas: Zabbix, por ejemplo, publica integraciones con Jira y con GLPI que abren el ticket cuando se activa una alarma y lo actualizan cuando se despeja. El capítulo 13 cuenta cómo se integran por APIs.

Elegir la herramienta importa menos que tres decisiones que valen para todas: **qué alarmas abren ticket** (solo las causas), **cómo se vinculan las llamadas** (por zona, no a ojo) y **qué códigos de causa se usan** (pocos, claros y obligatorios al cerrar).

Lo que te llevas de este capítulo cabe en una frase: **un corte, un ticket padre: los clientes se suman a la causa en vez de crear cuarenta investigaciones.** El ticket es la memoria del NOC: dice quién se ocupa, con qué plazo y cómo terminó, y bien agrupado convierte una noche de cuarenta llamadas en una sola investigación con cuarenta avisos al final.

### Pruébate

- **¿Qué diferencia hay entre un incidente y un problema?**
  Respuesta: El incidente es una interrupción que hay que restablecer cuanto antes; el problema es la causa de fondo de uno o varios incidentes, que se investiga para que no se repitan.
- **El enlace de la `OLT-NORTE-3` se satura todas las noches. ¿Qué tickets corresponden y en qué orden?**
  Respuesta: Un incidente cada noche (se mitiga), un problema que los junta y busca la causa (la OLT creció y su enlace no), y un cambio planificado que la resuelve (el segundo enlace de subida).
- **¿Por qué el NMS espera unos minutos antes de abrir un ticket automático, y por qué solo lo abre para las causas?**
  Respuesta: Para no abrir tickets por alarmas que se despejan solas, y para que un corte no abra un ticket por cada síntoma: los síntomas se agregan como notas al ticket de la causa.
- **¿Qué pasa con los tickets hijos cuando el ticket padre se resuelve?**
  Respuesta: Se resuelven en cascada y cada cliente que llamó recibe el aviso de que el servicio volvió.
- **Una clienta de la central Norte llama con un problema de Wi-Fi durante el corte de la central Sur. ¿Se vincula al ticket masivo?**
  Respuesta: No: está fuera de la zona del ticket masivo. Su ticket se atiende por separado; si se vinculara, nadie la atendería y recibiría un aviso falso de restablecimiento.
- **¿Por qué el reloj del plazo se detiene en espera, y por qué esa pausa debe llevar motivo?**
  Respuesta: Porque el NOC no puede cumplir un plazo que depende de un tercero, como la empresa eléctrica; el motivo evita que cualquier ticket incómodo quede en pausa para no vencer.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué cambió entre ITIL v3 e ITIL 4, y por qué la gestión de cambios pasó a llamarse «habilitación de cambios»?
   Pista: busca «ITIL 4 change enablement».
2. ¿Qué es una CMDB y cómo ayuda a saber qué servicios dependen de un equipo cuando se abre un ticket?
   Pista: busca «configuration management database ITIL».
3. ¿Qué es una matriz RACI y para qué sirve al definir quién hace qué en un proceso de tickets?
4. ¿Qué es un webhook y en qué se diferencia de consultar una API cada cierto tiempo?
   Pista: busca «webhook vs polling».
5. ¿Qué campos define la API TMF621 del TM Forum para un ticket, y cuáles se parecen a los de este capítulo?
   Pista: busca «TMF621 Trouble Ticket Management API».

### Para saber más

- [El NOC: monitoreo, alarmas e incidentes, capítulo 31 de Cómo funciona un telco](https://aaramirez.github.io/telco/31-el-noc.html) · lectura
- [Cuando se corta la fibra, capítulo 45 de Cómo funciona un telco](https://aaramirez.github.io/telco/45-cuando-se-corta-la-fibra.html) · lectura
- [Gestión de servicio, capítulo 10 del curso OSS](https://aaramirez.github.io/oss/10-gestion-de-servicio.html) · lectura
- [Documentación de usuario de GLPI (inglés)](https://glpi-user-documentation.readthedocs.io/) · referencia
- [Documentación de osTicket (inglés)](https://docs.osticket.com/en/latest/) · referencia
- [Integración de Zabbix con Jira (inglés)](https://www.zabbix.com/integrations/jira) · herramienta

---

# El NOC por dentro: turnos, procedimientos y comunicación

*A las 00:14 de un miércoles, una retroexcavadora deja sin servicio a doce mil clientes. Este capítulo sigue esa noche minuto a minuto para mostrar cómo se organiza un NOC: quién vigila, quién coordina, quién diagnostica, quién avisa y cómo se aprende después sin buscar culpables.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/nms/12-el-noc.html.

Miércoles, 00:14:03. En una avenida de la ciudad, una empresa constructora trabaja de noche para no cortar el tránsito. Una retroexcavadora baja la pala un metro más de lo previsto y parte un cable de fibra. Por ese cable van los dos enlaces que unen la central Sur de Fibra Ejemplo con el centro de datos, uno hacia `CORE-1` y otro hacia `CORE-2`. En un segundo, los unos doce mil clientes de la central Sur se quedan sin Internet y sin teléfono.

A seis kilómetros de ahí, en el **NOC** (*Network Operations Center*, centro de operaciones de red), la pantalla grande se pone roja. En dos minutos llegan al NMS 3.214 eventos. Los equipos de la central Sur no se rompieron: siguen encendidos, pero nadie puede llegar a ellos. Lo que pase en las próximas cuatro horas depende menos de la tecnología que de cómo está organizado ese cuarto: quién está despierto, qué procedimiento tiene a mano, a quién llama, quién le habla al centro de atención y quién toma las decisiones.

Los capítulos anteriores explicaron las piezas: la correlación que reduce los 3.214 eventos a una causa (capítulo 7), las notificaciones que despiertan a la persona correcta (capítulo 8) y el ticket que reúne las llamadas de los clientes (capítulo 11). Este capítulo junta todo y sigue la noche de punta a punta. Si quieres el panorama general del NOC antes de entrar al detalle, el [capítulo 31 de «Cómo funciona un telco»](https://aaramirez.github.io/telco/31-el-noc.html) lo presenta en una lectura corta.

> **Imagínalo así.** Piensa en la central de bomberos de una ciudad. Hay operadores que atienden las llamadas día y noche, cada uno con un protocolo para cada tipo de emergencia. Cuando el incendio es grande, llega un jefe que **no apaga el fuego**: coordina. Decide qué unidades entran, quién habla con la prensa y cuándo se pide refuerzo. Los bomberos que están en la manguera no tienen que pensar en la prensa. Y al día siguiente se reúnen a revisar qué pasó, no para buscar al culpable, sino para que el próximo incendio salga mejor.

## Niveles, turnos de 24 horas y relevo

Un NOC se organiza por **niveles** (*tiers*): cada nivel resuelve lo que puede y pasa al siguiente lo que no. Los nombres varían entre operadores, pero la idea es la misma:

- **Nivel 1** (*Tier 1*, N1): los operadores que vigilan las pantallas las 24 horas. Reconocen las alarmas, siguen los procedimientos escritos, hacen las pruebas básicas, abren y actualizan tickets y avisan. Daniela, la operadora del turno de noche, es N1.
- **Nivel 2** (N2): ingenieros del NOC que saben más de cada tecnología. Diagnostican lo que el procedimiento no cubre y pueden tocar configuraciones con permiso.
- **Nivel 3** (N3): los especialistas de ingeniería: transporte, core, acceso, energía. Fuera de horario están de **guardia** (*on-call*) desde su casa, como Rodrigo esta semana, guardia de transporte.
- **Nivel 4**: el fabricante del equipo, con su propio soporte y sus propios plazos.

El NOC no duerme, así que se organiza en **turnos** (*shifts*). En Fibra Ejemplo son dos turnos de doce horas, de 07:00 a 19:00 y de 19:00 a 07:00, cubiertos por cuatro equipos que rotan para que nadie trabaje siempre de noche. Por eso Daniela estaba en el NOC el lunes a las 21:40, cuando se saturó el enlace de la `OLT-NORTE-3`, y está ahora, el miércoles a medianoche. Arriba de los turnos hay una **jefa de turno** que responde por lo que pasa en el NOC. En los incidentes mayores, fuera de su horario, también está de guardia: Beatriz, esta semana.

*Diagrama: **Niveles y turnos del NOC.** A la izquierda, una escalera de cuatro niveles: N1 vigila y sigue procedimientos, N2 diagnostica, N3 son los especialistas de guardia y N4 el fabricante; las flechas hacia arriba son escalamientos y llevan el tiempo típico de cada paso. A la derecha, un reloj de 24 horas partido en dos turnos de doce, de día y de noche, con el relevo de quince minutos marcado a las 07:00 y a las 19:00. Debajo del reloj, los cuatro problemas de la semana puestos en su hora: tres caen en el turno de noche.* ([ver el diagrama](https://aaramirez.github.io/nms/12-el-noc.html#12-diagrama-1))

### El relevo

El momento más frágil de un turno es el cambio. Lo que una persona sabe y no escribió se pierde cuando se va a dormir. Por eso el **relevo** (*handover*) tiene reglas: los turnos se superponen quince minutos, y el que sale entrega por escrito, con el que entra al lado, una lista corta:

- **Incidentes abiertos**: qué pasa, quién lo tiene, cuál es el siguiente paso y a qué hora es la próxima actualización.
- **Lo que se está vigilando**: algo que no es incidente todavía, como el enlace de la `OLT-NORTE-3`, que vuelve a subir cada noche.
- **Trabajos programados**: las ventanas de mantenimiento del turno que empieza.
- **Lo raro**: lo que no encaja en ninguna categoría y conviene mirar.

El relevo del miércoles a las 07:00 fue largo: el incidente estaba resuelto, pero quedaban la reunión de análisis por agendar, el aviso a los clientes por SMS a las 07:00 y las fibras restantes del cable, que la cuadrilla terminó de empalmar a las 06:30.

## Procedimientos escritos (*runbooks*)

A las 00:15, Daniela tiene delante una alarma crítica que la correlación marcó como causa: «central Sur aislada: caídos los dos enlaces hacia el centro de datos». No tiene que inventar qué hacer. Abre el **procedimiento** que corresponde a esa alarma, lo que en la industria se llama ***runbook*** («libro de corrida»): una guía paso a paso, escrita de antemano, para una situación conocida.

Un buen runbook es corto y concreto. El de «central aislada» de Fibra Ejemplo dice, resumido:

1. Reconoce la alarma en el NMS para que el sistema sepa que alguien la tiene.
2. Comprueba que no es una ventana de mantenimiento programada.
3. Haz ping desde `CORE-1` y desde `CORE-2` hacia la `AGR-SUR-1`. Si ninguna responde, la central está aislada.
4. Mira en el **RADIUS** (*Remote Authentication Dial-In User Service*, el servidor que autoriza a cada cliente) si dejaron de llegar los registros de los BNG de la central: si dejaron de llegar, los clientes están afectados.
5. Si los dos enlaces cayeron a la vez y hay clientes afectados, **es un incidente mayor**: llama a la jefa de turno de guardia y confirma que la guardia de transporte recibió el aviso.
6. Avisa al supervisor del centro de atención con el texto de la plantilla A.
7. Anota cada paso en el ticket con su hora.

Tres cosas hacen bueno a un runbook. **Está atado a la alarma**: el NMS muestra el enlace al procedimiento junto a la alarma, y nadie lo busca en una carpeta a medianoche. **Dice cuándo parar**: «si los dos enlaces cayeron a la vez, escala», en vez de dejar al operador probando solo. Y **se corrige después de cada uso**: si un paso no sirvió o faltó otro, se cambia esa misma semana.

Algunos pasos de un runbook son tan mecánicos que una máquina los puede hacer: el ping desde los dos routers, la consulta al RADIUS, el aviso a atención. Ese es el camino hacia las respuestas automáticas del capítulo 13.

## El incidente mayor: quién coordina, quién diagnostica y quién comunica

Un **incidente mayor** (*major incident*) es el que afecta a muchos clientes o a un servicio crítico, y se maneja con reglas especiales: más gente, roles definidos y comunicación a horario. Declararlo es una decisión, y conviene tomarla temprano. Un incidente mayor que se declara de más se cierra en media hora sin daño; uno que no se declara a tiempo pierde la primera hora, que es la más valiosa.

La regla central viene de los bomberos, que la ordenaron en los años setenta en el **sistema de comando de incidentes**: **separar los roles**. Si la misma persona diagnostica, coordina y atiende el teléfono, hace las tres cosas mal. Los nombres cambian entre empresas; en Fibra Ejemplo son cuatro:

- **Coordinación** (*incident commander*, comandante del incidente): Beatriz. No toca equipos. Decide quién hace qué, pide refuerzos, aprueba lo que se comunica y lleva el reloj de las actualizaciones.
- **Diagnóstico y reparación** (*operations lead*, líder técnico): Rodrigo, con la cuadrilla y los especialistas que haga falta llamar. Su único trabajo es encontrar la causa y devolver el servicio.
- **Comunicación** (*communications lead*): en un incidente chico, la misma coordinadora; en uno grande, otra persona. Escribe los avisos para el centro de atención, la página de estado y los clientes empresa.
- **Registro** (*scribe*, escriba): Daniela. Anota en el ticket cada hallazgo, cada decisión y cada hora, y sigue vigilando el resto de la red, que esa noche también existe.

*Diagrama: **Los roles del incidente mayor.** En el centro, Beatriz en la coordinación. A su alrededor, tres roles unidos a ella: diagnóstico (Rodrigo, con la cuadrilla de planta externa y el especialista que haga falta), comunicación (los avisos al centro de atención, la página de estado y los clientes empresa) y registro (Daniela, que escribe la línea de tiempo y vigila el resto de la red). Afuera del círculo, quienes reciben información pero no deciden: la gerencia, el centro de atención y los clientes. Cada flecha dice qué viaja por ella: órdenes hacia adentro, avisos hacia afuera.* ([ver el diagrama](https://aaramirez.github.io/nms/12-el-noc.html#12-diagrama-2))

Todos los participantes se juntan en un **puente** (*bridge*): una videollamada o una sala de chat abierta mientras dure el incidente, más el ticket como registro oficial. La regla del puente es simple: se habla para informar un hallazgo o pedir una decisión, y la coordinadora resume cada media hora.

### Práctica (en el navegador): Los roles de un incidente en una guía pública

PagerDuty, una empresa que vende herramientas de guardias, publica gratis la guía de respuesta a incidentes que usa su propio equipo. Vas a leer cómo reparte los roles.

1. Abre [la página de roles de la guía](https://response.pagerduty.com/before/different_roles/) y busca el *Incident Commander*, el *Scribe*, el *Subject Matter Expert* y los *Liaison*.
2. Para cada uno, anota en una frase qué hace y qué **no** hace.
3. Abre [la guía del comandante del incidente](https://response.pagerduty.com/training/incident_commander/) y busca qué dice sobre si el comandante debe arreglar el problema él mismo.

**Qué observar:** los roles son casi los mismos de Fibra Ejemplo con otros nombres: el *Incident Commander* es Beatriz, el *Subject Matter Expert* es Rodrigo, el *Scribe* es Daniela y los *Liaison* son la comunicación hacia adentro y hacia afuera. La guía insiste en que el comandante no diagnostica: si se pone a arreglar, nadie coordina. Está pensada para servicios de software, pero la lógica es la misma en una red.

### La noche del miércoles, minuto a minuto

Así se vio la noche en el ticket `INC-24117`, que Daniela fue escribiendo:

| Hora | Qué pasó |
|---|---|
| 00:14 | Se corta el cable de los dos enlaces de la central Sur (primeros avisos a las 00:14:03). 3.214 eventos en dos minutos. |
| 00:15 | La correlación reduce 302 alarmas a una causa: central Sur aislada, con 300 alarmas colgando. |
| 00:16 | El NMS abre el ticket `INC-24117` y avisa a Rodrigo y a Beatriz. |
| 00:17 | Daniela reconoce la alarma y abre el runbook. |
| 00:21 | Daniela confirma: los dos enlaces caídos, sin registros de los BNG de la central Sur en el RADIUS. |
| 00:22 | Beatriz declara el incidente mayor y abre el puente. |
| 00:25 | Rodrigo se conecta desde su casa. |
| 00:30 | Aviso al centro de atención, mensaje grabado para los clientes de la zona y página de estado. Próxima actualización: 01:00. |
| 00:40 | Rodrigo: los dos enlaces cayeron en el mismo segundo, así que el corte es físico y en un tramo común. Pide una orden de trabajo para la cuadrilla de planta externa de guardia. |
| 01:00 | Actualización: causa identificada, cuadrilla en camino. |
| 01:10 | La cuadrilla mide con OTDR desde la central Sur: corte del cable a 4,8 km, donde está la obra vial. |
| 01:20 | La cuadrilla llega a la obra y confirma el cable cortado. |
| 01:30 | Actualización: restablecimiento estimado a las 04:30. Próxima actualización: 02:30. |
| 02:30 | Actualización: empalme en curso, se mantiene el estimado. |
| 03:41 | Las fibras de la troncal quedan empalmadas. Los enlaces suben y las sesiones de los clientes vuelven a los BNG. |
| 04:05 | Rodrigo confirma tráfico y sesiones normales. Aviso de restablecimiento en la página de estado y en la app. |
| 04:10 | Beatriz cierra el incidente mayor. El ticket padre y sus hijos pasan a resueltos. |
| 07:00 | SMS de servicio restablecido a los clientes que llamaron, a una hora en que no despierta a nadie. |

*Diagrama: **El incidente mayor del miércoles.** Seis participantes arriba: el NMS, Daniela, Beatriz, Rodrigo, la cuadrilla y el centro de atención con los clientes; el tiempo corre hacia abajo, de 00:14 a 04:10. ① El NMS correlaciona y avisa. ② Daniela reconoce y confirma con el runbook. ③ Beatriz declara el incidente mayor y abre el puente. ④ Rodrigo diagnostica un corte físico en un tramo común y ⑤ pide la cuadrilla. ⑥ Beatriz avisa al centro de atención y a los clientes, con actualizaciones cada hora. ⑦ La cuadrilla ubica el corte con el OTDR y ⑧ empalma. ⑨ El NMS ve los enlaces arriba, Rodrigo confirma y ⑩ Beatriz cierra y se avisa a todos. A la derecha, las fases: detectar, movilizar, diagnosticar, reparar y cerrar, con su duración.* ([ver el diagrama](https://aaramirez.github.io/nms/12-el-noc.html#12-diagrama-3))

Ahora te toca a ti. En el laboratorio tomas las decisiones de esa noche; cada una mueve el reloj, las llamadas al centro de atención y los minutos sin servicio.

> **Laboratorio interactivo: Una noche en el NOC**
>
> Maneja el corte troncal del miércoles de punta a punta. En cada paso eliges qué hacer: cómo leer la tormenta, si declarar el incidente mayor, a quién llamar, qué comunicar y cuándo cerrar. Mira el reloj, los clientes afectados y las llamadas que entran. Al final, compara tu noche con la del ticket.
>
> Los tiempos y las llamadas son de ejemplo, con unos 12.000 clientes sin servicio. La noche del ticket terminó con el servicio de vuelta a las 03:41 y unas cien llamadas.
>
> Se usa en la página: https://aaramirez.github.io/nms/12-el-noc.html#12-lab-1

## Avisar a atención al cliente y a los clientes antes de que llamen

A las 00:30, dieciséis minutos después del corte, el centro de atención ya sabía. No es un detalle: cada cliente que llama sin que el agente sepa nada es una conversación de diez minutos sobre reiniciar el router. Cada cliente que escucha un mensaje grabado («hay una falla en su zona, estamos trabajando, el servicio volverá lo antes posible») es una llamada que no llega a un agente.

La comunicación de un incidente mayor tiene **audiencias** distintas, y a cada una le corresponde un mensaje distinto:

- **El centro de atención**: el ticket padre visible en la pantalla de cada agente (capítulo 11), más un texto corto que puedan leer al cliente. Sin siglas: «corte de fibra en la zona Sur», no «aislamiento de la `AGR-SUR-1`».
- **Los clientes de la zona**: el mensaje grabado de la central telefónica, la página de estado y la app. Cómo se arman esos canales es tema de [Cómo funciona un call center](https://aaramirez.github.io/call-center/temario.html).
- **Los clientes empresa**: las 38 empresas de la central Sur con SLA reciben un aviso directo de su ejecutivo, porque tienen contrato y quieren saberlo antes que nadie.
- **La gerencia**: un resumen con impacto (clientes, servicios), causa y hora estimada, sin detalle técnico.

Y dos reglas que valen para todas. **Avisar pronto, aunque no se sepa todo**: «estamos investigando» a los diez minutos vale más que la causa exacta a la hora. Y **no prometer lo que no se sabe**: Beatriz no dio una hora hasta las 01:30, cuando la cuadrilla ya había visto el corte; antes, solo prometió la hora de la **próxima actualización**, y la cumplió. Una promesa de hora que no se cumple cuesta más llamadas que no haber dado ninguna.

Una decisión de esa noche muestra que avisar también es elegir el canal. A las 00:30 se podía mandar un SMS a los doce mil clientes de la central Sur. Beatriz eligió no hacerlo: a medianoche, la mayoría dormía y un mensaje los habría despertado para contarles algo que solo iban a notar a la mañana. Usó la página de estado y el mensaje grabado, que llegan a quien busca, y dejó el SMS de restablecimiento para las 07:00.

## Mantenimiento planificado y ventanas

No toda interrupción es una falla. A veces el operador necesita cortar algo para mejorarlo: el cambio `CHG-1187` del capítulo 11, el segundo enlace de subida de la `OLT-NORTE-3`, obliga a mover el enlace actual por unos minutos. Para eso existen las **ventanas de mantenimiento** (*maintenance windows*): horarios acordados, casi siempre de madrugada, en los que se permite hacer cambios con impacto.

El ciclo de un cambio con ventana tiene pasos fijos:

1. **Planificar**: qué se hace, paso a paso, con un plan de **vuelta atrás** (*rollback*) por si algo sale mal y una hora límite para decidir si se vuelve atrás.
2. **Aprobar**: un comité de cambios, o el responsable que corresponda, revisa el riesgo y el plan. En ITIL ese comité se llama **CAB** (*Change Advisory Board*, comité asesor de cambios).
3. **Avisar**: a los clientes empresa con días de anticipación y al centro de atención, para que sepan qué responder.
4. **Silenciar**: el NMS silencia las alarmas esperadas de esos equipos durante la ventana, con hora de fin (capítulo 6), para que no tapen una falla real ni despierten a nadie.
5. **Ejecutar y verificar**: se hace el cambio y se comprueba con datos que todo volvió: enlaces arriba, tráfico normal, sesiones en su lugar.
6. **Cerrar o volver atrás**: si la verificación falla y se llega a la hora límite, se aplica la vuelta atrás sin discutir.

*Diagrama: **Un cambio con ventana de mantenimiento.** Cinco participantes: ingeniería, el comité de cambios, el NMS, el NOC y el centro de atención; el tiempo corre hacia abajo. ① Ingeniería presenta el `CHG-1187` con su plan y su vuelta atrás. ② El comité lo aprueba para el martes siguiente de 01:00 a 04:00. ③ Se avisa al centro de atención y a los clientes empresa. ④ Al abrir la ventana, el NOC silencia en el NMS las alarmas de la `OLT-NORTE-3` y la `AGR-NORTE-1`, con hora de fin. ⑤ Ingeniería conecta el segundo enlace. ⑥ El NMS muestra los dos enlaces arriba y el tráfico repartido. ⑦ El NOC levanta el silencio y cierra el cambio. Una rama punteada muestra la vuelta atrás si la verificación falla antes de las 03:30.* ([ver el diagrama](https://aaramirez.github.io/nms/12-el-noc.html#12-diagrama-4))

El silencio es el punto donde más se equivoca un NOC. Un silencio sin hora de fin se olvida, y la próxima falla real de ese equipo pasa sin aviso. Un silencio demasiado amplio, por ejemplo de toda la central en vez de dos equipos, tapa fallas que no tienen nada que ver. Por eso se silencia lo justo, por el tiempo justo, y el relevo lo menciona.

## El análisis posterior sin culpables

El viernes a las 10:00, Beatriz reunió a todos los que participaron en el incidente del miércoles. La reunión tiene un nombre: **análisis posterior** (*postmortem* o *post-incident review*), y una regla que la define: es **sin culpables** (*blameless*).

Sin culpables no quiere decir que nadie se equivocó. Quiere decir que la pregunta no es «¿quién fue?» sino «¿qué hizo posible que pasara, y qué hizo que tardara lo que tardó?». La razón es práctica: si contar un error trae castigo, la gente deja de contarlos, y la organización deja de aprender. Un operador que admite «tardé diez minutos porque no encontraba el runbook» le está regalando al NOC una mejora; si lo sancionan, el próximo se calla.

El documento del análisis tiene una estructura fija:

- **Resumen**: qué pasó, a quién afectó y cuánto duró, en tres líneas.
- **Línea de tiempo**: la tabla del ticket, completada con lo que cada persona recuerda.
- **Qué salió bien**: la correlación redujo la tormenta en un minuto, la comunicación salió a los dieciséis minutos, la hora prometida se cumplió.
- **Qué salió mal y por qué**: no alcanza con «se cortó la fibra». Se pregunta por qué cada vez, hasta llegar a algo que se pueda cambiar.
- **Acciones**: cada una con responsable y fecha.

La pregunta clave del miércoles fue: ¿por qué un solo golpe cortó **los dos** enlaces, si la central Sur tenía dos justamente para eso? La respuesta salió del mapa de la planta: los dos enlaces, el que va a `CORE-1` y el que va a `CORE-2`, usan fibras distintas, pero del **mismo cable**. Había redundancia de equipos, no de camino. En los planos de hace años figuraba una segunda ruta por otra calle que nunca se construyó. Nadie lo había revisado desde entonces.

Las acciones fueron tres. Un problema, el `PRB-0412`, para revisar si otras centrales tienen el mismo defecto. Un cambio, el `CHG-1215`, para tender un segundo cable por otra calle, de modo que cada enlace tenga su propio camino. Y una mejora del runbook: agregar el paso «si los dos enlaces cayeron en el mismo segundo, pide la cuadrilla de inmediato», que esa noche Rodrigo dedujo a los 26 minutos y que la próxima vez se puede hacer a los 10. Nadie preguntó quién aprobó los planos hace años.

### Práctica (en el navegador): Lee un análisis posterior de verdad

El libro de Google sobre **SRE** (*Site Reliability Engineering*, ingeniería de confiabilidad de sitios), la disciplina de operar servicios grandes, publica gratis un análisis posterior de ejemplo, con el formato que usan sus equipos.

1. Abre [el análisis posterior de ejemplo](https://sre.google/sre-book/example-postmortem/) y lee el resumen, el impacto y la causa raíz.
2. Busca la línea de tiempo y anota la hora en que empezó el problema, la hora en que alguien lo detectó y la hora en que se resolvió.
3. Mira la sección de lecciones (*Lessons Learned*): qué salió bien, qué salió mal y dónde tuvieron suerte.
4. Abre [el capítulo sobre la cultura del análisis posterior](https://sre.google/sre-book/postmortem-culture/) y busca qué dicen sobre culpar a las personas.

**Qué observar:** el documento tiene la misma estructura que el del miércoles: resumen, línea de tiempo, qué salió bien, qué salió mal y acciones con responsable. Con las tres horas de la línea de tiempo ya puedes calcular cuánto se tardó en detectar y en resolver, que son los indicadores de la sección siguiente. La sección «dónde tuvimos suerte» es una buena idea para copiar: lo que salió bien por casualidad también es un riesgo.

## Indicadores: tiempo hasta detectar, reconocer y resolver

¿Cómo se sabe si un NOC trabaja bien? No por cuántas alarmas atiende, sino por cuánto tarda en cada etapa de un incidente. Tres indicadores, medidos sobre todos los incidentes de un período, lo resumen:

- **MTTD** (*Mean Time To Detect*, tiempo medio hasta detectar): desde que empieza la falla hasta que el NMS, o alguien, la detecta. Mide la vigilancia: los umbrales, la correlación, la cobertura del monitoreo.
- **MTTA** (*Mean Time To Acknowledge*, tiempo medio hasta reconocer): desde la alarma hasta que una persona dice «lo tengo». Mide la atención: las notificaciones, las guardias, la carga del turno.
- **MTTR** (*Mean Time To Resolve*, tiempo medio hasta resolver): desde que empieza la falla hasta que el servicio vuelve. Mide todo lo demás: el diagnóstico, el escalamiento, la reparación. La R a veces significa reparar, restablecer o recuperar, y cada operador define dónde empieza y dónde termina el reloj. Lo importante es que la definición quede escrita y no cambie entre un mes y otro.

*Diagrama: **Los tres relojes del miércoles.** Una línea de tiempo de 00:14 a 04:10 con cuatro marcas: la falla a las 00:14, la alarma a las 00:15, el reconocimiento de Daniela a las 00:17 y el restablecimiento a las 03:41. Debajo, tres barras: la del MTTD, de un minuto, entre la falla y la alarma; la del MTTA, de dos minutos, entre la alarma y el reconocimiento; y la del MTTR, de 207 minutos, desde la falla hasta el restablecimiento, partida en sus tramos: movilizar, diagnosticar, llegar al lugar y empalmar. El tramo más largo es el empalme.* ([ver el diagrama](https://aaramirez.github.io/nms/12-el-noc.html#12-diagrama-5))

El miércoles dio un MTTD de 1 minuto, un MTTA de 2 minutos y un MTTR de 207 minutos. Multiplicado por unos doce mil clientes, son casi dos millones y medio de **minutos-cliente** sin servicio: una medida que pesa a la vez la duración y el tamaño, y que permite comparar un corte grande y corto con uno chico y largo.

Un incidente solo dice poco. Los indicadores sirven cuando se miran sobre un mes y se **separan**: por turno, por tipo de falla, por cómo se detectó. Ahí aparecen los patrones. Un MTTA que de día es de tres minutos y de noche de quince dice que el turno de noche está corto de gente. Un MTTD alto en las fallas que se detectaron por una llamada dice que hay algo que el NMS no vigila. Y un promedio puede engañar: un solo incidente de ocho horas, como el apagón del viernes que esperó a la empresa eléctrica, puede subir el MTTR del mes más que todos los demás juntos. Por eso se mira también la **mediana**, el valor del medio, y se separan las causas externas.

> **Laboratorio interactivo: Calcula los indicadores**
>
> Doce incidentes de un mes, con la hora de la falla, la detección, el reconocimiento y el restablecimiento. Mira el MTTD, el MTTA y el MTTR del mes. Filtra por turno y por cómo se detectó cada falla, cambia entre promedio y mediana, y excluye las causas externas. Encuentra en qué etapa se pierde más tiempo.
>
> Escala de las barras: los primeros 60 minutos se dibujan más anchos para que se vean la detección y el reconocimiento; el resto se comprime.
>
> Se usa en la página: https://aaramirez.github.io/nms/12-el-noc.html#12-lab-2

> **Un caso real.** Un operador FTTH de la región medía solo el MTTR, y cada mes lo veía subir. La primera reacción fue pedir más cuadrillas. Cuando separó el MTTR en sus tramos, encontró que la reparación en campo no había cambiado: lo que crecía era el tiempo entre la alarma y el reconocimiento en el turno de noche, donde una sola persona cubría el NOC y las llamadas internas. La solución no fueron cuadrillas, sino una segunda persona de noche y una regla de escalamiento automático a los quince minutos sin reconocer. El MTTR bajó en dos meses sin sumar un técnico.

> **En la práctica.** Si trabajas en atención al cliente, en un incidente mayor lo que necesitas del NOC es un texto que puedas leer y la hora de la próxima actualización; pídelo si no llega. Si trabajas en ingeniería y te toca guardia, lee los runbooks de tu área antes de tu semana, no durante la primera alarma. Si coordinas un equipo, separa los roles aunque sean pocos: la persona que diagnostica no debería ser la que contesta el teléfono. Y si diriges el área, mira los indicadores separados por turno y por cómo se detectó la falla: el promedio del mes esconde dónde se pierde el tiempo.

Lo que te llevas de este capítulo cabe en una frase: **en un incidente mayor, coordinar y comunicar importa tanto como diagnosticar.** La noche del miércoles se resolvió con un empalme, pero se ganó antes: con un runbook que decía cuándo escalar, una coordinadora que no tocó equipos, un centro de atención que supo a los dieciséis minutos y una promesa de hora que se cumplió. Y se ganará de nuevo el viernes siguiente, en una reunión donde nadie buscó un culpable y todos buscaron por qué.

### Pruébate

- **¿Por qué el relevo de turno se hace por escrito y con superposición?**
  Respuesta: Porque lo que el que sale sabe y no escribió se pierde; la lista escrita (incidentes abiertos, lo que se vigila, los trabajos programados y lo raro) y los minutos compartidos permiten que el que entra siga sin empezar de cero.
- **¿Qué hace bueno a un runbook?**
  Respuesta: Que esté atado a la alarma (se abre desde ella), que diga cuándo parar y escalar, y que se corrija después de cada uso.
- **En el incidente del miércoles, ¿por qué Beatriz no diagnostica?**
  Respuesta: Porque coordina: si se pusiera a diagnosticar, nadie decidiría quién hace qué, ni llevaría el reloj de las actualizaciones, ni aprobaría lo que se comunica.
- **¿Por qué Beatriz no dio una hora de solución hasta las 01:30?**
  Respuesta: Porque antes no se sabía dónde estaba el corte; prometió solo la hora de la próxima actualización, que sí podía cumplir. Una hora prometida e incumplida genera más llamadas que no dar ninguna.
- **El miércoles, ¿cuánto valen el MTTD, el MTTA y el MTTR?**
  Respuesta: MTTD 1 minuto (00:14 a 00:15), MTTA 2 minutos (00:15 a 00:17) y MTTR 207 minutos (00:14 a 03:41).
- **¿Qué quiere decir que el análisis posterior sea «sin culpables»?**
  Respuesta: Que busca qué hizo posible la falla y qué la alargó, no a quién castigar; así la gente cuenta sus errores y la organización aprende. En el miércoles llevó a encontrar que los dos enlaces viajaban por el mismo cable.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué secciones define el sistema de comando de incidentes (ICS) de los servicios de emergencia además del comandante, y cuáles tienen un equivalente en un NOC?
   Pista: busca «Incident Command System FEMA».
2. ¿Cómo mide un OTDR la distancia hasta un corte de fibra?
   Pista: busca «OTDR retrodispersión de Rayleigh».
3. ¿Qué es un grupo de enlaces con riesgo compartido (SRLG) y cómo se usa al diseñar rutas de respaldo?
   Pista: busca «shared risk link group».
4. ¿Qué mide el MTBF y cómo se combina con el MTTR para calcular la disponibilidad?
   Pista: busca «disponibilidad MTBF MTTR fórmula».
5. ¿Qué es la técnica de los «cinco porqués» y qué críticas tiene en el análisis de incidentes?
   Pista: busca «5 whys root cause analysis limitations».

### Para saber más

- [El NOC: monitoreo, alarmas e incidentes, capítulo 31 de Cómo funciona un telco](https://aaramirez.github.io/telco/31-el-noc.html) · lectura
- [Cuando se corta la fibra, capítulo 45 de Cómo funciona un telco](https://aaramirez.github.io/telco/45-cuando-se-corta-la-fibra.html) · lectura
- [Managing Incidents, del libro de SRE de Google (inglés)](https://sre.google/sre-book/managing-incidents/) · lectura
- [Guía de respuesta a incidentes de PagerDuty (inglés)](https://response.pagerduty.com/) · referencia
- [Proceso de análisis posterior de PagerDuty (inglés)](https://response.pagerduty.com/after/post_mortem_process/) · referencia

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
