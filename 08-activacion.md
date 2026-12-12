---
titulo: "Activación: hablarle a la OLT, al ACS y al RADIUS"
curso: "OSS: los sistemas que operan la red"
posicion: "Capítulo 08 de 12"
url: https://aaramirez.github.io/oss/08-activacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Activación: hablarle a la OLT, al ACS y al RADIUS

*Al final de la cadena, alguien tiene que escribirle a cada equipo de la red en su propio idioma. Este capítulo muestra cómo una orden genérica se vuelve comandos de cada fabricante, por qué protocolos viajan, a qué tres sistemas llega un alta de fibra y cómo se comprueba que el cambio quedó.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/oss/08-activacion.html.

El viernes a las 10:58:14, el orquestador le entrega a la activación una tarea de cinco líneas: activar la ONT con serie `EJMP0002D214` como número 5 del puerto `0/5/3` de la `OLT-NORTE-1`, con el perfil de 500/250 megas y sus servicios de Internet, voz y gestión. La activación no sabe nada de Carmen ni de su pedido. Sabe otra cosa, igual de importante: que la `OLT-NORTE-1` es de la marca A, que esa marca se configura por consola, cómo se llama allí el perfil de 500/250 y qué contesta cuando algo sale mal.

Dos segundos después la OLT contesta «hecho». La activación no le cree del todo: le pregunta enseguida si la ONT está en línea, con qué serie y con cuánta luz. Recién cuando la OLT dice «en línea, `EJMP0002D214`, −21,4 dBm», el paso se da por cumplido.

Este capítulo trata de esa última pieza del OSS, la que finalmente toca la red: cómo se separa preparar de encender, cómo un mismo pedido se traduce al idioma de cada fabricante, por qué protocolos viajan esos pedidos, qué se le pide a cada uno de los tres destinos de un alta de fibra y cómo se comprueba que el cambio quedó. Lo que pasa dentro de cada equipo es de sus propios cursos; aquí se ve la conversación desde el lado del OSS.

> **Imagínalo así.** Piensa en una empresa que tiene que dar la misma instrucción a tres fábricas de tres países: una en Brasil, una en Alemania y una en Japón. Nadie en la oficina central habla los tres idiomas, así que hay tres intérpretes, uno por fábrica. La oficina escribe la instrucción una sola vez, en su idioma, y cada intérprete la traduce, con los nombres y las costumbres de su fábrica. Y una buena oficina no se queda con el «entendido» de cada intérprete: a la hora pide una foto de la línea de producción para comprobar que el cambio se hizo.

## Aprovisionar y activar: preparar y encender

En el lenguaje de los operadores se usan dos verbos que parecen sinónimos y no lo son.

**Aprovisionar** (*to provision*) es **preparar**: dejar en la red todo lo que un servicio va a necesitar, cargado pero todavía sin efecto. Para Carmen, el aprovisionamiento ocurrió el miércoles por la noche, apenas se reservaron los recursos: la `OLT-NORTE-1` recibió el **pre-registro** de la ONT número 5 del puerto `0/5/3`, con la serie que todavía nadie conocía y el perfil de velocidad, a la espera de un equipo que se presentara.

**Activar** (*to activate*) es **encender**: el cambio que hace que el servicio empiece a funcionar. Para Carmen, la activación fue el viernes a las 10:58, cuando el técnico ya había conectado la ONT y la activación le dio a la OLT la serie real, le habilitó los servicios y avisó al RADIUS y al ACS.

La separación tiene dos ventajas. La primera es que **reparte el riesgo**: lo que puede fallar por datos (un perfil que no existe, un número ocupado) falla el miércoles, cuando hay tiempo de corregirlo, y no el viernes con el técnico en la sala. La segunda es que **acorta la visita**: el día de la instalación solo queda encender lo que ya estaba listo, y eso tarda segundos.

Llevada al extremo, la separación permite la **instalación sin contacto** (*zero-touch provisioning*): si el pre-registro trae todo, incluida la serie de la ONT que se va a llevar, la OLT activa el servicio sola en cuanto el equipo se conecta, sin que nadie del OSS mueva un dedo. El capítulo 40 de «Cómo funciona un telco», [Una instalación sin tocar nada](https://aaramirez.github.io/telco/40-una-instalacion-sin-tocar-nada.html), recorre ese camino desde el lado de la red. En Fibra Ejemplo la serie la decide el técnico en la casa, al tomar una ONT cualquiera de su camioneta, así que la activación necesita ese último dato del cierre de campo.

*Diagrama: **Aprovisionar y activar en el alta de Carmen.** Una línea de tiempo de izquierda a derecha. A la izquierda, el miércoles por la noche, en violeta, el aprovisionamiento: el pre-registro de la ONT 5 en el puerto `0/5/3`, sin serie, y la reserva del perfil; todo cargado e inactivo. En el medio, el viernes por la mañana, en verde, la instalación: Jorge conecta la ONT y la app devuelve la serie `EJMP0002D214`. A la derecha, en azul, la activación: la OLT recibe la serie y habilita los servicios, el ACS prepara el perfil del equipo y el RADIUS crea la cuenta; después, la verificación. Debajo de cada etapa, qué puede fallar en ella y cuánto tiempo hay para corregirlo: días en el aprovisionamiento, minutos en la activación.* ([ver el diagrama](https://aaramirez.github.io/oss/08-activacion.html#08-diagrama-1))

## Adaptadores por fabricante: una orden y muchas formas de ejecutarla

Fibra Ejemplo tiene OLT de dos marcas, A y B, y algunas de la marca A son de una generación vieja. Las tres hacen lo mismo: dan de alta una ONT en un puerto y le habilitan servicios. Pero cada una lo pide distinto: con otros comandos, otros nombres para los puertos, otros nombres para los perfiles y otras respuestas cuando algo falla.

Si el orquestador tuviera que saber todo eso, cada fabricante nuevo obligaría a cambiar los flujos. Para evitarlo, entre el orquestador y los equipos hay **adaptadores** (*adapters*), uno por fabricante o por familia de equipos: programas pequeños que reciben una **orden genérica**, escrita en el idioma del OSS, y la traducen al idioma del equipo. La orden genérica de Carmen es esta:

```
accion:  activar-acceso
olt:     OLT-NORTE-1        puerto: 0/5/3      onu: 5
serie:   EJMP0002D214
perfil:  acceso-500-250
servicios:
  - internet  vlan 100
  - voz       vlan 30
  - gestion   vlan 50
orden:   OS-77120
```

Un adaptador hace mucho más que traducir comandos. Sus tareas son cinco:

- **Traducir nombres.** El OSS dice `0/5/3`; una OLT lo llama así, otra `1-1-5-3` y otra le pone un nombre de interfaz. El perfil `acceso-500-250` del catálogo existe en cada OLT con un nombre local distinto.
- **Traducir operaciones.** Una sola orden genérica puede ser un comando, diez comandos o un documento con toda la configuración.
- **Manejar la sesión.** Conectarse, autenticarse, respetar cuántas conexiones admite el equipo a la vez y cerrar bien.
- **Traducir respuestas.** Cada equipo informa los errores a su manera. El adaptador los convierte a la lista común del OSS, y sobre todo dice si un error es **pasajero** (el equipo está ocupado) o **definitivo** (la serie ya está registrada en otro puerto), la distinción de la que depende todo lo que hace el orquestador (capítulo 7).
- **Conocer las versiones.** El mismo modelo de OLT puede cambiar de comandos con una actualización de su software interno, el **firmware**. El adaptador sabe qué versión tiene cada equipo y habla en consecuencia.

Lo que hace que la arquitectura funcione es que **el contrato entre el orquestador y los adaptadores no cambia**. Agregar la marca C es escribir y probar un adaptador; el catálogo, los flujos y el BSS no se enteran. Esa misma idea de una orden de recurso genérica es la que estandariza la API **TMF702** (*Resource Activation*, activación de recursos) del TM Forum, del lado de arriba de los adaptadores.

*Diagrama: **Una orden, tres dialectos.** A la izquierda, en violeta, la orden genérica de activación de Carmen, la misma para todas las OLT. En el medio, tres adaptadores. A la derecha, lo que sale de cada uno: para la marca A, unas líneas de comandos de consola; para la marca B, un documento XML que viaja por NETCONF; para la marca A vieja, una sola línea de TL1 con sus campos separados por dos puntos. Debajo de cada salida, la respuesta del equipo en su propio formato y, a la derecha de todo, la misma respuesta traducida por el adaptador a la lista común del OSS: «hecho» o «error pasajero» o «error definitivo».* ([ver el diagrama](https://aaramirez.github.io/oss/08-activacion.html#08-diagrama-2))

En muchos operadores, sobre todo medianos y pequeños, una parte de este trabajo la hace un **gestor de OLT** (*OLT management platform*): un software que ya habla con varias marcas de OLT y ofrece hacia arriba una sola API. En ese caso, el adaptador del OSS le habla al gestor y no a cada OLT. Esos productos (SmartOLT es un ejemplo conocido en la región, junto con las plataformas de los propios fabricantes) se estudian en el curso [Gestores de OLT](https://aaramirez.github.io/gestores-de-olt/temario.html).

> **Laboratorio interactivo: Un pedido, tres marcas**
>
> Elige una operación (el alta de Carmen, un cambio de plan de 200 a 500 megas o una baja) y una de las tres OLT. Mira lo que genera el adaptador para cada una, cómo cambian los nombres del puerto y del perfil, y qué responde el equipo. Después elige una respuesta de error y mira cómo la traduce el adaptador a la lista común del OSS.
>
> Los comandos y los mensajes de los equipos son ilustrativos: imitan estilos comunes, pero no son los de un fabricante real.
>
> Se usa en la página: https://aaramirez.github.io/oss/08-activacion.html#08-lab-1

## Cómo se habla con los equipos: consola, NETCONF y YANG, APIs REST y protocolos viejos

Los adaptadores usan cuatro familias de protocolos para hablar con los equipos, que conviven en casi cualquier red porque los equipos duran muchos años.

### La consola (CLI)

La **CLI** (*Command Line Interface*, interfaz de línea de comandos) es la pantalla de texto donde un ingeniero escribe comandos y lee respuestas. Se accede por **SSH** (*Secure Shell*, intérprete seguro), un protocolo que cifra la conexión; su antecesor, **Telnet**, mandaba todo sin cifrar, contraseñas incluidas, y hoy no debería usarse.

Un adaptador por CLI hace lo mismo que el ingeniero: escribe comandos y lee la pantalla. Es lo más universal, porque casi todo equipo tiene consola, y lo más frágil, porque la consola está hecha para personas. El adaptador tiene que reconocer en el texto de la respuesta si el comando funcionó, lo que se llama, con desdén, **raspado de pantalla** (*screen scraping*). Si el fabricante cambia una coma en un mensaje con una actualización, el adaptador puede dejar de entender.

### NETCONF y YANG

Para resolver esa fragilidad, la **IETF** (*Internet Engineering Task Force*, el grupo que publica las normas de Internet) creó **NETCONF** (*Network Configuration Protocol*, protocolo de configuración de red), descrito en la [RFC 6241](https://www.rfc-editor.org/rfc/rfc6241). NETCONF habla con el equipo por SSH, pero en lugar de texto para personas intercambia documentos **XML** (*Extensible Markup Language*, lenguaje de marcado extensible) con una estructura fija, pensados para programas.

La estructura la fija **YANG** (*Yet Another Next Generation*, «otra más de nueva generación», un nombre con humor), el lenguaje de la [RFC 7950](https://www.rfc-editor.org/rfc/rfc7950) para describir **modelos de datos** (*data models*): qué se puede configurar en un equipo, con qué nombre, de qué tipo y con qué reglas. Un modelo YANG dice, por ejemplo, que una ONT tiene una «serie esperada» de tal formato y un «número de ONU» entre 0 y 253. Los modelos pueden ser de la IETF (interfaces, rutas), del **Broadband Forum** (el consorcio de banda ancha, que publicó en su TR-385 los modelos de las redes ópticas pasivas) o de cada fabricante.

NETCONF trae tres ideas que la CLI no tiene:

- **Varios almacenes de configuración** (*datastores*): la configuración en uso (`running`) y un borrador (`candidate`). Los cambios se escriben en el borrador, se **validan** contra el modelo y recién después se **confirman** (`commit`) de una sola vez.
- **Todo o nada.** Si un cambio de diez partes tiene una mala, no se aplica ninguna. Es la transacción que en el capítulo 7 no existía entre sistemas, pero que sí existe dentro de un equipo con NETCONF.
- **Confirmación con vuelta atrás** (*confirmed commit*): se confirma un cambio «a prueba»; si nadie lo vuelve a confirmar en unos minutos, el equipo vuelve solo a la configuración anterior. Es el seguro contra el cambio que deja al equipo sin gestión.

*Diagrama: **Una sesión NETCONF para activar la ONT de Carmen.** Dos participantes, el adaptador y la OLT de la marca B; el tiempo corre hacia abajo. En la apertura, la conexión SSH y ① ② el intercambio de `hello`, donde cada lado dice qué capacidades y modelos YANG conoce. En el cambio: ③ `lock` sobre el borrador para que nadie más lo toque; ④ `edit-config` con el XML de la ONT 5; ⑤ `validate`; ⑥ `commit`, y ⑦ `unlock`; cada uno con su respuesta `ok`. En la lectura: ⑧ `get` del estado de la ONT y ⑨ la respuesta con `onu-presence-state` y la serie detectada. Al final, ⑩ `close-session`. A la derecha, las fases y cuántas idas y vueltas cuesta cada una.* ([ver el diagrama](https://aaramirez.github.io/oss/08-activacion.html#08-diagrama-3))

Sobre la misma base existe **RESTCONF** ([RFC 8040](https://www.rfc-editor.org/rfc/rfc8040)), que lleva los mismos modelos YANG por HTTP, con **JSON** (*JavaScript Object Notation*, un formato de texto con campos con nombre) en lugar de XML, y en los equipos más nuevos aparece **gNMI** (*gRPC Network Management Interface*), una alternativa más rápida pensada para la telemetría, que es tema del curso NMS.

### APIs REST de los fabricantes y de los gestores

Muchos sistemas no exponen NETCONF sino su propia **API REST**: pedidos HTTP con datos en JSON, con la forma que decidió su fabricante. Es el caso de casi todos los ACS, de los RADIUS modernos, de las plataformas de voz y de los gestores de OLT. Son fáciles de usar desde cualquier lenguaje de programación, pero cada una es distinta: el adaptador vuelve a ser imprescindible.

### Los protocolos viejos: TL1 y SNMP

Dos protocolos de otra época siguen vivos en equipos que nadie reemplazó. **TL1** (*Transaction Language 1*, lenguaje de transacciones 1), creado en los años ochenta para las redes telefónicas, manda comandos de una sola línea con campos separados por dos puntos y termina cada uno con punto y coma; es rígido y antiguo, pero muy predecible. **SNMP** (*Simple Network Management Protocol*, protocolo simple de gestión de red) es sobre todo para leer el estado de los equipos, que es trabajo del NMS; su operación de escritura (`SET`) se usó para configurar, pero hoy se evita.

| Familia | Cómo viaja | Para quién está hecho | Fuerte en | Débil en |
|---|---|---|---|---|
| CLI | Texto por SSH | Personas | Está en todos los equipos | Leer respuestas pensadas para humanos |
| NETCONF y YANG | XML por SSH | Programas | Modelos, validación, todo o nada | No todos los equipos lo tienen completo |
| RESTCONF y APIs REST | JSON por HTTP | Programas | Fácil de programar | Cada API REST es distinta |
| TL1 | Texto rígido | Programas y personas | Predecible | Antiguo, cada vez menos equipos |
| SNMP | UDP | Programas | Leer estado y contadores | Configurar: no se recomienda |

### Práctica (en la terminal): Lee el modelo YANG de una ONT

El Broadband Forum publica en GitHub, gratis y sin registro, los modelos YANG de las redes ópticas pasivas. Vas a descargar el que describe la representación de una ONT dentro de la OLT y buscar en él lo que el OSS escribe y lo que después lee. Solo descargas un archivo de texto a tu carpeta actual.

```
# Windows (PowerShell)
curl.exe -sL -o v-ani.yang https://raw.githubusercontent.com/BroadbandForum/yang/master/standard/interface/bbf-xponvani-v-ani-body.yang
Select-String -Path v-ani.yang -Pattern "grouping "
Select-String -Path v-ani.yang -Pattern "leaf expected-serial-number","leaf onu-id","leaf onu-presence-state","leaf detected-serial-number"
Select-String -Path v-ani.yang -Pattern "For G-PON, range"

# macOS y Linux
curl -sL -o v-ani.yang https://raw.githubusercontent.com/BroadbandForum/yang/master/standard/interface/bbf-xponvani-v-ani-body.yang
grep -n "grouping " v-ani.yang
grep -n "leaf expected-serial-number\|leaf onu-id\|leaf onu-presence-state\|leaf detected-serial-number" v-ani.yang
grep -n "For G-PON, range" v-ani.yang
```

1. Mira los dos grupos (`grouping`) del archivo: uno termina en `config-data`, los datos que se escriben, y otro en `state-data`, los que se leen.
2. Ubica en qué grupo está cada hoja (`leaf`): `expected-serial-number`, la serie que la OLT espera, y `onu-id`, el número de la ONT, están en el de configuración; `onu-presence-state` y `detected-serial-number`, la serie que la OLT realmente ve, en el de estado.
3. Lee el rango del número de ONU en GPON. Abre el archivo con un editor de texto y lee la descripción de `expected-serial-number`: dice cómo se forma una serie. Borra el archivo cuando termines.

**Qué observar:** el modelo separa lo que se **escribe** de lo que se **lee**, y esa separación es la base de la verificación de este capítulo: el OSS escribe la serie esperada y después lee la serie detectada; si no coinciden, la ONT instalada no es la de la orden. El rango de 0 a 253 es el del ONU-ID de Carmen, el 5. La descripción de la serie dice que tiene una parte que identifica al fabricante y otra propia de cada equipo, como la `EJMP0002D214` de Carmen. Los números de línea pueden cambiar con versiones nuevas del modelo.

## Los tres destinos de un alta FTTH

Un alta de fibra en Fibra Ejemplo termina en tres sistemas de la red, más la plataforma de voz. A cada uno el OSS le pide algo distinto, y cada uno tiene un curso propio donde se explica qué hace con eso.

**La OLT** (*Optical Line Terminal*, terminal de línea óptica), en la central. El OSS le pide: «habilita la ONT con serie `EJMP0002D214` como número 5 del puerto `0/5/3`, con el perfil de 500/250 y tres servicios: Internet por la VLAN 100, voz por la 30 y gestión por la 50». La OLT reserva para ella los canales por los que viaja su tráfico dentro de la fibra, la configura a distancia por el canal de gestión de la ONT y desde ese momento la deja hablar. Cómo lo hace por dentro está en el curso [OLT: la cabecera de la red de fibra](https://aaramirez.github.io/olt/temario.html), y lo que pasa del lado de la casa, en [ONT: el equipo en casa del cliente](https://aaramirez.github.io/ont/temario.html).

**El RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios) junto con el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha). El OSS le pide al RADIUS: «crea la cuenta de este acceso con la política `PLAN-500`». En las sesiones IPoE de Fibra Ejemplo, la cuenta no lleva el nombre de la clienta: lleva el de su línea, `OLT-NORTE-1 xpon 0/5/3:5`, el mismo identificador de circuito que la OLT le agrega a cada pedido de la casa. Cuando la ONT de Carmen intente conectarse a Internet, el `BNG-NORTE-1` le preguntará al RADIUS si la deja pasar y con qué velocidad, y el RADIUS contestará con esa política. Si más adelante el plan cambia con la sesión abierta, el RADIUS le avisa al BNG con un mensaje de cambio de autorización. Todo eso está en los cursos [RADIUS y AAA](https://aaramirez.github.io/radius-y-aaa/temario.html) y [BNG: la puerta de banda ancha](https://aaramirez.github.io/bng/temario.html), y la automatización del lado del BNG, en [Automatizar el BNG](https://aaramirez.github.io/automatizacion-del-bng/temario.html).

**El ACS** (*Auto Configuration Server*, servidor de autoconfiguración). El OSS le pide: «cuando se presente el equipo con serie `EJMP0002D214`, aplícale el perfil `hogar-500-voz`»: el nombre y la clave de su Wi-Fi, y los datos de la línea `(02) 555-0148` para el puerto de teléfono. El ACS no empuja nada: espera a que la ONT lo llame por la VLAN de gestión y, en esa llamada, le entrega la configuración. Cómo es esa conversación, con TR-069 o con su sucesor USP, se cuenta en [Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html).

**La plataforma de voz**, en una línea: el OSS habilita el número `(02) 555-0148` y le asocia las credenciales con las que el equipo de Carmen se va a registrar para hacer y recibir llamadas.

*Diagrama: **Los tres destinos de la activación.** Arriba, en violeta, la activación del OSS con sus adaptadores. Debajo, sobre la franja azul de la red del operador, sus destinos, cada uno con lo que el OSS le pide en una línea: la `OLT-NORTE-1` («habilita la ONT 5 en `0/5/3` con 500/250 y VLAN 100, 30 y 50»), el RADIUS junto al `BNG-NORTE-1` («cuenta con política `PLAN-500`»), el ACS («perfil `hogar-500-voz` para la serie `EJMP0002D214`») y la plataforma de voz («número `(02) 555-0148`»). Abajo, en la franja verde azulada de la casa, la ONT de Carmen, unida a la OLT por la fibra naranja; las líneas punteadas muestran cómo la ONT llega después al BNG y al ACS. Bajo cada destino, el curso que lo explica a fondo.* ([ver el diagrama](https://aaramirez.github.io/oss/08-activacion.html#08-diagrama-4))

El orden también importa aquí. La OLT va primero, porque sin ella la ONT no puede hablar con nadie. El RADIUS y el ACS pueden ir a la vez, porque no se necesitan entre sí: la ONT llama al ACS por la VLAN de gestión y abre la sesión de Internet por la VLAN 100, dos caminos separados. La verificación va al final, cuando los tres contestaron.

## Verificar después de activar: leer lo que se escribió

Que un equipo conteste «hecho» quiere decir que aceptó el pedido, no que el servicio funcione. La ONT puede estar mal conectada, la luz puede no alcanzar, el equipo puede ser otro. Por eso la activación termina con una **verificación** (*verification*): **leer el estado real de la red y compararlo con lo que se pidió**. Es lo que en el capítulo 7 se llamó observar y comparar, aplicado a un solo servicio y una sola vez.

Para Carmen, la verificación lee cinco cosas:

| Qué se lee | Dónde | Qué se espera | Qué leyó |
|---|---|---|---|
| Estado de la ONT 5 en `0/5/3` | `OLT-NORTE-1` | En línea | En línea |
| Serie detectada | `OLT-NORTE-1` | `EJMP0002D214` | `EJMP0002D214` |
| Luz que recibe la ONT | `OLT-NORTE-1` | Entre −8 y −27 dBm (ONT GPON clase B+) | −21,4 dBm |
| Sesión de Internet | `BNG-NORTE-1` | Activa, con política `PLAN-500` | Activa, `PLAN-500`, con dirección IP |
| Equipo configurado | ACS | Se presentó y aplicó `hogar-500-voz` | Se presentó a las 11:02 y aplicó el perfil |

Con todo en verde, la orden se cierra y el gestor avisa al BSS. Si algo no coincide, la verificación no adivina: decide entre tres salidas según qué falló.

- **Esperar y volver a leer.** Algunas cosas tardan: la ONT puede demorar un par de minutos en llamar al ACS después de encenderse. La verificación tiene un plazo y lee varias veces antes de rendirse.
- **Corregir y repetir un paso.** Si la sesión levantó con una política vieja, porque la ONT se conectó antes de que el RADIUS tuviera la cuenta nueva, se repite el paso del RADIUS y se pide al BNG que renueve la sesión.
- **Mandar a la bandeja o a campo.** Si la serie detectada no es la esperada, o la luz está fuera de rango, no hay nada que el software pueda arreglar: hay un error de datos o un problema físico, y lo resuelve una persona.

*Diagrama: **La verificación, mensaje por mensaje.** Cuatro participantes: la activación, la `OLT-NORTE-1`, el `BNG-NORTE-1` y el ACS; el tiempo corre hacia abajo. ① La activación pregunta a la OLT por la ONT 5 y ② recibe «en línea, serie `EJMP0002D214`, −21,4 dBm». ③ Pregunta al BNG por la sesión de ese acceso y ④ recibe «activa, `PLAN-500`». ⑤ Pregunta al ACS por el equipo y ⑥ recibe «se presentó, perfil aplicado». ⑦ Compara todo con la orden y ⑧ le contesta al orquestador «verificado». Abajo, el rombo de decisión con las tres salidas cuando algo no coincide: esperar y volver a leer, repetir un paso o mandar a la bandeja.* ([ver el diagrama](https://aaramirez.github.io/oss/08-activacion.html#08-diagrama-5))

La regla de fondo es la que da título a esta sección: **lo que se escribe, se lee**. Un OSS que activa sin verificar convierte cada error silencioso en una llamada del cliente unos días después, y en un inventario que dice algo que no es cierto.

> **Laboratorio interactivo: Activa y verifica**
>
> Elige un caso y aprieta «Activar». Lee lo que contestan la OLT, el BNG y el ACS cuando la verificación les pregunta, y decide: cerrar la orden, esperar y volver a leer, repetir un paso o mandarla a la bandeja o a campo. Después de cada decisión verás si era la correcta y qué habría pasado con las otras.
>
> Se usa en la página: https://aaramirez.github.io/oss/08-activacion.html#08-lab-2

## Activaciones masivas y migraciones de tecnología

Hasta aquí, la activación toca un servicio por vez. Pero hay trabajos que tocan miles: cambiar el perfil de todos los clientes del plan de 200 megas cuando el operador decide subirlo, mover a todos los clientes de una OLT vieja a una nueva o pasar un barrio entero a una tecnología más rápida. Son **activaciones masivas** (*bulk activations*), y se hacen con las mismas piezas, más cuidado.

Las reglas que separan una activación masiva tranquila de una noche de crisis son pocas:

- **Por lotes** (*batches*), no todo de una vez: cien, mil, un puerto PON, una tarjeta. Si algo sale mal, sale mal en un lote.
- **Con un lote de prueba** primero, a veces llamado **canario** (*canary*), como los pájaros que los mineros bajaban a la mina: unos pocos clientes elegidos, que se verifican con lupa antes de seguir.
- **A un ritmo controlado** (*throttling*): una OLT que recibe mil cambios por minuto puede dejar de atender a sus clientes. El adaptador limita cuántos pedidos manda por segundo a cada equipo.
- **Dentro de una ventana de mantenimiento** (*maintenance window*), las horas de madrugada en que un corte afecta a menos gente, cuando el cambio puede cortar el servicio.
- **Con vuelta atrás preparada** (*rollback plan*): antes de empezar, se sabe cómo volver al estado anterior y cuánto tarda. Con NETCONF, la confirmación con vuelta atrás ayuda; con la CLI, hay que escribirla.
- **Con verificación en cada lote**, igual que en un alta, y un umbral de errores que detiene todo: si más del 2 % de un lote falla la verificación, se para y se mira.

Una **migración de tecnología** es el caso más grande. Mover los 26 clientes del puerto `0/5/3` de una OLT de la marca A a una de la marca B, por ejemplo, es, para el OSS, desactivar en un equipo y activar en otro, cliente por cliente, sin cambiar sus servicios. La intención de cada servicio (capítulo 7) queda igual; cambian los recursos y, con ellos, el adaptador que habla. Si el inventario y el catálogo están bien separados en producto, servicio y recurso, como en el capítulo 2, la migración es un trabajo de recursos que el cliente ni nota. El paso de clientes de GPON a XGS-PON por lotes, visto desde el ciclo de vida del servicio, se recorre en el capítulo 11, y la automatización de cambios masivos en la red, en el capítulo 30 de «Cómo funciona un telco», [Automatización de red](https://aaramirez.github.io/telco/30-automatizacion-de-red.html).

## Credenciales, permisos y registro de cada comando

La activación tiene las llaves de toda la red. Un adaptador que puede habilitar una ONT también podría, con otro comando, apagar una tarjeta entera con 205 clientes. Por eso esta pieza se cuida como la caja fuerte del operador, con cuatro prácticas.

**Cuentas de servicio, una por adaptador.** Cada adaptador entra a los equipos con su propia **cuenta de servicio** (*service account*), un usuario que no es de ninguna persona. Nunca con la cuenta de un ingeniero ni con la del administrador del equipo. Así se sabe siempre quién hizo qué.

**Mínimo privilegio** (*least privilege*). Cada cuenta puede hacer solo lo que su trabajo necesita: el adaptador de activación puede dar de alta, cambiar y dar de baja ONT, pero no puede tocar los enlaces de la OLT hacia la red central ni cambiar sus contraseñas. Los equipos de red delegan esa decisión en un servidor central de autorización, muchas veces con **TACACS+** (*Terminal Access Controller Access-Control System Plus*), un protocolo descrito en la [RFC 8907](https://www.rfc-editor.org/rfc/rfc8907) que autentica a quien entra a un equipo y autoriza comando por comando.

**Secretos guardados, no escritos.** Las claves de las cuentas de servicio no viven en el código del adaptador ni en un archivo de texto: se guardan en una **bóveda de secretos** (*secrets vault*), un sistema que las entrega solo a quien corresponde, registra cada entrega y permite cambiarlas con frecuencia sin tocar los programas.

**Registro de cada comando.** Todo lo que la activación le dice a un equipo queda registrado: la hora, la cuenta, el equipo, el comando o el documento enviado, la respuesta y, sobre todo, **el número de orden** que lo originó. Con ese registro, la pregunta «¿quién cambió el perfil de esta ONT y por qué?» tiene respuesta en segundos: fue la orden `OS-77120`, a las 10:58:16, pedida por el BSS el miércoles por la noche. Y un cambio en un equipo que no aparece en el registro de ninguna orden es, por definición, un cambio a mano, que hay que investigar.

> **Un caso real.** Un operador FTTH de la región activaba sus altas con un programa que entraba a las OLT por consola con la cuenta de administrador, la misma que usaban los ingenieros. Funcionaba, pero tenía tres problemas que salieron a la luz el mismo mes. Una actualización de firmware cambió un mensaje de respuesta y el programa empezó a dar por buenas activaciones que habían fallado; los clientes llamaban días después. Una auditoría no pudo saber qué cambios en las OLT eran del programa y cuáles de las personas. Y cuando un ingeniero se fue de la empresa, hubo que cambiar la clave de administrador en todas las OLT a la vez, con el riesgo de dejar al programa sin acceso. La corrección tomó varios meses: una cuenta de servicio con permisos acotados por adaptador, la clave en una bóveda, el número de orden en cada comando registrado y, lo más importante, una verificación que lee el estado de la ONT después de cada activación, en lugar de confiar en el texto de la respuesta.

> **En la práctica.** Si trabajas en atención y un cliente dice «me instalaron y no navego», pregunta primero si la orden pasó la verificación: si la pasó, el problema empezó después; si no, la respuesta está en la bandeja. Si trabajas en la red, cada vez que configures a mano algo que normalmente hace la activación, avisa y registra el número de orden o de incidente: lo que no está registrado no existe para el OSS. Y si te toca una migración, desconfía de cualquier plan sin lote de prueba, sin ritmo limitado y sin una vuelta atrás que alguien ya probó.

A las 11:04 la verificación leyó lo que había escrito: la ONT 5 en línea con su serie, −21,4 dBm, la sesión en el `BNG-NORTE-1` con `PLAN-500` y el perfil aplicado por el ACS. Solo entonces la orden `OS-77120` se cerró. Lo que te llevas de este capítulo: **activar sin verificar es suponer; la orden se cierra cuando la red confirma.**

### Pruébate

- **¿Qué diferencia hay entre aprovisionar y activar?**
  Respuesta: Aprovisionar es preparar: dejar cargado en la red lo que el servicio necesitará, todavía sin efecto (como el pre-registro de la ONT en la OLT). Activar es encender: el cambio que hace que el servicio empiece a funcionar.
- **¿Qué hace un adaptador además de traducir comandos?**
  Respuesta: Traduce los nombres de puertos y perfiles, maneja la sesión con el equipo, traduce las respuestas a la lista común de errores del OSS (diciendo si son pasajeros o definitivos) y conoce las versiones de firmware de cada equipo.
- **¿Qué tres ventajas trae NETCONF frente a la consola?**
  Respuesta: Intercambia datos estructurados según modelos YANG en lugar de texto para personas; aplica los cambios en un borrador que se valida y se confirma todo o nada; y permite confirmar «a prueba», con vuelta atrás automática si nadie lo vuelve a confirmar.
- **¿Qué le pide el OSS a cada uno de los tres destinos del alta de Carmen?**
  Respuesta: A la OLT, habilitar la ONT `EJMP0002D214` como número 5 del puerto `0/5/3` con el perfil 500/250 y las VLAN 100, 30 y 50; al RADIUS, crear la cuenta con la política `PLAN-500` que aplicará el BNG; al ACS, aplicar el perfil `hogar-500-voz` cuando se presente esa serie.
- **Si la verificación encuentra que la serie detectada no es la esperada, ¿qué debe hacer?**
  Respuesta: Mandar la orden a la bandeja o a campo: es un error de datos (la ONT instalada no es la de la orden, como en la casa 231) que el software no puede arreglar reintentando.
- **¿Por qué cada adaptador entra a los equipos con su propia cuenta de servicio y permisos mínimos?**
  Respuesta: Para saber siempre quién hizo cada cambio, para que un error o un ataque en un adaptador no pueda hacer más de lo que su trabajo necesita y para poder cambiar sus claves sin afectar a las personas ni a otros adaptadores.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es SSH y cómo comprueba el cliente que el equipo al que se conecta es el verdadero y no un impostor?
   Pista: busca «SSH host key fingerprint».
2. ¿Qué es un T-CONT y un puerto GEM en GPON, y por qué la OLT reserva uno para cada servicio de una ONT?
   Pista: busca «GPON T-CONT GEM port».
3. ¿Qué es OMCI y cómo configura la OLT a la ONT a distancia?
   Pista: busca «OMCI ITU-T G.988».
4. ¿Qué es gRPC y por qué gNMI lo usa para la telemetría de los equipos?
   Pista: busca «gNMI OpenConfig telemetry».
5. ¿Qué es OpenConfig y en qué se diferencian sus modelos YANG de los de la IETF y los del Broadband Forum?
   Pista: busca «OpenConfig YANG models».

### Para saber más

- [RFC 6241: Network Configuration Protocol, NETCONF (IETF, inglés)](https://www.rfc-editor.org/rfc/rfc6241) · norma
- [RFC 7950: The YANG 1.1 Data Modeling Language (IETF, inglés)](https://www.rfc-editor.org/rfc/rfc7950) · norma
- [Modelos YANG del Broadband Forum en GitHub (inglés)](https://github.com/BroadbandForum/yang) · referencia
- [Una instalación sin tocar nada, capítulo 40 de Cómo funciona un telco](https://aaramirez.github.io/telco/40-una-instalacion-sin-tocar-nada.html) · lectura
- [Automatización de red, capítulo 30 de Cómo funciona un telco](https://aaramirez.github.io/telco/30-automatizacion-de-red.html) · lectura
