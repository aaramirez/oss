---
titulo: "Hacia la red autónoma: lazo cerrado, intención y arquitectura del OSS"
curso: "OSS: los sistemas que operan la red"
posicion: "Capítulo 12 de 12"
url: https://aaramirez.github.io/oss/12-hacia-la-red-autonoma.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Hacia la red autónoma: lazo cerrado, intención y arquitectura del OSS

*Una red que se corrige sola suena a ciencia ficción, pero ya hay partes de la operación que funcionan así. Este capítulo muestra cómo se arma un OSS moderno, qué significa cerrar el lazo entre detectar y actuar, cómo mide la industria la autonomía y por dónde conviene empezar sin perder el control.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/oss/12-hacia-la-red-autonoma.html.

Un martes a las 4:00 de la madrugada, la luz que llega a la ONT de Carmen Díaz baja de −21,4 a −23,1 dBm. Nadie lo nota: Carmen duerme, su Internet funciona y la ONT está lejos del límite. Al día siguiente baja a −24,0, y a la semana, a −25,2. Si sigue así, en unos días cruzará los −27 dBm, el límite de una ONT GPON de clase B+, y Carmen llamará diciendo que su Internet se corta a ratos.

En un operador tradicional, esa historia termina con una llamada, un ticket y una visita. En uno que avanzó hacia la **red autónoma**, termina distinto: un sistema ve la tendencia, la compara con otras ONT de la misma caja, concluye que el problema es un conector sucio en la casa y agenda una visita preventiva en una franja que Carmen acepta con un mensaje. Jorge limpia el conector un jueves, la luz vuelve a −21,5 y Carmen nunca tuvo un corte.

Lo que cambió no es un sistema mágico, sino que las piezas de los capítulos anteriores (el inventario, la gestión de servicio, la orden, la fuerza de campo, la activación) se conectaron en un **lazo cerrado** (*closed loop*): detectar, decidir y actuar sin esperar a que alguien llame. Este último capítulo muestra cómo se arma un OSS que lo permite, cómo mide la industria cuánta autonomía tiene una red y dónde están los límites.

## La arquitectura de un OSS moderno: componentes, APIs y eventos

> **Imagínalo así.** Piensa en la cocina de un restaurante grande. En una cocina vieja, el jefe le grita a cada cocinero lo que tiene que hacer y cada uno le grita al siguiente cuando termina. Funciona con cinco platos, no con quinientos. En una cocina moderna, cada estación tiene un trabajo preciso (fríos, parrilla, postres) y una forma fija de recibir pedidos: una comanda con un formato que todos entienden. Y hay una pantalla común donde cada estación anuncia «plato listo» para que el que lo necesite lo tome. Nadie tiene que conocer los detalles de las otras estaciones; solo la comanda y la pantalla.

Un OSS moderno se arma igual. En lugar de un solo programa enorme, que en la industria se llama **monolito** (*monolith*), se arma con **componentes** (*components*), cada uno con un trabajo preciso: el catálogo de servicios, el inventario, el gestor de órdenes, el orquestador, la activación, la fuerza de campo y la gestión de servicio, las piezas que este curso recorrió una por una. Cada componente se puede cambiar o crecer sin tocar a los demás, siempre que respete dos contratos.

**El primer contrato son las APIs** (*Application Programming Interfaces*, interfaces de programación de aplicaciones), la comanda de la analogía: la forma fija en que un componente le pide algo a otro. Las del TM Forum que aparecieron en el curso (la TMF641 de órdenes de servicio, la TMF638 del inventario de servicios, la TMF642 de alarmas, la TMF646 de citas) son exactamente eso. Delante de ellas suele haber una **puerta de enlace de APIs** (*API gateway*), un punto único de entrada que controla quién puede llamar a qué.

**El segundo contrato son los eventos** (*events*), la pantalla común: avisos cortos de que algo pasó («la orden `OS-77120` está completa», «la tarjeta 5 cayó», «la ONT de Carmen bajó de −24 dBm»), publicados en un **bus de eventos** (*event bus*), un sistema que reparte cada aviso a todos los que se suscribieron a él. Apache Kafka es un ejemplo de código abierto muy usado para esto. Con eventos, el componente que avisa no necesita saber quién escucha: la gestión de servicio publica una falla masiva y atención, el BSS y el tablero del NOC la reciben, cada uno por su cuenta.

El TM Forum ordena esta idea en su **ODA** (*Open Digital Architecture*, arquitectura digital abierta), que describe los componentes de un operador y las APIs que cada uno debe exponer y consumir. El mapa completo de todos los sistemas del operador, del BSS a la red, con sus buses y sus contratos, es tema del curso [Arquitectura de sistemas de un telco](https://aaramirez.github.io/arquitectura-de-sistemas-telco/temario.html).

*Diagrama: **La arquitectura de un OSS moderno.** Tres pisos. Arriba, los que piden: el BSS, la app del cliente, atención y el NOC, que entran por una puerta de enlace de APIs. En el medio, los componentes del OSS en violeta, cada uno en su caja: catálogo de servicios, inventario, gestor de órdenes, orquestador, fuerza de campo, gestión de servicio y, nuevo, el motor de lazo cerrado. Debajo de ellos corre el bus de eventos, una banda horizontal donde todos publican y escuchan. Abajo, la red: la activación habla con la OLT, el RADIUS y el ACS, y el NMS sube las alarmas y las mediciones al bus. Las flechas llenas son llamadas a APIs (pedido y respuesta); las punteadas, eventos (aviso sin respuesta).* ([ver el diagrama](https://aaramirez.github.io/oss/12-hacia-la-red-autonoma.html#12-diagrama-1))

Esta arquitectura es la condición para todo lo que sigue. Un lazo cerrado necesita enterarse de lo que pasa (eventos), consultar el contexto (APIs del inventario y del servicio) y actuar (APIs de órdenes y de activación). Si alguno de esos pasos exige que una persona copie datos de una pantalla a otra, el lazo no cierra.

## El lazo cerrado: detectar, decidir y actuar

Un **lazo cerrado** es un ciclo que se repite: **observar** la red, **analizar** lo observado, **decidir** qué hacer, **actuar** y volver a observar para **verificar** que funcionó. Se llama cerrado porque el resultado de la acción vuelve a entrar como observación, como el termostato de una casa: mide la temperatura, prende la calefacción, vuelve a medir y la apaga cuando llega.

La idea viene de la computación autonómica, que la describió con la sigla **MAPE-K** (*Monitor, Analyze, Plan, Execute, Knowledge*: vigilar, analizar, planificar, ejecutar, sobre una base de conocimiento). La organización europea de normas de telecomunicaciones, **ETSI**, la lleva a las redes en su marco **ZSM** (*Zero-touch network and Service Management*, gestión de red y de servicios sin intervención).

En un operador, cada etapa tiene su dueño. **Detectar** es del NMS: recibir alarmas y mediciones, y avisar cuando algo cruza un umbral. El curso [NMS: la gestión de red](https://aaramirez.github.io/nms/temario.html) explica cómo se recogen y se filtran. **Analizar** y **decidir** es donde entra el OSS, porque necesitan contexto: qué servicio está en juego (inventario de servicios), qué cliente es (capítulo 10) y qué se puede hacer (catálogo). **Actuar** también es del OSS: una orden de servicio, una orden de trabajo de campo o un cambio en la red, por los mismos caminos de los capítulos 6 a 9. Y **verificar** vuelve al NMS.

*Diagrama: **El lazo cerrado de la luz de Carmen.** Seis participantes: la ONT, el NMS, el motor de lazo cerrado, el inventario de servicios, la fuerza de campo y Carmen. En la detección (① y ②) la ONT informa su potencia cada quince minutos y el NMS avisa que bajó de −24 dBm tres veces seguidas. En el análisis (③ y ④) el motor pregunta al inventario quién más cuelga de la caja `NAP-ACA-14` y recibe que las otras ONT están bien: el problema está en la casa. En la decisión (⑤) aplica una regla: degradación en una sola casa, cliente sin falla todavía, crear una visita preventiva. En la acción (⑥ a ⑧) pide la visita, la fuerza de campo ofrece franjas y Carmen elige una. En la verificación (⑨ y ⑩), después de la visita, la ONT vuelve a informar −21,5 dBm y el motor cierra el caso. A la derecha, cuánto tarda cada fase: la detección y el análisis, minutos; la acción, días.* ([ver el diagrama](https://aaramirez.github.io/oss/12-hacia-la-red-autonoma.html#12-diagrama-2))

El ejemplo muestra lo más importante de un lazo cerrado: **la decisión es una regla escrita**, no una intuición. «Si la potencia baja de −24 dBm tres mediciones seguidas en una sola casa de la caja, y el cliente no tiene un ticket abierto, crear una visita preventiva.» Una regla así se puede revisar, probar y corregir. Y tiene números que alguien tiene que elegir: el umbral y la cantidad de mediciones. Si el umbral es muy sensible, el lazo manda técnicos a casas que estaban bien; si es muy laxo, llega tarde. Pruébalo.

> **Laboratorio interactivo: Lazo cerrado**
>
> Treinta días de la potencia que reciben doce ONT de Las Acacias. Algunas se degradan de verdad (un conector sucio, una fibra doblada) y otras tienen bajones pasajeros. Mueve el umbral y cuántas mediciones seguidas tiene que cruzarlo para disparar una visita preventiva. Mira cuántas degradaciones atrapa a tiempo, cuántas visitas manda sin necesidad y cuántas se le escapan. Después decide si la visita sale sola o con la aprobación de una persona.
>
> Datos simulados: una medición por día (el promedio del día) de doce ONT de Las Acacias. Cuatro se degradan de verdad; tres tienen bajones pasajeros (una lluvia que moja una caja mal sellada, un equipo reiniciado). Una degradación se atrapa «a tiempo» si la visita sale antes de que la luz cruce −27 dBm.
>
> Se usa en la página: https://aaramirez.github.io/oss/12-hacia-la-red-autonoma.html#12-lab-2

## Los niveles de red autónoma, del 0 al 5

«Red autónoma» no es un interruptor que se prende: es una escala. El TM Forum, junto con otros organismos de la industria, propone medirla en **seis niveles de red autónoma** (*autonomous network levels*), parecidos a los niveles de conducción autónoma de los autos. Cada nivel dice qué parte del trabajo hace la persona y qué parte el sistema, en cada etapa del lazo:

| Nivel | Nombre | Qué cambia |
|---|---|---|
| 0 | Operación manual | Las personas hacen todo; los sistemas solo muestran datos |
| 1 | Asistida | El sistema ejecuta tareas repetitivas que una persona prepara, como un script |
| 2 | Parcial | El sistema ejecuta solo, y vigila y analiza con ayuda de personas en escenarios elegidos |
| 3 | Condicional | El sistema vigila solo y propone decisiones; la persona las aprueba |
| 4 | Alta | El sistema analiza y decide solo en escenarios elegidos; la persona fija los objetivos |
| 5 | Completa | El sistema hace todo, en todos los escenarios, a partir de la intención |

*Diagrama: **Quién hace qué en cada nivel de autonomía.** Una tabla con seis filas, del nivel 0 al 5, y cinco columnas, las etapas del trabajo: ejecutar, vigilar, analizar, decidir y fijar la intención. Cada celda está pintada según quién la hace: naranja, la persona; violeta, el sistema; y mitad y mitad, los dos. Al bajar por la tabla, el violeta avanza de izquierda a derecha: lo primero que se automatiza es ejecutar, y lo último, decidir y fijar la intención. Una línea marca dónde están hoy la mayoría de los operadores: entre los niveles 2 y 3. La tabla simplifica el marco del TM Forum, que también distingue en cuántos escenarios aplica cada nivel.* ([ver el diagrama](https://aaramirez.github.io/oss/12-hacia-la-red-autonoma.html#12-diagrama-3))

Dos detalles de la escala importan más que el número. El primero: **el nivel se mide por escenario**, no por operador. Fibra Ejemplo puede estar en nivel 4 para el cambio de plan (que el cliente pide en la app y se activa solo, con verificación y vuelta atrás) y en nivel 1 para la migración a XGS-PON (que un equipo planifica y un script ejecuta por lotes). El segundo: subir de nivel no es reemplazar personas, sino **mover a las personas hacia arriba en el lazo**, de ejecutar comandos a revisar decisiones, y de revisar decisiones a fijar objetivos.

> **Laboratorio interactivo: Niveles de autonomía**
>
> Mueve el nivel del 0 al 5 y sigue un mismo caso, la luz que se degrada en una casa de Las Acacias. En cada etapa (vigilar, analizar, decidir, ejecutar y fijar el objetivo) mira quién hace el trabajo, cuánto tarda el caso de punta a punta y qué puede hacer una persona para frenarlo.
>
> El caso: la luz que llega a una ONT de Las Acacias baja día a día por un conector sucio. Tiempos de ejemplo; la tabla simplifica el marco del TM Forum.
>
> Se usa en la página: https://aaramirez.github.io/oss/12-hacia-la-red-autonoma.html#12-lab-1

## Redes basadas en intención

El nivel 5 de la escala habla de **intención** (*intent*). La idea es cambiar la forma de pedirle cosas a la red: en lugar de dar instrucciones («configura este perfil en este puerto»), declarar un objetivo («ningún puerto PON de Las Acacias debe pasar del 70 % de uso en la hora pico») y dejar que el sistema decida cómo cumplirlo y lo vigile en el tiempo.

La [RFC 9315](https://www.rfc-editor.org/rfc/rfc9315), publicada en 2022 por el grupo de investigación en gestión de redes del **IRTF** (*Internet Research Task Force*, el brazo de investigación del IETF, *Internet Engineering Task Force*, que escribe las normas de Internet), define la intención como un conjunto de objetivos operativos y resultados que la red debe cumplir, expresados de forma **declarativa** (*declarative*): qué se quiere, sin decir cómo lograrlo. A una red que funciona así se le llama **red basada en intención** (*Intent-Based Networking*, **IBN**). El TM Forum tiene una API para eso, la **TMF921** (*Intent Management*, gestión de intenciones), con la que un sistema le entrega una intención a otro y recibe informes de si se está cumpliendo.

La diferencia con una orden es fina pero importante. Una orden se cumple y se cierra: «cambiar `PLAN-200` por `PLAN-500` en la sesión de Elena» termina cuando el BNG contesta. Una intención no se cierra: «Elena tiene 500 megas» se sigue vigilando todos los días, y si un cambio en la red la rompe, el sistema la vuelve a cumplir. El capítulo 7 mostró la misma idea en la orquestación: declarar el estado deseado y dejar que el sistema llegue.

*Diagrama: **De la intención a las acciones.** Arriba, la intención en lenguaje de negocio: «ningún puerto PON de Las Acacias por encima del 70 % de uso en la hora pico». Debajo, el sistema la traduce en tres partes: qué vigilar (el uso de cada puerto en la hora pico, del NMS), cómo decidir (si un puerto se acerca al 70 %, mover clientes de 1.000 megas a XGS-PON o dividir el puerto) y qué acciones puede usar (órdenes de migración, órdenes de campo, cambios de perfil). Abajo, la red con sus ocho puertos, uno de ellos en ámbar al 68 %. Una flecha de vuelta, del estado de la red a la intención, cierra el lazo: el sistema informa cada día si la intención se cumple.* ([ver el diagrama](https://aaramirez.github.io/oss/12-hacia-la-red-autonoma.html#12-diagrama-4))

### Práctica (en la terminal): Lee cómo define la industria la intención

La [RFC 9315](https://www.rfc-editor.org/rfc/rfc9315) es un documento público y gratuito. Vas a descargarla y leer sus definiciones de intención, de política y de servicio, que el texto de este capítulo resume. Solo descargas un archivo de texto.

```
# Windows (PowerShell)
curl.exe -sL -o rfc9315.txt https://www.rfc-editor.org/rfc/rfc9315.txt
Select-String -Path rfc9315.txt -Pattern "^   Intent:" -Context 0,4
Select-String -Path rfc9315.txt -Pattern "^   Policy:" -Context 0,2
(Select-String -Path rfc9315.txt -Pattern "intent").Count

# macOS y Linux
curl -sL -o rfc9315.txt https://www.rfc-editor.org/rfc/rfc9315.txt
grep -A 4 "^   Intent:" rfc9315.txt
grep -A 2 "^   Policy:" rfc9315.txt
grep -ci "intent" rfc9315.txt
```

1. Lee la definición de *Intent* y subraya las dos palabras que la distinguen de una orden: *goals* (objetivos) y *declarative* (declarativa).
2. Compárala con la de *Policy* (política): «un conjunto de reglas que gobierna las elecciones del sistema». Piensa en cuál de las dos es la regla del lazo cerrado de la luz de Carmen.
3. Mira cuántas líneas mencionan *intent*: son más de doscientas, en un documento que trata solo de eso. Borra el archivo cuando termines.

**Qué observar:** la regla «si baja de −24 dBm tres veces, visita preventiva» es una política: dice cómo elegir. La intención estaría un piso más arriba: «que ningún cliente residencial tenga más de un corte al mes». Una red basada en intención es la que, con esa sola frase, elige por su cuenta qué políticas aplicar. Esa distancia entre las dos definiciones es la que separa el nivel 3 del 5.

## SDN y NFV en una línea: la red como software

Dos ideas de la última década hacen posible buena parte de esto, y se presentan en el capítulo 49 de «Cómo funciona un telco», [Hacia dónde va](https://aaramirez.github.io/telco/49-hacia-donde-va.html). **SDN** (*Software-Defined Networking*, redes definidas por software) separa la parte que decide por dónde va el tráfico de los equipos que lo mueven, y la pone en un programa central que se maneja por APIs. **NFV** (*Network Functions Virtualization*, virtualización de funciones de red) convierte funciones que antes eran equipos dedicados, como un BNG o un cortafuegos, en programas que corren en servidores comunes. Para el OSS, las dos significan lo mismo: más partes de la red que se pueden crear, cambiar y verificar por software, y por lo tanto más lugares donde un lazo cerrado puede actuar.

## Comprar o construir el OSS, y por dónde empezar

Llegado aquí, cualquier operador se pregunta qué hacer con su propio OSS. Hay tres caminos, y casi todos terminan combinándolos.

**Comprar una suite.** Los grandes proveedores del mercado (Netcracker, Amdocs, Ericsson y Nokia son ejemplos públicos) venden suites completas que cubren catálogo, inventario, órdenes y orquestación. Traen modelos probados y APIs del TM Forum, a cambio de un costo alto, proyectos largos y la dependencia de un proveedor. Para operadores pequeños hay plataformas más simples que juntan BSS, inventario y activación en una sola herramienta.

**Usar código abierto.** Hay proyectos maduros para varias piezas: NetBox para el inventario y las direcciones IP (capítulo 4), **ONAP** (*Open Network Automation Platform*, plataforma abierta de automatización de red) de la Linux Foundation y OSM de ETSI para orquestación, y motores de flujo genéricos como Camunda o Temporal (capítulo 7). Son gratis de usar, pero no de operar: necesitan un equipo que los integre y los mantenga.

**Construir.** Tiene sentido para lo que es propio del operador y no existe en el mercado: los adaptadores hacia sus equipos, las reglas de su negocio, la app de sus técnicos. Construir todo desde cero, en cambio, casi nunca conviene.

Más importante que el camino es **el orden**. La experiencia de la industria, y la de este curso, sugiere empezar por lo que hace posible todo lo demás:

1. **Un inventario que coincida con la red** (capítulos 3 y 4). Sin él, cualquier automatización actúa sobre datos falsos.
2. **Órdenes con estados visibles** (capítulo 6), para saber dónde se traba cada cliente.
3. **La activación automática de los tres destinos de un alta** (capítulo 8), con verificación.
4. **Los datos de campo bien capturados** (capítulo 9), porque son el inventario de mañana.
5. **Recién entonces, los primeros lazos cerrados**: tareas repetitivas, de bajo riesgo y fáciles de deshacer, como reiniciar a distancia un equipo que dejó de responder o reintentar una activación caída por un problema pasajero. Las decisiones de alto impacto, como migrar un puerto entero, quedan con una persona que aprueba.

Y en todos los niveles, una regla que no se negocia: **toda automatización tiene un freno**. Un botón para detenerla, un límite de cuántas acciones puede tomar por hora y un registro de cada decisión con su motivo. El capítulo 30 de «Cómo funciona un telco», [Automatización de red](https://aaramirez.github.io/telco/30-automatizacion-de-red.html), cuenta por qué: un error automatizado se multiplica a la velocidad de la máquina.

> **Un caso real.** Un operador FTTH de la región quiso empezar su automatización por el final: un sistema que, ante cualquier alarma de pérdida de señal, reiniciaba la ONT a distancia y, si no volvía, mandaba una cuadrilla. En la primera semana, un corte de fibra troncal produjo cientos de alarmas a la vez y el sistema creó cientos de órdenes de campo para casas que no tenían ningún problema propio. El lazo no sabía correlacionar ni consultaba el inventario para ver que todas colgaban del mismo cable. Lo apagaron, ordenaron primero el inventario y la correlación, y volvieron a encenderlo con dos frenos: no actuar cuando más de cinco ONT de la misma caja fallan juntas y no crear más de un número fijo de órdenes por hora sin aprobación.

> **En la práctica.** Si trabajas en el NOC o en la red, anota las tareas que repites todas las semanas con el mismo procedimiento: son las candidatas al primer lazo cerrado. Si trabajas en sistemas, antes de automatizar una decisión, escríbela como una regla con sus umbrales y pruébala contra datos del pasado: cuántas veces habría acertado y cuántas se habría equivocado. Si trabajas en atención o en ventas, pide que los lazos cerrados avisen al cliente lo que hacen: una visita preventiva que llega sin explicación parece un error. Y si te toca decidir, pregunta siempre dónde está el freno.

Lo que te llevas de este capítulo, y del curso, cabe en una frase: **se automatiza primero lo repetitivo y de bajo riesgo, y siempre con una persona que pueda frenar.**

### Pruébate

- **¿Cuáles son los dos contratos que permiten armar un OSS con componentes separados?**
  Respuesta: Las APIs, la forma fija en que un componente le pide algo a otro, y los eventos, los avisos que cada componente publica en un bus para que otros los reciban sin conocerse.
- **¿Qué etapas tiene un lazo cerrado y cuál es del NMS?**
  Respuesta: Observar o detectar, analizar, decidir, actuar y verificar. Detectar (y verificar) son del NMS; analizar, decidir y actuar necesitan el contexto del OSS.
- **¿Por qué la regla del lazo cerrado de la luz de Carmen pide tres mediciones seguidas y no una?**
  Respuesta: Para no confundir un bajón pasajero con una degradación real: una sola medición mala dispararía visitas innecesarias.
- **¿Qué distingue al nivel 3 de autonomía del nivel 4?**
  Respuesta: En el nivel 3 el sistema vigila y propone decisiones que una persona aprueba; en el 4, el sistema analiza y decide solo en los escenarios elegidos, y la persona fija los objetivos.
- **¿Qué diferencia hay entre una orden y una intención?**
  Respuesta: La orden dice qué hacer y se cierra cuando se cumple; la intención declara un objetivo y se sigue vigilando: si algo la rompe, el sistema vuelve a cumplirla.
- **¿Por qué conviene ordenar el inventario antes de automatizar decisiones?**
  Respuesta: Porque el lazo cerrado decide con los datos del inventario: si el inventario no coincide con la red, la automatización actúa sobre datos falsos y multiplica el error.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los niveles de conducción autónoma de la SAE y en qué se parecen a los de red autónoma?
   Pista: busca «SAE J3016 niveles de automatización».
2. ¿Cómo funciona Apache Kafka por dentro: qué son los temas, las particiones y los grupos de consumidores?
   Pista: busca «Kafka topics partitions consumer groups».
3. ¿Qué es la detección de anomalías con aprendizaje automático y por qué puede reemplazar a un umbral fijo?
   Pista: busca «anomaly detection time series network telemetry».
4. ¿Qué es un «gemelo digital» de la red (*network digital twin*) y para qué sirve antes de un cambio?
   Pista: busca «network digital twin IRTF».
5. ¿Qué son los microservicios y qué problemas nuevos traen frente a un monolito?
   Pista: busca «microservices vs monolith trade-offs».

### Para saber más

- [Hacia dónde va: redes programables, nuevas fibras, datos e IA, capítulo 49 de Cómo funciona un telco](https://aaramirez.github.io/telco/49-hacia-donde-va.html) · lectura
- [RFC 9315: Intent-Based Networking, conceptos y definiciones (inglés)](https://www.rfc-editor.org/rfc/rfc9315) · norma
- [ETSI ZSM: Zero-touch network and Service Management (inglés)](https://www.etsi.org/technologies/zero-touch-network-service-management) · norma
- [Autonomic computing y el lazo MAPE-K (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Autonomic_computing) · lectura
- [Documentación de ONAP (inglés)](https://docs.onap.org/) · referencia
