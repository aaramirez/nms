---
titulo: "Notificar a la persona correcta: escalamiento y guardias"
curso: "NMS: la gestión de red"
posicion: "Capítulo 08 de 13"
url: https://aaramirez.github.io/nms/08-notificaciones-y-guardias.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
