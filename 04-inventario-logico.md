---
titulo: "Inventario lógico y de servicios: VLAN, IP y quién usa qué"
curso: "OSS: los sistemas que operan la red"
posicion: "Capítulo 04 de 12"
url: https://aaramirez.github.io/oss/04-inventario-logico.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Inventario lógico y de servicios: VLAN, IP y quién usa qué

*Una VLAN, una dirección IP o un número de teléfono no se pueden tocar, pero se acaban, se reservan y se pueden asignar dos veces por error. Este capítulo recorre el inventario lógico de Fibra Ejemplo, el IPAM, el inventario de servicios que amarra cada cliente con lo que usa, y las dos preguntas que ese amarre permite contestar: por dónde pasa un cliente y a quién afecta una falla.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/oss/04-inventario-logico.html.

Un jueves a las 3:12 de la madrugada, el NMS de Fibra Ejemplo recibe una alarma: la tarjeta de la ranura 5 de la `OLT-NORTE-1` dejó de responder. Para el NMS es un dato sobre un equipo. Para el turno de noche del NOC la pregunta es otra, y la hace en voz alta: «¿a quién le afecta?». Si la respuesta tarda una hora, atención amanece con doscientas llamadas sin saber qué decir. Si tarda diez segundos, a las 3:15 ya hay un mensaje para los clientes de Las Acacias y una cuadrilla en camino.

Esa respuesta rápida no sale del inventario físico del capítulo 3, que sabe qué tarjeta está en qué ranura, ni del BSS, que sabe quién paga qué. Sale de un tercer registro que los une: el **inventario de servicios**, apoyado en el **inventario lógico**. Este capítulo trata de los dos.

## Recursos lógicos: lo que no se toca, pero se acaba

> **Imagínalo así.** Piensa en un edificio de oficinas. Además de las oficinas, los escritorios y las sillas, que se pueden tocar, el edificio reparte cosas que no se tocan: el número de cada oficina, la extensión telefónica de cada persona, el número de cada tarjeta de acceso, el espacio del estacionamiento pintado en el piso. Nadie las puede robar, pero se acaban, y si dos personas reciben la misma extensión, ninguna de las dos recibe bien sus llamadas.

Un **recurso lógico** (*logical resource*) es eso: algo que la red configura y asigna, que tiene una cantidad limitada y que no se puede repetir donde la regla dice que es único. Los de una red de fibra son estos:

- **VLAN** (*Virtual LAN*, red local virtual): una etiqueta numerada, de 1 a 4.094, que separa tráficos dentro de los mismos cables. Fibra Ejemplo usa la VLAN 100 para Internet, la 30 para la voz, la 50 para la gestión de las ONT y la 40 para la televisión.
- **Doble etiqueta hacia el BNG**: entre la OLT y el BNG, el tráfico de Las Acacias viaja con dos etiquetas, una **S-VLAN** (*Service VLAN*, VLAN de servicio) que dice «todo Las Acacias», la 2010, y una **C-VLAN** (*Customer VLAN*, VLAN de cliente) que dice qué casa: 1300 más el número de ONT en su puerto. La ONT 5 del puerto de Carmen va con la C-VLAN 1305. El curso [BNG: la puerta de banda ancha](https://aaramirez.github.io/bng/temario.html) explica por qué.
- **Direcciones IP** (*Internet Protocol addresses*) y sus **pools** (bolsas de direcciones que un equipo presta a sus clientes): el `BNG-NORTE-1` tiene el bloque `100.64.0.0/16` y, dentro de él, el pool de Las Acacias `100.64.12.0/22`. A Carmen le tocó la `100.64.12.142`.
- **Perfiles de velocidad**: los perfiles de la OLT y las políticas del BNG (`PLAN-200`, `PLAN-500`), que se comparten entre todos los clientes del mismo plan.
- **Identificadores de la OLT**: el número de ONT dentro de cada puerto (Carmen es la 5) y otros que la OLT reparte por dentro, como los Alloc-ID y los puertos GEM, que el curso [OLT: la cabecera de la red de fibra](https://aaramirez.github.io/olt/temario.html) explica.
- **Números de teléfono**: Fibra Ejemplo tiene asignado por el regulador un bloque de numeración en la ciudad Norte, del que salió el `(02) 555-0148` de Carmen.

*Diagrama: **Los recursos lógicos de Carmen, sobre su camino.** De izquierda a derecha, sobre las franjas de la casa (verde azulado) y de la red del operador (azul): la ONT de la casa 214, la OLT-NORTE-1 y el BNG-NORTE-1. Sobre cada tramo, las etiquetas que el inventario lógico tiene registradas para ella: entre la ONT y la OLT, la ONT número 5 del puerto 0/5/3 y las VLAN 100 (Internet), 30 (voz) y 50 (gestión); entre la OLT y el BNG, la S-VLAN 2010 y la C-VLAN 1305; en el BNG, la política PLAN-500 y la dirección 100.64.12.142, del pool 100.64.12.0/22. Debajo, aparte, el número (02) 555-0148, que vive en la plataforma de voz.* ([ver el diagrama](https://aaramirez.github.io/oss/04-inventario-logico.html#04-diagrama-1))

Dos cosas distinguen el inventario lógico del físico. La primera: **un error lógico no se ve**. Una tarjeta en la ranura equivocada se nota mirando el rack; dos clientes con la misma C-VLAN o con la misma dirección IP fija solo se notan cuando alguno de los dos deja de funcionar, y a veces los dos. La segunda: muchos recursos lógicos **dependen de los físicos**. La C-VLAN 1305 existe porque Carmen es la ONT 5; si la ONT cambia de número, la C-VLAN cambia con ella. El inventario tiene que saber esas dependencias para no dejar recursos huérfanos.

| Recurso | Ejemplo | Cuántos hay | Único dentro de |
|---|---|---|---|
| VLAN de servicio | 100, 30, 50, 40 | 4.094 | Un dominio de red |
| C-VLAN | 1305 | Una por ONT del puerto | Su S-VLAN |
| Dirección IP dinámica | `100.64.12.142` | 1.024 en el pool | El pool (y la red) |
| Número de ONT | 5 | Hasta 128 por puerto | Su puerto PON |
| Perfil | `PLAN-500` | Los que defina el catálogo | No se reparte: se comparte |
| Número de teléfono | `(02) 555-0148` | Los del bloque asignado | El plan de numeración |

## IPAM: administrar direcciones sin planillas

Durante años, muchos operadores llevaron sus direcciones IP en planillas de cálculo. Funciona mientras las llena una sola persona; cuando son diez, aparecen dos filas con la misma dirección, bloques que nadie sabe para qué son y redes que se pisan. La herramienta que lo resuelve se llama **IPAM** (*IP Address Management*, gestión de direcciones IP).

Un IPAM ordena las direcciones como un árbol, de lo grande a lo chico:

1. Un **agregado** (*aggregate*): un bloque grande que el operador tiene, como `100.64.0.0/10`, el espacio que la norma [RFC 6598](https://www.rfc-editor.org/rfc/rfc6598) reservó para que los operadores numeren a sus clientes detrás de un **CGNAT** (*Carrier-Grade NAT*, traducción de direcciones a escala de operador).
2. **Prefijos** (*prefixes*) cada vez más chicos, con un dueño y un uso: `100.64.0.0/16` para el `BNG-NORTE-1`; `100.64.12.0/22` para el pool de Las Acacias.
3. **Direcciones** sueltas, cuando hace falta registrarlas: las fijas de los clientes empresa, que salen de otro bloque (`198.51.100.0/25`), o la de gestión de cada equipo.

El número después de la barra (`/22`) es la **longitud del prefijo** (*prefix length*): cuántos de los 32 bits de la dirección están fijos. Cuanto más grande el número, más chico el bloque: un `/24` tiene 256 direcciones; un `/22`, 1.024; un `/16`, 65.536.

*Diagrama: **El árbol de direcciones de Fibra Ejemplo.** De izquierda a derecha, cada nivel parte al anterior. A la izquierda, el agregado 100.64.0.0/10 del espacio compartido para CGNAT. En el medio, los bloques de cada BNG: 100.64.0.0/16 para el BNG-NORTE-1 y 100.65.0.0/16 para el BNG-NORTE-2. A la derecha, los pools por zona del BNG-NORTE-1, con el de Las Acacias, 100.64.12.0/22, resaltado, y dentro de él la dirección 100.64.12.142 de Carmen. Debajo, aparte, el bloque de las IP fijas, 198.51.100.0/25, fuera de todos los pools: si estuviera adentro, el BNG podría prestar una dirección fija a otro cliente.* ([ver el diagrama](https://aaramirez.github.io/oss/04-inventario-logico.html#04-diagrama-2))

Lo que un IPAM agrega sobre una planilla es **reglas**: no deja crear un prefijo que se pise con otro, avisa cuando un pool pasa de cierto porcentaje de uso, guarda quién reservó cada bloque y para qué, y responde por una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) para que el OSS pida una dirección libre sin que nadie la busque a mano. Las direcciones dinámicas que el BNG presta a cada sesión no suelen registrarse una por una en el IPAM: lo que se registra es el pool, y la dirección del momento se le pregunta al BNG o al RADIUS.

En el mercado hay IPAM comerciales y de código abierto; **NetBox** y **phpIPAM** son dos ejemplos libres muy usados. NetBox, además, junta en el mismo sistema el inventario físico del capítulo 3 y el lógico, y los amarra: una dirección se asigna a una interfaz de un equipo.

### Práctica (en la terminal): Parte un bloque y comprueba quién está dentro, como un IPAM

Python trae un módulo, `ipaddress`, que hace las mismas cuentas que un IPAM. Vas a partir el bloque del `BNG-NORTE-1` en pools de 1.024 direcciones, ver cuál le toca a Las Acacias, comprobar que la dirección de Carmen está dentro y que el bloque de las IP fijas no se pisa con él. Solo hace cálculos; no se conecta a nada.

```
# Windows
python -c "import ipaddress as i; print([str(n) for n in list(i.ip_network('100.64.0.0/16').subnets(new_prefix=22))[:5]])"
python -c "import ipaddress as i; print(i.ip_address('100.64.12.142') in i.ip_network('100.64.12.0/22'))"
python -c "import ipaddress as i; print(i.ip_network('198.51.100.0/25').overlaps(i.ip_network('100.64.0.0/16')))"
python -c "import ipaddress as i; print(i.ip_network('100.64.12.0/22').overlaps(i.ip_network('100.64.14.0/23')))"

# macOS y Linux
python3 -c "import ipaddress as i; print([str(n) for n in list(i.ip_network('100.64.0.0/16').subnets(new_prefix=22))[:5]])"
python3 -c "import ipaddress as i; print(i.ip_address('100.64.12.142') in i.ip_network('100.64.12.0/22'))"
python3 -c "import ipaddress as i; print(i.ip_network('198.51.100.0/25').overlaps(i.ip_network('100.64.0.0/16')))"
python3 -c "import ipaddress as i; print(i.ip_network('100.64.12.0/22').overlaps(i.ip_network('100.64.14.0/23')))"
```

1. En la primera línea, mira los cinco primeros pools de 1.024 direcciones del bloque del BNG: el cuarto es el de Las Acacias.
2. La segunda debe decir `True`: la dirección de Carmen está en su pool.
3. La tercera debe decir `False`: las fijas no se pisan con el bloque dinámico.
4. La cuarta dice `True`: alguien intentó crear un pool `100.64.14.0/23` que se mete dentro del de Las Acacias.

**Qué observar:** cada pool de 1.024 direcciones empieza cuatro números más allá del anterior en el tercer octeto (`.0`, `.4`, `.8`, `.12`, `.16`), por eso Las Acacias es `100.64.12.0/22`. La última comprobación es justo la que un IPAM hace antes de dejarte crear un prefijo: si se pisa con otro, lo rechaza. En una planilla, nadie te habría avisado. Si en Windows `python` no responde, prueba con `py`.

La práctica que pide el temario lleva esto un paso más allá: un IPAM de verdad, en su demostración pública.

### Práctica (en la terminal): Registra un pedazo de Fibra Ejemplo en la demostración pública de NetBox y pregúntale por su API

Vas a usar la **demostración pública de NetBox** (`https://demo.netbox.dev`), una instalación que el proyecto deja abierta para probar, y a registrar a mano un pedazo de Fibra Ejemplo. Solo necesitas el navegador y, para el final, `curl`, que ya viene en Windows 10 y 11, macOS y Linux. En la página de entrada, el enlace para crear una cuenta (*Click here to create a new user account*) te da un usuario de prueba gratuito, sin correo. La demo es compartida y se borra cada noche: cualquiera puede ver lo que cargues, así que usa solo los datos inventados del curso, nunca datos de un operador real. Para no chocar con otros lectores, agrega tu usuario a los nombres del sitio y del equipo.

1. Crea tu cuenta y entra. Crea el sitio `Central Norte <tu-usuario>` (*Organization* → *Sites*). Crea un fabricante `Marca A <tu-usuario>`, un rol `OLT <tu-usuario>` y un tipo de equipo `OLT de 18 ranuras` de ese fabricante (*Devices* → *Device Types*), y con eso el equipo `OLT-NORTE-1-<tu-usuario>` en tu sitio, con una interfaz llamada `gestion`.
2. En *IPAM* → *Prefixes*, crea `100.64.0.0/16` con la descripción «BNG-NORTE-1» y `100.64.12.0/22` con «Pool Las Acacias». Abre el `/16`: NetBox muestra el `/22` adentro y cuánto queda libre. Si NetBox te dice que un prefijo ya existe, otro lector lo creó hoy: es la regla que vas a probar en el paso 4; abre el que ya está y sigue.
3. Crea el prefijo `10.50.0.0/24` («gestión de prueba»), o ábrelo si ya existe, y usa *Add an IP Address* para tomar la primera libre; asígnala a la interfaz `gestion` de tu `OLT-NORTE-1-<tu-usuario>`.
4. Intenta crear otra vez el `/22`: mira qué te contesta.
5. Ahora pregúntale lo mismo a su API **REST** (*Representational State Transfer*, transferencia de estado representacional: pedidos web comunes a direcciones que nombran cada cosa), como lo haría otro sistema del OSS. En el menú de tu usuario, entra a *API Tokens*, crea un **token** (*token*, ficha: una clave larga que reemplaza al usuario y la contraseña en cada consulta) y copia su valor completo (empieza con `nbt_`); NetBox lo muestra una sola vez. Pégalo en la primera línea en lugar de `pega-aquí-tu-token` y corre las otras dos, que solo leen:

```
# Windows (PowerShell)
$env:NB_TOKEN = "pega-aquí-tu-token"
curl.exe -s -H "Authorization: Bearer $env:NB_TOKEN" -H "Accept: application/json; indent=4" "https://demo.netbox.dev/api/ipam/prefixes/?contains=100.64.12.5&brief=1"
curl.exe -s -H "Authorization: Bearer $env:NB_TOKEN" -H "Accept: application/json; indent=4" "https://demo.netbox.dev/api/ipam/ip-addresses/?parent=10.50.0.0/24"

# macOS y Linux
export NB_TOKEN="pega-aquí-tu-token"
curl -s -H "Authorization: Bearer $NB_TOKEN" -H "Accept: application/json; indent=4" "https://demo.netbox.dev/api/ipam/prefixes/?contains=100.64.12.5&brief=1"
curl -s -H "Authorization: Bearer $NB_TOKEN" -H "Accept: application/json; indent=4" "https://demo.netbox.dev/api/ipam/ip-addresses/?parent=10.50.0.0/24"
```

**Qué observar:** el IPAM ordena solo los prefijos en un árbol y calcula el uso de cada uno. La dirección no queda suelta: queda amarrada a una interfaz, que está en un equipo, que está en un sitio. Es la cadena del capítulo 3 unida con la de este. Al repetir el `/22`, NetBox lo rechaza: por defecto no deja duplicar prefijos ni direcciones en la tabla global (es su opción `ENFORCE_GLOBAL_UNIQUE`). Es la misma comprobación de la práctica anterior, hecha por el sistema. La API devuelve lo mismo que ves en pantalla, pero en JSON: la primera consulta contesta a qué bloques pertenece la dirección `100.64.12.5` (el `/16` y el `/22`), y la segunda trae tu dirección con su `assigned_object`, la interfaz `gestion` y su equipo. Así lee el inventario cualquier otro sistema del OSS. Al terminar, borra el token en *API Tokens*; los datos se borran solos esa noche.

## Inventario de servicios: qué servicio de qué cliente usa qué

Con el inventario físico y el lógico, el operador sabe qué recursos tiene y cuáles están ocupados. Pero todavía no sabe **para quién**. Eso lo guarda el **inventario de servicios** (*service inventory*): el registro de cada servicio instalado, el CFS y los RFS del capítulo 2 convertidos en instancias, con los recursos que usa cada uno.

El registro del servicio de Internet de Carmen, simplificado, dice:

- **Servicio**: `CFS-INTERNET-RES`, versión 3, estado activo desde el 4 de diciembre.
- **Cliente y pedido**: el producto «Hogar 500 + Voz» del pedido `PC-48213`, orden `OS-77120`.
- **Características**: 500/250 Mbps.
- **Depende de**: el acceso GPON `RFS-ACCESO-GPON` (compartido con su voz) y la sesión `RFS-SESION-IPOE`.
- **Recursos, a través de sus RFS**: el puerto 6 de `NAP-ACA-14`, la ONT `EJMP0002D214` como ONT 5 de `0/5/3`, las VLAN 100 y 50, la C-VLAN 1305, la política `PLAN-500` y el pool del `BNG-NORTE-1`.

Lo importante no son los datos sueltos, sino **las relaciones**: cada servicio apunta a sus servicios hijos y a sus recursos, y cada recurso sabe qué servicios lo usan. Eso forma un **grafo** (*graph*), una red de nodos unidos por flechas que se puede recorrer en las dos direcciones. Hacia abajo, desde un cliente, responde «¿qué usa?». Hacia arriba, desde un recurso, responde «¿a quién le sirve?».

El TM Forum define dos APIs para consultarlo: la **TMF638** (*Service Inventory*), para los servicios, y la **TMF639** (*Resource Inventory*), para los recursos. Una pantalla de atención que muestra «servicio activo, ONT en línea, puerto 0/5/3» suele estar leyendo las dos.

## Trazar a un cliente: del contrato a la IP

**Trazar** (*trace*) a un cliente es recorrer ese grafo hacia abajo, del contrato a la última pieza. Es lo que hace un agente de atención cuando Lucía, en el centro de atención de Fibra Ejemplo, abre la ficha de Carmen y aprieta «Ver servicio»:

1. **Contrato**: pedido `PC-48213`, producto «Hogar 500 + Voz» (BSS).
2. **Servicios**: Internet 500/250 y telefonía (CFS), sobre un acceso GPON, una sesión IPoE y una línea SIP (RFS).
3. **Planta**: puerto 6 de la caja `NAP-ACA-14`, splitter del armario `ARM-ACA-01`, fibra troncal a la central Norte.
4. **Equipo de acceso**: puerto `0/5/3` de la `OLT-NORTE-1`, ONT 5, serie `EJMP0002D214`.
5. **Red lógica**: VLAN 100 hasta la OLT, S-VLAN 2010 y C-VLAN 1305 hasta el `BNG-NORTE-1`.
6. **Sesión**: política `PLAN-500` y dirección `100.64.12.142`.

*Diagrama: **La traza de Carmen, del contrato a la IP.** Una cadena de nodos de arriba hacia abajo, con el color de su capa: el contrato PC-48213 en naranja (BSS); los servicios en violeta (Internet 500/250 y telefonía, y debajo el acceso GPON, la sesión IPoE y la línea SIP); la planta en verde azulado (puerto 6 de NAP-ACA-14 y splitter de ARM-ACA-01); el acceso en azul (0/5/3/5 en la OLT-NORTE-1, ONT EJMP0002D214); la red lógica (VLAN 100, S-VLAN 2010, C-VLAN 1305) y la sesión en el BNG-NORTE-1 (PLAN-500, 100.64.12.142). A la izquierda de cada tramo, qué sistema guarda ese dato; a la derecha, qué responde: quién es, qué tiene, por dónde pasa y con qué sale a Internet.* ([ver el diagrama](https://aaramirez.github.io/oss/04-inventario-logico.html#04-diagrama-3))

Con la traza a la vista, la conversación de Lucía con Carmen cambia. Si la ONT no está en línea, el problema está de la caja hacia la casa; si la ONT está en línea pero la sesión no tiene dirección, el problema está del BNG hacia arriba. Y si la traza **se corta** en algún punto, por ejemplo porque la ONT registrada no es la que está conectada, eso ya es un hallazgo: el inventario está mal, como en la casa 231 del capítulo 3.

> **Laboratorio interactivo: Traza al cliente**
>
> Elige un contrato: el de Carmen, el de Elena Paredes (la primera clienta del barrio, en el mismo puerto) o el de la casa 231. Recorre su traza paso a paso, del contrato a la dirección IP, y mira qué sistema contesta en cada paso. En uno de los tres, la traza se corta: averigua dónde y por qué.
>
> Se usa en la página: https://aaramirez.github.io/oss/04-inventario-logico.html#04-lab-1

## Impacto: a quién afecta una tarjeta, un puerto o una caja

Ahora el recorrido al revés. Cuando falla una pieza, el **análisis de impacto** (*impact analysis*) sube por el grafo desde ese recurso hasta todos los servicios y clientes que dependen de él. Es la respuesta a la pregunta del NOC a las 3:12.

En Las Acacias, la cuenta sale de la planta que diseñó el curso GPON y de la penetración del primer año, el 40 %:

| Pieza que falla | Casas que dependen de ella | Clientes el primer año |
|---|---|---|
| Una ONT | 1 | 1 |
| Media caja NAP (un splitter 1:8) | 8 | unos 3 |
| Una caja NAP completa | 16 | unos 6 |
| Un puerto PON o su splitter del armario | 64 | unos 25 |
| La tarjeta 5 de la `OLT-NORTE-1` | 512 | unos 205 |

Algunas fallas no siguen la planta. Si se cae el `BNG-NORTE-1` y su respaldo, el `BNG-NORTE-2`, toma las sesiones, el impacto es de unos segundos de reconexión; si no hubiera respaldo, afectaría a todos los clientes de ese BNG, de muchos barrios. Y si falla la plataforma de voz, el Internet sigue funcionando: solo caen los CFS de telefonía. **El impacto se calcula por servicio, no por cliente**: Carmen puede tener un CFS caído y el otro funcionando.

*Diagrama: **El impacto de la tarjeta 5, mensaje por mensaje.** Cinco participantes: la OLT-NORTE-1, el NMS, la gestión de servicio, el inventario y atención. A las 3:12 la tarjeta deja de responder y la OLT avisa (①). El NMS levanta la alarma y la pasa a la gestión de servicio (②). La gestión de servicio pregunta al inventario qué depende de la ranura 5 (③); el inventario recorre el grafo hacia arriba, de la tarjeta a sus 8 puertos, de los puertos a las ONT y de las ONT a sus servicios, y contesta: unos 205 servicios de Internet, sus líneas de voz y la lista de clientes (④). La gestión de servicio abre un solo incidente (⑤) y avisa a atención con la lista (⑥). A la derecha, el tiempo de cada fase: segundos.* ([ver el diagrama](https://aaramirez.github.io/oss/04-inventario-logico.html#04-diagrama-4))

> **Laboratorio interactivo: ¿A quién afecta?**
>
> Este es el mapa de Las Acacias: 32 manzanas, cada una con su caja NAP, colgadas de los 8 puertos de la tarjeta 5. Apaga una pieza: la tarjeta entera, un puerto, una caja, el BNG con o sin respaldo, o la plataforma de voz. Mira qué casas se apagan, cuántos servicios de Internet y de voz caen y si Carmen está entre ellos.
>
> Clientes de ejemplo: el 40 % de las 512 casas, como el primer año; un tercio de ellos con voz. Verde: solo Internet; verde azulado: Internet y voz; naranja: algún servicio caído; ámbar: se reconecta en segundos. La casa con borde oscuro es la de Carmen.
>
> Se usa en la página: https://aaramirez.github.io/oss/04-inventario-logico.html#04-lab-2

Fíjate en lo que este análisis necesita: que cada ONT esté amarrada a su puerto, cada puerto a su tarjeta y cada servicio a su ONT. Una sola cadena rota (una ONT registrada en otro puerto, un cliente dado de baja que sigue figurando) y la lista de afectados sale con nombres de más o de menos. El curso [NMS: la gestión de red](https://aaramirez.github.io/nms/temario.html) trata las alarmas; el capítulo 10 de este curso, cómo el OSS convierte ese impacto en servicios comprometidos y acuerdos incumplidos.

## Fuente de verdad y sincronización con la red

Hay una pregunta incómoda detrás de todo el capítulo: si el inventario dice que Carmen tiene la C-VLAN 1305 y la OLT dice 1306, ¿quién tiene razón? La respuesta depende del dato, y conviene decidirla antes de que pase.

La **fuente de verdad** (*source of truth*) de un dato es el sistema que manda sobre él: el que lo crea, y al que los demás le preguntan o le obedecen. En un OSS ordenado se reparte así:

| Dato | Fuente de verdad | Por qué |
|---|---|---|
| Qué servicio tiene cada cliente y con qué recursos | Inventario de servicios | Es la intención: lo que se vendió y se diseñó |
| VLAN, C-VLAN, pools, números, perfiles asignados | Inventario lógico (IPAM incluido) | Se asignan antes de configurar |
| Si la ONT está en línea, la luz que recibe, la IP del momento | La red | Cambia a cada rato y solo la red lo sabe |
| Qué tarjetas y módulos hay instalados | La red, conciliada con el inventario físico | Los equipos activos se describen solos (capítulo 3) |
| Planta pasiva: cajas, splitters, puertos de NAP | Inventario físico y GIS | Nadie más puede saberlo |

La regla de fondo es que **la configuración baja y el estado sube**. Lo que la red debe tener (la intención) nace en el OSS y baja a los equipos por la activación (capítulo 8). Lo que la red tiene en este momento (el estado) sube por el descubrimiento y por los eventos que mandan los equipos. Cuando los dos no coinciden, hay una **desviación** (*drift*) y alguien decide: si el inventario tiene razón, se corrige la red; si la red tiene razón, porque alguien hizo un cambio legítimo sin registrarlo, se corrige el inventario y se averigua por qué pasó.

*Diagrama: **La configuración baja, el estado sube.** Dos bloques: arriba, el OSS con el inventario de servicios y el inventario lógico; abajo, la red con la OLT-NORTE-1 y el BNG-NORTE-1. A la izquierda, una flecha violeta que baja: la activación lleva la intención (C-VLAN 1305, PLAN-500) a los equipos. A la derecha, una flecha azul que sube: el descubrimiento y los eventos traen el estado (ONT en línea, IP del momento, luz recibida). En el medio, una caja naranja de comparación que detecta la desviación cuando la red dice C-VLAN 1306 y el inventario 1305, y la manda a decidir: corregir la red o corregir el inventario.* ([ver el diagrama](https://aaramirez.github.io/oss/04-inventario-logico.html#04-diagrama-5))

Ese lazo entre lo que debe ser y lo que es aparece otra vez, más grande, en el capítulo 7, cuando el orquestador declara el estado deseado y deja que el sistema llegue, y en el capítulo 12, cuando la red empieza a corregirse sola.

> **Un caso real.** Un operador FTTH de la región tenía su inventario de servicios bien cargado, pero sus pools de direcciones vivían en una planilla aparte, y sus C-VLAN se calculaban a mano en cada alta. Una noche, una migración de clientes entre dos puertos PON reutilizó números de ONT que ya estaban en uso en el puerto de destino: varios clientes quedaron con la misma C-VLAN y navegaban a ratos, según cuál se conectaba primero. Nadie encontró el problema con las alarmas, porque ningún equipo estaba en falla. La solución fue llevar las C-VLAN y los pools al mismo inventario que los servicios, hacer que la activación pidiera cada recurso lógico al inventario en lugar de calcularlo, y comparar cada noche lo configurado en las OLT con lo registrado.

> **En la práctica.** Si trabajas en atención, la traza del cliente es tu mejor herramienta: te dice en qué tramo buscar antes de mandar a nadie. Si trabajas en el NOC, la lista de afectados vale lo que vale el inventario: si sale rara, repórtalo, porque es deuda que alguien tiene que pagar. Si trabajas en la red, nunca elijas a mano una VLAN o una dirección «que parece libre»: pídesela al inventario. Y si trabajas en finanzas o en ventas, el uso de los pools y de los números es tan finito como los puertos: también se planifica.

Lo que te llevas de este capítulo: **el inventario de servicios responde la pregunta que más importa en una falla: ¿a quién le afecta?**

### Pruébate

- **¿Qué es un recurso lógico? Da tres ejemplos de la red de Carmen.**
  Respuesta: Algo que la red configura y asigna, que es limitado y no se puede repetir donde debe ser único, pero que no se puede tocar. Por ejemplo, la VLAN 100, la C-VLAN 1305, la dirección 100.64.12.142, la política PLAN-500 o el número (02) 555-0148.
- **¿Por qué la C-VLAN de Carmen es la 1305?**
  Respuesta: Porque en Las Acacias la C-VLAN hacia el BNG es 1300 más el número de ONT dentro del puerto, y Carmen es la ONT 5 del puerto 0/5/3.
- **¿Qué agrega un IPAM respecto de una planilla?**
  Respuesta: Ordena las direcciones en un árbol de prefijos, impide crear bloques que se pisen, avisa del uso de cada pool, registra quién reservó qué y para qué, y responde por una API para que el OSS pida direcciones libres sin buscarlas a mano.
- **¿Qué diferencia hay entre trazar a un cliente y analizar el impacto de una falla?**
  Respuesta: Las dos recorren el mismo grafo del inventario de servicios. La traza baja desde el cliente hasta sus recursos (qué usa); el impacto sube desde un recurso hasta los servicios y clientes que dependen de él (a quién le sirve).
- **Si falla la tarjeta 5 de la OLT-NORTE-1 el primer año, ¿a cuántos clientes afecta y por qué?**
  Respuesta: A unos 205: la tarjeta lleva los 8 puertos de Las Acacias, con 64 casas cada uno (512 casas), y el primer año tiene servicio el 40 % de ellas.
- **¿Quién es la fuente de verdad de la IP del momento de una sesión y quién la de la C-VLAN asignada?**
  Respuesta: La IP del momento la sabe la red (el BNG o el RADIUS), porque cambia en cada sesión; la C-VLAN asignada es del inventario lógico, que la asigna antes de configurar. La configuración baja y el estado sube.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la norma IEEE 802.1ad (QinQ) y por qué permite apilar dos etiquetas VLAN en una misma trama?
   Pista: busca «IEEE 802.1ad provider bridges QinQ».
2. ¿Qué es la notación CIDR y por qué reemplazó a las antiguas «clases» A, B y C de direcciones IP?
   Pista: busca «[RFC 4632](https://www.rfc-editor.org/rfc/rfc4632) CIDR».
3. ¿Qué es una VRF y cómo permite que dos clientes usen la misma dirección privada en la misma red sin chocar?
   Pista: busca «VRF virtual routing and forwarding».
4. ¿Cómo administra un regulador los bloques de numeración telefónica y qué es la portabilidad numérica?
   Pista: busca «plan de numeración portabilidad numérica regulador».
5. ¿Qué es una base de datos de grafos y por qué algunos inventarios de servicios la usan en lugar de tablas?
   Pista: busca «graph database network inventory».

### Para saber más

- [TMF638 Service Inventory: especificación en GitHub (TM Forum, inglés)](https://github.com/tmforum-apis/TMF638_ServiceInventory) · norma
- [Demostración pública de NetBox (inglés)](https://demo.netbox.dev) · herramienta
- [La API REST de NetBox: documentación oficial (inglés)](https://netboxlabs.com/docs/netbox/integrations/rest-api/) · referencia
- [RFC 6598: el espacio de direcciones compartido para CGNAT (IETF, inglés)](https://www.rfc-editor.org/rfc/rfc6598) · norma
- [OSS y BSS: el mapa de los sistemas de un telco, capítulo 33 de Cómo funciona un telco](https://aaramirez.github.io/telco/33-oss-y-bss.html) · lectura
