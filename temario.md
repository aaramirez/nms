---
titulo: "Tabla de contenido"
curso: "NMS: la gestión de red"
url: https://aaramirez.github.io/nms/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
