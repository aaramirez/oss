---
titulo: "Gestión de servicio: ver la red con los ojos del cliente"
curso: "OSS: los sistemas que operan la red"
posicion: "Capítulo 10 de 12"
url: https://aaramirez.github.io/oss/10-gestion-de-servicio.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Gestión de servicio: ver la red con los ojos del cliente

*El NMS dice que se cayó una tarjeta de la OLT; el cliente dice que no tiene Internet; el gerente de un colegio pregunta si le van a descontar la factura. Este capítulo muestra cómo el OSS traduce la alarma de un equipo en servicios, clientes y promesas comprometidas, y cómo se mide lo prometido.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/oss/10-gestion-de-servicio.html.

Un domingo a las 3:12 de la madrugada, la tarjeta 5 de la `OLT-NORTE-1` se reinicia y no vuelve. En la pantalla del **NOC** (*Network Operations Center*, centro de operaciones de red) aparece una alarma roja: «tarjeta 5, fuera de servicio». Un segundo después llegan doscientas alarmas más, una por cada ONT del barrio Las Acacias que perdió la luz.

Para la persona de turno en el NOC, el problema es uno: una tarjeta. Para el resto del operador, el problema tiene muchas caras. Atención al cliente necesita saber que unas 205 casas están sin servicio antes de que empiecen a llamar. El área de empresas necesita saber que en esa tarjeta cuelgan una farmacia y un colegio con un **acuerdo de nivel de servicio**, y que el reloj de esos acuerdos empezó a correr. Y cuando la clienta Carmen Díaz llame a las 7:50, la agente Lucía tiene que ver en su pantalla, en un segundo, que la falla es masiva, que ya hay una cuadrilla en camino y a qué hora se espera que vuelva.

Ese trabajo de traducción, de la alarma del equipo al servicio del cliente, es la **gestión de servicio** (*service management*). El [capítulo 1](https://aaramirez.github.io/oss/01-que-es-el-oss.html) la presentó como la pieza del OSS que trabaja después del alta. Este capítulo la abre: cómo se calcula el impacto, cómo se miden la calidad y lo prometido, y cómo llega todo eso a la pantalla de atención.

## De la alarma del equipo al servicio afectado

> **Imagínalo así.** Piensa en un hotel grande. Al electricista le avisa el tablero: «se disparó el interruptor 5 del segundo piso». Para él, ese es todo el problema. Pero la recepción necesita otra respuesta: qué habitaciones quedaron a oscuras, quién está alojado en ellas, si alguna es la suite del congreso que pagó con garantía de servicio y qué se le dice al huésped que baja a quejarse. El tablero no sabe nada de huéspedes; el sistema de reservas no sabe nada de interruptores. Alguien tiene que cruzar el plano eléctrico con la lista de habitaciones ocupadas.

En un operador, el tablero eléctrico es el **NMS** (*Network Management System*, sistema de gestión de red): recibe las **alarmas** (*alarms*) de los equipos, los avisos de que algo anda mal, las ordena por gravedad y las **correlaciona** (*correlation*), es decir, reconoce que doscientas alarmas de pérdida de señal de doscientas ONT son en realidad una sola causa: la tarjeta que se cayó. Cómo se reciben, se filtran y se correlacionan las alarmas es tema del curso [NMS: la gestión de red](https://aaramirez.github.io/nms/temario.html). Aquí empezamos donde el NMS termina: con una **alarma raíz** (*root-cause alarm*) ya identificada.

La lista de habitaciones ocupadas es el **inventario de servicios** (*service inventory*), que el capítulo 4 presentó: el registro que amarra cada servicio de cada cliente con los recursos de la red que usa. La gestión de servicio cruza las dos cosas y responde las preguntas que la alarma sola no responde:

- **¿Qué servicios dependen de lo que falló?** Internet, voz, televisión, enlaces de empresa.
- **¿De qué clientes son?** Residenciales, empresas, clientes con prioridad (un hospital, una estación de bomberos).
- **¿Qué se les prometió?** Si hay un acuerdo de nivel de servicio, con qué plazo y con qué penalidad.
- **¿Está caído o solo degradado?** Un servicio con respaldo puede seguir funcionando con menos capacidad.

El TM Forum, la asociación de la industria que publica las APIs abiertas que usa el OSS, define contratos para cada eslabón de esa cadena. La **TMF642** (*Alarm Management*, gestión de alarmas) es la forma estándar de pasar una alarma entre sistemas; la **TMF656** (*Service Problem Management*, gestión de problemas de servicio) describe el problema ya traducido a servicios; y la **TMF621** (*Trouble Ticket*, caso de atención) es el **ticket** que se abre para el cliente que llama.

*Diagrama: **De la alarma de la tarjeta al aviso en atención.** Seis participantes: la OLT, el NMS, la gestión de servicio, el inventario de servicios, atención al cliente y el BSS. En la detección (① y ②) la OLT avisa que la tarjeta 5 cayó y el NMS agrupa las doscientas alarmas de las ONT bajo esa causa. En el impacto (③ a ⑤) el NMS pasa la alarma raíz a la gestión de servicio, que pregunta al inventario qué servicios cuelgan de la tarjeta y recibe la lista: unos 205 clientes, dos con acuerdo de nivel de servicio. En los avisos (⑥ y ⑦) la gestión de servicio publica una falla masiva para atención y arranca el reloj de los acuerdos en el BSS. En el cierre (⑧ a ⑩) la alarma se despeja, la gestión de servicio comprueba que los servicios volvieron y avisa a los dos. A la derecha, cuánto tarda cada fase.* ([ver el diagrama](https://aaramirez.github.io/oss/10-gestion-de-servicio.html#10-diagrama-1))

Fíjate en el orden. La gestión de servicio no espera a que los clientes llamen: el aviso a atención (⑥) sale segundos después de la alarma. Esa es la diferencia entre un operador que se entera de sus fallas por el teléfono y uno que se adelanta. En el capítulo 45 de «Cómo funciona un telco», [Cuando se corta la fibra](https://aaramirez.github.io/telco/45-cuando-se-corta-la-fibra.html), está el mismo recorrido visto desde el NOC.

### Práctica (en la terminal): Mira qué trae una alarma estándar

La especificación de la API de alarmas del TM Forum, TMF642, es pública en GitHub. Vas a descargarla y mirar qué campos lleva una alarma: entre ellos, los que sirven para pasar de la alarma al servicio. Solo descargas un archivo a tu carpeta actual.

```
# Windows (PowerShell)
curl.exe -sL -o tmf642.json https://raw.githubusercontent.com/tmforum-apis/TMF642_AlarmManagement/main/TMF642-Alarm-v4.0.0.swagger.json
$d = Get-Content tmf642.json -Raw | ConvertFrom-Json
$d.definitions.Alarm.properties.PSObject.Properties.Name
$d.definitions.Alarm.properties.serviceAffecting
$d.definitions.Alarm.properties.isRootCause

# macOS y Linux
curl -sL -o tmf642.json https://raw.githubusercontent.com/tmforum-apis/TMF642_AlarmManagement/main/TMF642-Alarm-v4.0.0.swagger.json
python3 -c "import json; print(list(json.load(open('tmf642.json'))['definitions']['Alarm']['properties']))"
grep -A 3 '"serviceAffecting": {' tmf642.json
grep -A 3 '"isRootCause": {' tmf642.json
```

1. En la lista de campos, busca `alarmedObject` (el equipo o la pieza que falló), `perceivedSeverity` (la gravedad), `probableCause` (la causa probable) y `alarmRaisedTime` (cuándo empezó).
2. Busca los tres que miran hacia el servicio: `serviceAffecting` (si afecta al servicio), `affectedService` (qué servicios) e `isRootCause` (si es la causa raíz). Lee sus descripciones.
3. Busca también `correlatedAlarm` y `parentAlarm`: así una alarma de una ONT dice «yo soy consecuencia de aquella». Borra el archivo al terminar.

**Qué observar:** la alarma estándar ya tiene un lugar para decir a qué servicios afecta, pero alguien tiene que llenarlo, y el equipo no lo sabe: la OLT no conoce a sus clientes. Ese campo lo completa la gestión de servicio cruzando la alarma con el inventario. Fíjate también en que la gravedad se describe como compatible con la norma UIT-T X.733: las alarmas de telecomunicaciones usan las mismas palabras desde hace décadas.

## El modelo de servicio y el análisis de impacto

Para responder «¿a quién afecta?», la gestión de servicio necesita un **modelo de servicio** (*service model*): un mapa de **dependencias** (*dependencies*) que dice qué necesita cada servicio para funcionar. El servicio de Internet de Carmen necesita su ONT; la ONT necesita la caja `NAP-ACA-14`, que necesita el splitter del armario `ARM-ACA-01`, que necesita el puerto PON `0/5/3`, que necesita la tarjeta 5 de la `OLT-NORTE-1`. Y además necesita una sesión en el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha), el equipo que la conecta a Internet.

Ese mapa es un **grafo** (*graph*): puntos unidos por flechas que dicen «esto depende de aquello». El **análisis de impacto** (*impact analysis*) recorre el grafo hacia arriba desde lo que falló, y marca todo lo que queda sin su dependencia. Si falla la tarjeta 5, el recorrido sube por los 8 puertos PON, las 32 cajas de las manzanas, las ONT y los servicios, hasta llegar a los clientes.

*Diagrama: **El modelo de servicio de Las Acacias.** El grafo se lee de abajo hacia arriba. Abajo, la tarjeta 5 de la `OLT-NORTE-1` con sus 8 puertos PON; del puerto `0/5/3` sale un splitter del armario hacia cuatro cajas de manzana (de la 13 a la 16); de la `NAP-ACA-14` cuelgan las ONT de la manzana, entre ellas la de Carmen (`0/5/3/5`) y la de la farmacia. Encima de cada ONT, sus servicios (Internet y voz), y arriba de todo, los clientes. A la derecha, el par de BNG: `BNG-NORTE-1` y `BNG-NORTE-2`, unidos por una flecha punteada de respaldo. Las flechas llenas son dependencias estrictas (si falla lo de abajo, falla lo de arriba); la punteada es una dependencia con respaldo (si falla uno, el otro lo cubre). En naranja, lo que queda afectado si se cae la tarjeta.* ([ver el diagrama](https://aaramirez.github.io/oss/10-gestion-de-servicio.html#10-diagrama-2))

Hay dos tipos de dependencia, y la diferencia importa mucho. Una **dependencia estricta** dice: si falla lo de abajo, falla lo de arriba. La ONT de Carmen depende así de su puerto PON: no tiene otro camino. Una **dependencia con respaldo** (*redundancy*) dice: si falla uno, otro lo cubre. Las sesiones de Las Acacias dependen así de los BNG: si cae el `BNG-NORTE-1`, las sesiones se rearman en el `BNG-NORTE-2` en segundos o minutos. El servicio no queda **caído** (*down*), queda **degradado** (*degraded*): funciona, quizá con un corte breve o con menos margen, y sin respaldo hasta que el principal vuelva. El curso [BNG](https://aaramirez.github.io/bng/temario.html) explica cómo funciona esa redundancia por dentro.

El análisis de impacto también tiene que distinguir la **causa raíz** de los **síntomas**. Cuando cae la tarjeta, cada ONT manda su alarma de pérdida de señal, y cada sesión del BNG se cierra. Son cientos de eventos, pero un solo problema. La gestión de servicio abre **un** problema de servicio con la lista de afectados colgando de él, no doscientos tickets.

Por último, el impacto no se mide solo en clientes. Doscientos clientes residenciales y una farmacia con acuerdo de nivel de servicio no pesan lo mismo, y un hospital o una central de emergencias pesan más que todos. Por eso el modelo guarda, para cada servicio, su **prioridad** y lo que se le prometió.

> **Laboratorio interactivo: Impacto de servicio**
>
> Elige qué falla: la ONT de Carmen, la caja de su manzana, el puerto PON, la tarjeta 5 completa o el BNG principal. Mira cómo se pinta el grafo de dependencias, cuántos servicios y clientes quedan caídos o degradados, y qué acuerdos de nivel de servicio quedan comprometidos. Con el BNG, prueba con y sin el respaldo del `BNG-NORTE-2`.
>
> Números de ejemplo: unas 205 casas con servicio en Las Acacias, 26 en el puerto 0/5/3 y 7 en la manzana 14; unos 12.500 clientes en toda la central Norte. Cada cliente tiene, en promedio, dos servicios (Internet y voz).
>
> Se usa en la página: https://aaramirez.github.io/oss/10-gestion-de-servicio.html#10-lab-1

## Calidad del servicio y acuerdos de nivel de servicio

Que el servicio funcione no basta: tiene que funcionar **bien**. La calidad de un servicio de Internet se mide con unos pocos números: la **disponibilidad** (*availability*), el porcentaje del tiempo en que funciona; la **latencia** (*latency*), cuánto tarda un paquete en ir y volver; la **variación de la latencia** (*jitter*), que arruina las llamadas y los videos; la **pérdida de paquetes** (*packet loss*), y la **velocidad** que efectivamente llega. El capítulo 26 de «Cómo funciona un telco», [Calidad de servicio](https://aaramirez.github.io/telco/26-calidad-de-servicio.html), explica cómo la red reparte su capacidad para cuidar esos números.

Para un cliente residencial, esos números se miden como promedios del barrio. Para un **cliente empresa** (*business customer*), en cambio, se ponen por escrito. Un **acuerdo de nivel de servicio** (*Service Level Agreement*, **SLA**) es la parte del contrato que dice qué calidad promete el operador, cómo se mide y qué pasa si no la cumple. Un SLA típico de un enlace de empresa promete tres cosas:

- **Disponibilidad mensual**: por ejemplo, 99,9 %.
- **Tiempo de reparación** (*time to repair*): por ejemplo, el servicio vuelve en menos de 4 horas desde que se abre el reclamo.
- **Parámetros de calidad**: latencia máxima hasta un punto acordado, pérdida de paquetes máxima.

La industria separa tres palabras que se confunden. El **SLA** es el compromiso con el cliente, con consecuencias. El **SLO** (*Service Level Objective*, objetivo de nivel de servicio) es la meta interna, más exigente que el SLA, para tener margen. Y el **KPI** (*Key Performance Indicator*, indicador clave de desempeño) es lo que se mide: los minutos de caída, la latencia de cada hora. A los indicadores que miden la calidad como la siente el cliente (no como la ve el equipo) se les llama **KQI** (*Key Quality Indicator*, indicador clave de calidad).

Los porcentajes de disponibilidad engañan a la intuición: 99 % suena casi perfecto, pero en un mes de 30 días son más de 7 horas de caída. La cuenta es simple: un mes tiene 30 × 24 × 60 = 43.200 minutos, y lo que no está disponible es lo que se permite caer.

*Diagrama: **Cuánto se puede caer un servicio en un mes de 30 días.** Cinco barras horizontales, una por cada compromiso de disponibilidad: 99 % (432 minutos, 7,2 horas), 99,5 % (216 minutos, 3,6 horas), 99,9 % (43,2 minutos), 99,95 % (21,6 minutos) y 99,99 % (4,3 minutos). Cada «nueve» más divide el tiempo permitido por diez. A la derecha de cada barra, para qué tipo de servicio suele usarse: residencial sin compromiso escrito, pyme, empresa, empresa con enlace de respaldo y servicios críticos. La línea vertical marca la caída de la tarjeta 5 del ejemplo, de 5 horas y 40 minutos.* ([ver el diagrama](https://aaramirez.github.io/oss/10-gestion-de-servicio.html#10-diagrama-3))

En el ejemplo de este capítulo, la cuadrilla cambió la tarjeta y el servicio volvió a las 8:52: 340 minutos de caída. Para un cliente con un SLA de 99,9 % (43,2 minutos al mes), esa sola falla rompe el compromiso casi ocho veces. Para uno de 99,5 % (216 minutos), también lo rompe. Solo un compromiso de 99 % (432 minutos) la aguanta, y con poco margen para el resto del mes.

## Reporte de cumplimiento y penalidades

Al cierre de cada mes, la gestión de servicio calcula para cada cliente con SLA si cumplió. La cuenta parece sencilla, pero los contratos tienen letra chica que el sistema tiene que conocer.

**Qué cuenta como caída.** Lo normal es contar el tiempo desde que el servicio deja de funcionar hasta que vuelve. Pero ¿desde cuándo? Puede ser desde que el monitoreo lo detecta o desde que el cliente reclama, y el contrato lo tiene que decir. Un operador que mide con su propio monitoreo, y no con los reclamos, tiene números más honestos y discusiones más cortas.

**Qué se excluye.** Casi todos los contratos descuentan el **mantenimiento programado** (*planned maintenance*), avisado con anticipación y en una ventana acordada; las fallas causadas por el cliente (desenchufó el equipo, cortó la fibra al remodelar) y las de **fuerza mayor** (*force majeure*), como un terremoto. Por eso la alarma estándar tiene un campo para marcar que la caída era planificada (`plannedOutageIndicator`).

**Cuánto se paga.** La **penalidad** (*penalty*), que muchos contratos llaman **crédito de servicio** (*service credit*), suele ser un descuento en la factura siguiente, escalonado según cuánto faltó. Por ejemplo: si la disponibilidad queda hasta medio punto por debajo de lo prometido, 10 % de la mensualidad; hasta un punto, 25 %; más, 50 %. El descuento lo aplica el BSS, pero el número lo calcula el OSS.

El resultado es un **reporte de cumplimiento** (*SLA compliance report*) por cliente y por mes, con la disponibilidad medida, los incidentes que la bajaron, las exclusiones aplicadas y la penalidad. A los clientes grandes se les manda; a los de la gerencia, se les resume: cuántos acuerdos se cumplieron y cuánto se pagó en créditos.

> **Laboratorio interactivo: Calculadora de SLA**
>
> El Colegio Los Álamos tiene un enlace de empresa en Las Acacias con un SLA mensual y una mensualidad de 450. Mueve los minutos de caída del mes, los minutos de mantenimiento programado y avisado, y el compromiso de disponibilidad. Mira la disponibilidad que resulta, si cumple y cuánto descuento le toca, con la escala de penalidades del contrato.
>
> Mes de 30 días: 43.200 minutos. Escala de penalidades de ejemplo, sobre la mensualidad de 450: hasta medio punto por debajo del compromiso, 10 %; hasta un punto, 25 %; más de un punto, 50 %.
>
> Se usa en la página: https://aaramirez.github.io/oss/10-gestion-de-servicio.html#10-lab-2

> **Un caso real.** Un operador FTTH de la región calculaba la disponibilidad de sus clientes empresa a partir de los tickets: la caída empezaba cuando el cliente llamaba. Un cliente con monitoreo propio le mostró que sus caídas empezaban, en promedio, cuarenta minutos antes de la llamada, el tiempo que tardaba alguien en darse cuenta y llamar. La discusión duró meses. El operador cambió de fuente: pasó a contar la caída desde la alarma del equipo, cruzada con el inventario de servicios, y a mandar el reporte mensual con el detalle de cada incidente. Los números de disponibilidad bajaron un poco, pero los reclamos por el SLA casi desaparecieron, porque ya no había dos versiones de la misma caída.

## El estado del servicio en la pantalla de atención

Todo lo anterior sirve de poco si no llega a quien habla con el cliente. Cuando Carmen llama a las 7:50 del domingo, la agente Lucía no debería tener que abrir el NMS ni preguntarle al NOC: su pantalla del **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente) debería mostrarle el estado del servicio en una mirada.

*Diagrama: **El estado del servicio en la pantalla de Lucía.** Una maqueta de la ficha de Carmen en el CRM. Arriba, los datos de la clienta y su producto, «Hogar 500 + Voz». En el centro, un recuadro naranja con la falla masiva: «Falla en la zona: tarjeta 5 de la OLT-NORTE-1, desde las 3:12; cuadrilla trabajando; regreso estimado 9:00». Debajo, el estado de cada servicio (Internet y voz caídos), la última señal de la ONT y el número del problema de servicio al que se asocia la llamada. A la derecha, de dónde sale cada dato: el CRM pone la ficha, el inventario de servicios pone la relación con la red, la gestión de servicio pone la falla y el estado, y el NMS, la última señal.* ([ver el diagrama](https://aaramirez.github.io/oss/10-gestion-de-servicio.html#10-diagrama-4))

Con esa pantalla, la llamada dura un minuto: «Carmen, hay una falla en su zona que estamos reparando, esperamos que vuelva a las 9:00». Lucía no abre un ticket nuevo: **asocia** la llamada al problema de servicio que ya existe. Eso tiene dos ventajas. La primera, que cuando el problema se cierra, todos los tickets asociados se cierran con él y cada cliente puede recibir un aviso. La segunda, que la cantidad de llamadas asociadas mide el impacto real: si a un problema de 205 clientes se asocian 90 llamadas, la falla dolió.

Muchos operadores van un paso más allá y muestran la falla **antes** de que el cliente llame: un mensaje automático en la respuesta de voz interactiva («detectamos una falla en su zona»), una notificación en la app o un aviso en la página. Cómo se arman esos avisos y cómo se miden las llamadas evitadas se ve en el curso [Cómo funciona un call center](https://aaramirez.github.io/call-center/temario.html).

En la API, la pantalla de atención consulta el inventario de servicios con la **TMF638** (*Service Inventory*), que devuelve los servicios del cliente con su estado, y la gestión de servicio con la TMF656, que dice si hay un problema abierto que los afecta.

## Pruebas de servicio de punta a punta

Hasta aquí, la gestión de servicio esperó a que algo fallara. Pero hay fallas que no producen alarmas: un enlace que pierde el 2 % de los paquetes, una ruta que se volvió lenta, un servidor de nombres que contesta tarde. El equipo está «arriba» y el cliente se queja igual. Para verlas, hay que **probar el servicio como lo usa el cliente**, de punta a punta.

Esas pruebas se llaman **pruebas activas** o **monitoreo sintético** (*synthetic monitoring*): el operador genera tráfico de prueba y mide lo que le pasa. Hay varias formas, todas basadas en normas públicas:

- **Desde el equipo del cliente.** La norma **TR-143** del Broadband Forum define pruebas que la ONT puede hacer por orden del ACS: descargar y subir un archivo para medir la velocidad, o mandar paquetes de eco para medir la latencia. Así se mide la experiencia en la casa sin mandar a nadie. Cómo se ordenan esas pruebas está en el curso [Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html).
- **Entre puntos de la red.** El protocolo **TWAMP** (*Two-Way Active Measurement Protocol*, protocolo de medición activa de dos vías), de la [RFC 5357](https://www.rfc-editor.org/rfc/rfc5357), mide latencia, variación y pérdida entre dos equipos de la red, todo el tiempo.
- **En enlaces Ethernet de empresa.** La norma UIT-T **Y.1731** agrega mediciones parecidas dentro de la propia red Ethernet.

Las pruebas se usan de tres formas. **Al activar**: el capítulo 8 dijo que la orden se cierra cuando la red confirma; una prueba de velocidad al final del alta es la confirmación más fuerte. **Al atender un reclamo**: «me anda lento» se responde con una medición, no con una opinión. **Siempre**: pruebas periódicas en puntos elegidos detectan la degradación antes que los clientes.

### Práctica (en la terminal): Una prueba sintética desde tu computadora

Vas a hacer, en pequeño, lo que hace una sonda de monitoreo sintético: medir cuánto tarda cada etapa de una visita a una página web y cuánto varía la latencia. Solo haces unas pocas consultas a sitios públicos.

```
# Windows (PowerShell)
curl.exe -s -o NUL -w "dns %{time_namelookup} s | conexion %{time_connect} s | cifrado %{time_appconnect} s | primer byte %{time_starttransfer} s | total %{time_total} s\n" https://www.example.com
curl.exe -s -o NUL -w "dns %{time_namelookup} s | conexion %{time_connect} s | cifrado %{time_appconnect} s | primer byte %{time_starttransfer} s | total %{time_total} s\n" https://www.example.com
ping -n 20 1.1.1.1

# macOS y Linux
curl -s -o /dev/null -w "dns %{time_namelookup} s | conexion %{time_connect} s | cifrado %{time_appconnect} s | primer byte %{time_starttransfer} s | total %{time_total} s\n" https://www.example.com
curl -s -o /dev/null -w "dns %{time_namelookup} s | conexion %{time_connect} s | cifrado %{time_appconnect} s | primer byte %{time_starttransfer} s | total %{time_total} s\n" https://www.example.com
ping -c 20 1.1.1.1
```

1. Corre la línea de `curl` dos veces y compara: la primera suele tardar más en `dns`, porque la segunda encuentra el nombre ya guardado.
2. Mira el `ping`: anota el mínimo, el promedio y el máximo, y si se perdió algún paquete.
3. Si quieres comparar con una prueba de velocidad completa, abre `https://speed.cloudflare.com/` en el navegador y mira la latencia, la variación (*jitter*) y la pérdida que reporta.

**Qué observar:** cada número es un indicador que la gestión de servicio podría vigilar. Los tiempos son acumulados: cada etapa incluye las anteriores. La diferencia entre el mínimo y el máximo del `ping` es la variación de la latencia, que una llamada de voz sufre más que una descarga. Tus valores dependen de tu conexión, de tu operador y de la hora: una sonda de verdad repite la misma prueba cada pocos minutos desde el mismo lugar, y lo que mira es el cambio.

> **En la práctica.** Si trabajas en atención, antes de abrir un ticket mira si el cliente ya está dentro de un problema de servicio abierto: asociar la llamada ahorra trabajo y mide el impacto. Si trabajas con clientes empresa, conoce el SLA de cada uno, sobre todo la letra chica: desde cuándo cuenta la caída y qué se excluye. Si trabajas en el NOC, una alarma sin servicios asociados es una pregunta abierta: o no afecta a nadie, o el inventario de servicios está incompleto. Y si trabajas en finanzas, los créditos por SLA son un costo que se puede medir y bajar.

Lo que te llevas de este capítulo cabe en una frase: **la red se mide por sus equipos; el cliente, por su servicio. El OSS une las dos miradas.**

### Pruébate

- **¿Qué le aporta la gestión de servicio a una alarma que ya correlacionó el NMS?**
  Respuesta: La traduce a servicios, clientes y compromisos: cruza la alarma raíz con el inventario de servicios para saber qué servicios dependen del equipo, de qué clientes son y qué se les prometió.
- **¿Qué diferencia hay entre una dependencia estricta y una con respaldo?**
  Respuesta: En la estricta, si falla lo de abajo, falla lo de arriba (la ONT y su puerto PON). En la de respaldo, otro elemento cubre al que falló y el servicio queda degradado en lugar de caído (los dos BNG).
- **¿Cuántos minutos puede caerse al mes un servicio con un SLA de 99,9 %, en un mes de 30 días?**
  Respuesta: 43,2 minutos: el 0,1 % de 43.200 minutos.
- **¿Qué diferencia hay entre un SLA, un SLO y un KPI?**
  Respuesta: El SLA es el compromiso con el cliente, con penalidades; el SLO es la meta interna, más exigente; el KPI es lo que se mide.
- **¿Por qué Lucía debe asociar la llamada de Carmen al problema de servicio en lugar de abrir un ticket nuevo?**
  Respuesta: Porque así, al cerrar el problema, se cierran todos los tickets asociados y se puede avisar a cada cliente, y porque la cantidad de llamadas asociadas mide el impacto real de la falla.
- **¿Para qué sirven las pruebas activas si el NMS ya recibe las alarmas?**
  Respuesta: Para ver las fallas que no producen alarmas, como la pérdida de paquetes o la lentitud, midiendo el servicio como lo usa el cliente.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué define la recomendación UIT-T X.733 y qué niveles de gravedad tiene una alarma?
   Pista: busca «ITU-T X.733 perceived severity».
2. ¿Qué es el MTTR y en qué se diferencia del MTBF?
   Pista: busca «MTTR MTBF disponibilidad fórmula».
3. ¿Cómo se calcula la disponibilidad de dos equipos en paralelo, cuando basta con que funcione uno?
   Pista: busca «disponibilidad en serie y en paralelo».
4. ¿Qué es un percentil 95 y por qué se usa para medir la latencia en lugar del promedio?
   Pista: busca «percentile latency p95 p99».
5. ¿Qué es el NPS y cómo se relaciona con la calidad que percibe el cliente?
   Pista: busca «Net Promoter Score telecomunicaciones».

### Para saber más

- [NMS: la gestión de red, el curso de las alarmas y el monitoreo](https://aaramirez.github.io/nms/temario.html) · curso
- [Cuando se corta la fibra: alarmas y monitoreo proactivo, capítulo 45 de Cómo funciona un telco](https://aaramirez.github.io/telco/45-cuando-se-corta-la-fibra.html) · lectura
- [TMF642 Alarm Management: especificación en GitHub (TM Forum, inglés)](https://github.com/tmforum-apis/TMF642_AlarmManagement) · norma
- [RFC 5357: Two-Way Active Measurement Protocol (inglés)](https://www.rfc-editor.org/rfc/rfc5357) · norma
- [Service-level agreement (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Service-level_agreement) · lectura
