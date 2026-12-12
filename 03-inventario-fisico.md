---
titulo: "Inventario físico: cada equipo, tarjeta y puerto en su lugar"
curso: "OSS: los sistemas que operan la red"
posicion: "Capítulo 03 de 12"
url: https://aaramirez.github.io/oss/03-inventario-fisico.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Inventario físico: cada equipo, tarjeta y puerto en su lugar

*No se puede vender, instalar ni reparar lo que no está registrado. Este capítulo abre el inventario físico de Fibra Ejemplo: qué guarda de cada central, rack, equipo, tarjeta, puerto y ONT, cómo se nombra cada cosa, cómo cambia de estado un equipo a lo largo de su vida y qué pasa cuando el sistema y la calle dejan de coincidir.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/oss/03-inventario-fisico.html.

Un martes a media mañana, un técnico de la central Norte de Fibra Ejemplo desliza una tarjeta nueva en la ranura 5 de la `OLT-NORTE-1`. Tiene 16 puertos **PON** (*Passive Optical Network*, red óptica pasiva) y ocho módulos ópticos recién puestos: es la tarjeta que va a encender el barrio Las Acacias. En dos minutos la tarjeta prende sus luces verdes. Pero ventas todavía no puede ofrecer fibra en el barrio, porque para los sistemas esa tarjeta **no existe**.

Para que exista hace falta que alguien, o algo, la anote en el **inventario físico** (*physical inventory*): la tarjeta, su modelo y su número de serie, en qué ranura de qué equipo de qué rack de qué central está, cuántos puertos tiene, cuáles tienen módulo y a qué armario de la calle va la fibra de cada uno. Recién entonces la factibilidad del capítulo 5 puede decir «en la manzana 14 hay puerto», y Carmen Díaz puede comprar su «Hogar 500 + Voz».

Este capítulo trata de esa memoria de cosas que se pueden tocar: qué se registra, cómo se nombra, cómo cambia de estado, cómo se mantiene al día y qué cuesta cuando se desordena.

## Qué se registra: del sitio a la ONT

> **Imagínalo así.** Piensa en la bodega de un supermercado grande. Cada producto tiene su dirección: bodega 2, pasillo 7, estante C, repisa 3, posición 12. Cada caja tiene una etiqueta con su código, y el sistema sabe cuántas hay, cuándo llegaron, cuáles están apartadas para un pedido y cuáles se vencen. Si un reponedor mueve cajas sin registrarlo, el sistema sigue diciendo «hay 40 en el estante C» cuando están en el D, y el pedido de mañana sale incompleto.

El inventario físico es esa bodega, pero para la red. Registra todo lo que se puede tocar, en una cadena de **contención** (*containment*): cada cosa está dentro de otra.

- **Sitio** (*site*): un lugar con dirección, como la central Norte o un armario de calle. Fibra Ejemplo tiene ocho centrales.
- **Sala y rack**: dentro del sitio, la sala de equipos y el **rack** (bastidor), el mueble metálico de 19 pulgadas donde se atornillan los equipos, medido en **unidades de rack** (*rack units*, U) de 44,45 mm de alto.
- **Equipo** (*device*): la OLT, el BNG, un switch, cada uno con su modelo, su serie y su posición en el rack.
- **Ranura y tarjeta** (*slot* y *card*): la `OLT-NORTE-1` tiene un chasis de 18 ranuras, numeradas de 0 a 17; en la 5 está la tarjeta GPON de Las Acacias.
- **Puerto** (*port*): cada salida de la tarjeta. El puerto `0/5/3` es el de Carmen.
- **Módulo óptico** (*optical module*), el pequeño transmisor enchufable de cada puerto PON, con su propia serie y su clase de potencia (C+ en Las Acacias).
- **Equipo de cliente** o **CPE** (*Customer Premises Equipment*, equipo en las instalaciones del cliente): la ONT, tanto la que está en la bodega como la que está en una casa.

Y fuera de la central, la **planta externa** (*outside plant*): el armario `ARM-ACA-01` de la entrada del barrio con sus splitters, los cables, las 32 cajas NAP (una por manzana) y sus puertos. Es inventario físico igual que la OLT, aunque se dibuje en un mapa; vuelve más abajo.

De cada cosa, el inventario guarda más o menos lo mismo: un **identificador** único, un **tipo** que viene del catálogo de recursos del capítulo 2 (por ejemplo, «tarjeta GPON de 16 puertos, marca A»), su **número de serie**, su **estado**, su **ubicación** (dentro de qué está y en qué posición) y su **historia**: cuándo llegó, dónde estuvo, quién la movió.

| Nivel | Lo de Carmen | Dentro de |
|---|---|---|
| Sitio | Central Norte | Ciudad Norte |
| Rack | Rack 3 de la sala de equipos | Central Norte |
| Equipo | `OLT-NORTE-1`, marca A | Rack 3 |
| Tarjeta | GPON de 16 puertos, ranura 5 | `OLT-NORTE-1` |
| Puerto | `0/5/3`, con módulo clase C+ | Tarjeta de la ranura 5 |
| Planta | Armario `ARM-ACA-01`, splitter del puerto 3; caja `NAP-ACA-14`, puerto 6 | Las Acacias |
| CPE | ONT marca A, serie `EJMP0002D214` | Casa 214 |

*Diagrama: **La cadena de contención de Carmen.** Dos árboles, unidos por la fibra. A la izquierda, en azul, lo que está dentro de la central: la central Norte contiene la sala, la sala el rack 3, el rack la OLT-NORTE-1, la OLT la ranura 5, la ranura la tarjeta GPON de 16 puertos, la tarjeta el puerto 0/5/3 y el puerto su módulo óptico. A la derecha, en verde azulado, la planta externa: el armario ARM-ACA-01 contiene el splitter del puerto 3; de ahí la fibra llega a la caja NAP-ACA-14, cuyo puerto 6 lleva la acometida a la casa 214, donde está la ONT EJMP0002D214. Una línea gruesa naranja une el puerto 0/5/3 con el splitter del armario: es la fibra troncal, y es el único amarre entre los dos árboles.* ([ver el diagrama](https://aaramirez.github.io/oss/03-inventario-fisico.html#03-diagrama-1))

Que todo esté contenido en algo no es un capricho: permite contar. Si el inventario sabe qué tarjetas hay en cada ranura y qué puertos ocupa cada una, puede responder cuánta capacidad le queda a un sitio sin que nadie vaya a mirarlo. El curso [OLT: la cabecera de la red de fibra](https://aaramirez.github.io/olt/temario.html) explica qué hace cada tarjeta del chasis; aquí nos importa cómo se cuenta.

> **Laboratorio interactivo: Rack virtual**
>
> Este es el chasis de la `OLT-NORTE-1`: 18 ranuras, con las de control en la 8 y la 9 y las de subida en la 16 y la 17. Elige una ranura libre, instala una tarjeta y mueve cuántos de sus puertos están en uso. Mira cómo cambian los puertos libres, las casas que el chasis puede atender y cuántas veces el tráfico posible supera la salida de 20 Gbps.
>
> Puertos y capacidades de ejemplo: 64 casas por puerto como en Las Acacias, 2,5 Gbps de bajada por puerto GPON, 10 Gbps por puerto XGS-PON y dos enlaces de subida de 10 Gbps.
>
> Se usa en la página: https://aaramirez.github.io/oss/03-inventario-fisico.html#03-lab-1

### Práctica (en el navegador): Recorre racks, equipos y módulos en un inventario de verdad

**NetBox** es una herramienta de inventario de red de **código abierto** (*open source*, con el código publicado y libre de usar), muy usada como ejemplo del mercado, y tiene una demo pública con datos inventados que se reinicia cada noche. Abre [demo.netbox.dev](https://demo.netbox.dev/plugins/demo/login/) y pulsa *Create & Sign In* sin llenar nada: crea un usuario de prueba al azar, sin correo.

1. En el menú *Organization*, entra a *Sites* (sitios) y abre uno. Mira su dirección, sus racks y cuántos equipos tiene.
2. Entra a *Racks*, abre uno y mira su **elevación** (*elevation*): el dibujo del rack, por delante y por detrás, con cada equipo en sus unidades.
3. Entra a *Devices* (dispositivos), abre un equipo y mira sus pestañas: *Interfaces* (puertos), *Module Bays* (ranuras, si las tiene) e *Inventory Items* (piezas internas). Fíjate en los campos *Serial number* y *Status*.
4. En *Device Types* (tipos de equipo), abre el modelo de ese equipo: es el molde, con las ranuras y los puertos que trae de fábrica.

**Qué observar:** la misma cadena de contención del capítulo: sitio, rack, equipo, ranura, módulo y puerto, cada uno dentro del anterior. El tipo de equipo es el molde (catálogo de recursos) y el equipo es la instancia con su serie y su estado. La demo es de una red de oficinas y centros de datos, no de fibra hasta el hogar, pero la forma de registrar es la misma. Es un espacio de prueba: nada de lo que ves es real.

## Jerarquías y nombres: una convención que todos entiendan

Un inventario con cien mil ONT, ocho centrales y miles de cajas solo sirve si todos llaman a cada cosa por el mismo nombre. Fibra Ejemplo usa una **convención de nombres** (*naming convention*) corta:

- `OLT-NORTE-1`: tipo de equipo, sitio y número correlativo. El segundo BNG de la central Norte es `BNG-NORTE-2`.
- `ARM-ACA-01`: armario (`ARM`), barrio Las Acacias (`ACA`), número 01.
- `NAP-ACA-14`: caja NAP del barrio Las Acacias, manzana 14. Aquí el número no es correlativo: es la manzana, y eso ayuda al técnico a encontrarla.
- `0/5/3/5`: marco 0, ranura 5, puerto 3, ONT 5. Es la dirección que usa la OLT de la marca A, que cuenta desde 0.

Las buenas convenciones comparten algunas reglas, que vale la pena tener a mano:

1. **Únicas**: dos cosas no pueden llamarse igual en toda la red.
2. **Legibles por personas**: un técnico tiene que poder dictarla por teléfono y entenderla.
3. **Estables**: no deben llevar datos que cambian. Un nombre que incluye la dirección IP o el cliente queda mal el día que cambia la IP o el cliente se va.
4. **Con jerarquía visible** cuando ayuda a encontrar: `NAP-ACA-14` dice dónde buscar.
5. **Escritas y validadas por el sistema**: el inventario rechaza un nombre que no cumple la regla, en vez de confiar en que todos la recuerden.

Hay una trampa frecuente: el mismo equipo tiene **varios nombres** en varios sistemas. La OLT se llama `OLT-NORTE-1` en el inventario, quizá `olt-norte-01` en su propia configuración y algo más en el NMS. Por eso, además del nombre legible, cada objeto tiene un **identificador interno** (*internal identifier*) que nunca cambia y que los sistemas usan para hablar entre ellos. El nombre es para las personas; el identificador, para las máquinas.

*Diagrama: **Un nombre, leído por partes.** Arriba, tres nombres de Fibra Ejemplo separados en sus piezas, cada pieza con una flecha a lo que significa: OLT-NORTE-1 (tipo, sitio, número), NAP-ACA-14 (tipo, barrio, manzana) y 0/5/3/5 (marco, ranura, puerto, número de ONT). Abajo, la misma OLT vista por tres sistemas: el inventario la llama OLT-NORTE-1, la configuración del equipo olt-norte-01 y el NMS con su dirección de gestión; una caja en el centro muestra el identificador interno que los tres comparten y que nunca cambia.* ([ver el diagrama](https://aaramirez.github.io/oss/03-inventario-fisico.html#03-diagrama-2))

En la industria existen convenciones de nombres de sitio compartidas por muchos operadores; la más conocida en Norteamérica es el código **CLLI** (*Common Language Location Identifier*, identificador de ubicación en lenguaje común), que nombra cada central con once caracteres. La mayoría de los operadores de la región usan convenciones propias, pero con las mismas reglas de fondo.

## El ciclo de vida del equipo

Un equipo no está «instalado» desde que nace. Antes y después pasa por varios estados, y el inventario tiene que seguirlo en todos, porque cada estado le importa a un área distinta: a la bodega, a campo, a la red y a finanzas.

Así se ve la vida de la ONT de Carmen, la `EJMP0002D214`:

1. **En tránsito** (*in transit*): viene del proveedor en un lote de 500 ONT de la marca A. El inventario las conoce por la lista de series que manda el proveedor.
2. **En bodega** (*in stock*): llega a la bodega central, alguien escanea la caja y cada ONT queda registrada con su serie y su ubicación.
3. **Asignada a una cuadrilla**: se carga en la camioneta de Jorge, el técnico de campo. Ahora está en su **bodega móvil**, el stock que lleva cada técnico (capítulo 9).
4. **Instalada** (*in service*): Jorge la instala en la casa 214, escanea su código de barras en la app y cierra la orden. El inventario la mueve de la camioneta a la casa 214 y la amarra al servicio de Carmen.
5. **En falla o en reparación**: si un día se daña, se cambia por otra; la dañada vuelve a bodega y, si tiene garantía, va al proveedor en un **RMA** (*Return Merchandise Authorization*, autorización de devolución de mercadería).
6. **Recuperada** (*recovered*): cuando un cliente se da de baja, la cuadrilla retira la ONT. Se prueba y, si funciona, vuelve a «en bodega» para otro cliente.
7. **Dada de baja** (*retired*): si ya no sirve o es un modelo obsoleto, sale del inventario de red y se desecha.

*Diagrama: **El ciclo de vida de una ONT.** Siete estados unidos por flechas, cada flecha con el evento que la dispara y el sistema que lo registra. De izquierda a derecha, el camino principal: en tránsito, en bodega (recepción, la bodega escanea), asignada a cuadrilla (despacho), instalada (cierre de la orden en la app del técnico). Debajo, dos lazos de regreso: de instalada a en falla y en reparación (cambio por avería), y de ahí a en bodega si se repara o a dada de baja si no; y de instalada a recuperada (baja del cliente) y de ahí a en bodega tras probarla. A la derecha, la ONT de Carmen marcada en el estado «instalada».* ([ver el diagrama](https://aaramirez.github.io/oss/03-inventario-fisico.html#03-diagrama-3))

Dos detalles hacen que este ciclo importe fuera de la red. Primero, cada ONT es un **activo** (*asset*) que vale dinero: el área de finanzas la registra en el **ERP** (*Enterprise Resource Planning*, planificación de recursos empresariales), el sistema contable y de compras, que calcula su depreciación; el curso [Sistemas ERP](https://aaramirez.github.io/sistemas-erp/temario.html) lo trata. Si el inventario de red y el contable no coinciden, aparecen ONT «perdidas» que contabilidad sigue pagando. Segundo, las ONT recuperadas son baratas de reutilizar: un operador que no registra bien las bajas compra equipos nuevos teniendo cientos guardados sin saberlo.

## La planta externa en el mapa

La parte del inventario físico que está en la calle se registra sobre un mapa, en un **GIS** (*Geographic Information System*, sistema de información geográfica): postes, ductos, cables, empalmes, armarios, splitters y cajas, cada uno con sus coordenadas. El capítulo 37 de «Cómo funciona un telco», [La planta en el mapa](https://aaramirez.github.io/telco/37-la-planta-en-el-mapa.html), muestra qué se dibuja y cómo, y el diseño de esa planta (dónde van los splitters, cuántas cajas, el presupuesto óptico) es del curso [GPON: la red óptica pasiva](https://aaramirez.github.io/gpon/temario.html). Aquí basta con lo que el OSS necesita de ella.

El OSS no necesita el dibujo: necesita **la conectividad**. Para Las Acacias tiene que saber que el puerto `0/5/3` alimenta uno de los ocho splitters 1:8 del armario `ARM-ACA-01`; que ese splitter alimenta las cajas de cuatro manzanas, entre ellas la `NAP-ACA-14`; que en cada caja hay dos splitters 1:8, uno por mitad de manzana, y que el puerto 6 de esa caja está ocupado por la casa 214. Con esa cadena puede contestar dos preguntas que vienen en los capítulos siguientes: si hay lugar en una dirección (factibilidad, capítulo 5) y a quién afecta un corte (capítulo 4).

En el mercado hay GIS especializados en planta de fibra, como OZMap, y GIS de uso general y código abierto, como QGIS; lo importante no es la marca, sino que el GIS y el inventario del OSS **compartan los mismos identificadores**. Si el GIS llama a la caja «NAP 14 Acacias» y el inventario `NAP-ACA-14`, alguien tendrá que traducir a mano, y ahí empiezan los errores.

## Descubrimiento automático frente a carga manual

Hay dos formas de llenar el inventario: que una persona lo escriba o que el sistema le pregunte a la red. A lo segundo se le llama **descubrimiento** (*discovery*).

Los equipos **activos**, los que tienen electricidad y programas, pueden describirse a sí mismos. Una OLT sabe qué tarjetas tiene en cada ranura, con qué serie y qué versión de programa; sabe qué módulos ópticos hay en cada puerto y qué ONT están conectadas, con su número de serie. Un sistema de descubrimiento lo lee por varios caminos:

- **SNMP** (*Simple Network Management Protocol*, protocolo simple de gestión de red), el protocolo clásico de gestión, con una tabla estándar llamada **ENTITY-MIB** que describe todas las piezas físicas de un equipo y cuál está dentro de cuál. El curso [NMS: la gestión de red](https://aaramirez.github.io/nms/temario.html) explica SNMP a fondo.
- **NETCONF** (*Network Configuration Protocol*, protocolo de configuración de red) con modelos **YANG**, el lenguaje en que se describen los datos de un equipo; el modelo estándar de piezas físicas es `ietf-hardware`.
- La **consola** (*CLI*, *Command Line Interface*, interfaz de línea de comandos) o la API propia de cada fabricante, cuando no hay otra cosa.

Los equipos **pasivos**, en cambio, no hablan. Un splitter, una caja NAP, un cable o un empalme no tienen electricidad: nadie puede preguntarles nada. Toda la planta externa se carga a mano, desde el diseño y desde la app del técnico. Por eso el inventario de una red de fibra siempre es **mixto**: lo activo se descubre y lo pasivo se registra.

|  | Carga manual | Descubrimiento automático |
|---|---|---|
| Sirve para | Planta pasiva, ubicaciones, datos comerciales | Equipos activos: tarjetas, puertos, módulos, ONT conectadas |
| Ventaja | Registra lo que la red no puede contar | Es rápido, completo y no se cansa |
| Riesgo | Errores de tipeo, olvidos, cargas atrasadas | Copia también lo que está mal configurado |

Descubrir no basta: hay que **conciliar** (*reconcile*). El sistema compara lo descubierto con lo registrado y separa las diferencias en cuatro grupos: lo que coincide, lo que está en la red pero no en el inventario, lo que está en el inventario pero no en la red (los **fantasmas**) y lo que está en los dos pero con un dato distinto. Algunas diferencias se corrigen solas (la versión de programa de una tarjeta: la red la sabe mejor); otras van a una persona, porque copiar a ciegas lo que dice la red puede tapar un error de verdad.

*Diagrama: **Una conciliación, mensaje por mensaje.** Cuatro participantes: el inventario, el colector de descubrimiento, la OLT-NORTE-1 y la persona de la bandeja de conciliación. A las dos de la mañana, el inventario pide descubrir la OLT (①); el colector lee sus piezas por SNMP o NETCONF (② y ③) y le devuelve la lista al inventario (④). El inventario compara (⑤): las coincidencias no generan nada, las diferencias de versión de programa se actualizan solas (⑥) y las demás, como una ONT sin orden o una serie distinta, van a la bandeja (⑦). La persona revisa, pide verificar en campo si hace falta y corrige (⑧). A la derecha, las fases: lectura, comparación y resolución.* ([ver el diagrama](https://aaramirez.github.io/oss/03-inventario-fisico.html#03-diagrama-4))

### Práctica (en la terminal): Mira cómo un equipo describe sus piezas a quien le pregunte

La ENTITY-MIB es la tabla estándar con que un equipo de red cuenta, por SNMP, qué piezas tiene y cuál está dentro de cuál. Vas a descargar su norma, la [RFC 6933](https://www.rfc-editor.org/rfc/rfc6933), que trae un ejemplo completo, y buscar la lista de clases de piezas y la cadena de contención. Solo descargas un archivo de texto; no consultas ningún equipo.

```
# Windows (PowerShell)
curl.exe -sL -o rfc6933.txt https://www.rfc-editor.org/rfc/rfc6933.txt
Select-String -Path rfc6933.txt -Pattern "^ *chassis\(3\),$" -Context 0,7 | Select-Object -First 1
Select-String -Path rfc6933.txt -Pattern "entPhysicalClass\.\d+ +==" | Select-Object -First 11
Select-String -Path rfc6933.txt -Pattern "entPhysicalContainedIn\.\d+ +==" | Select-Object -First 11

# macOS y Linux
curl -sL -o rfc6933.txt https://www.rfc-editor.org/rfc/rfc6933.txt
grep -m1 -A 7 "^ *chassis(3),$" rfc6933.txt
grep -m 11 -E "entPhysicalClass\.[0-9]+ +==" rfc6933.txt
grep -m 11 -E "entPhysicalContainedIn\.[0-9]+ +==" rfc6933.txt
```

1. En la primera búsqueda, lee las clases de piezas: chasis, placa de fondo, contenedor (una ranura), fuente, ventilador, sensor, módulo (una tarjeta) y puerto.
2. En la segunda, mira de qué clase es cada una de las once primeras piezas del ejemplo: un chasis, dos ranuras, dos tarjetas y seis puertos.
3. En la tercera, mira dentro de qué está cada pieza (el número es el de la pieza contenedora; 0 es «dentro de nada»). Dibuja el árbol en un papel. Borra el archivo al terminar.

**Qué observar:** el equipo entrega su propia cadena de contención: la pieza 1 es el chasis, las 2 y 3 son ranuras dentro de él, las tarjetas 4 y 8 están dentro de esas ranuras y los puertos dentro de las tarjetas. Es la misma jerarquía de este capítulo, y es lo que un colector de descubrimiento lee para llenar el inventario sin que nadie escriba. En el ejemplo de la norma, cada pieza trae además su serie y su fabricante (`entPhysicalSerialNum`, `entPhysicalMfgName`). Nota lo que no aparece: ni el rack, ni la sala, ni la fibra que sale del puerto. Eso no lo sabe el equipo.

## La deuda de inventario: cuando el sistema no coincide con la calle

Cada vez que alguien cambia algo en la red sin registrarlo, el inventario se aleja un poco de la realidad. A esa distancia acumulada se le llama **deuda de inventario** (o de documentación), por analogía con una deuda: se paga después, y con intereses.

Las causas son casi siempre las mismas:

- **Cambios a mano** en un equipo, fuera del OSS: una tarjeta movida de ranura de madrugada para atender una falla.
- **Cierres de campo sin datos**: el técnico usa el puerto 7 porque el 6 estaba dañado y no lo anota.
- **Errores de tipeo**: en la casa 231 de Las Acacias se instaló la ONT `EJMP0002E531`, pero la orden se cargó con la `EJMP0002E351`. La activación falla y nadie entiende por qué hasta que alguien lee la etiqueta.
- **Migraciones de datos** de un sistema viejo a uno nuevo, que arrastran registros incompletos.

Y los síntomas también se repiten: ventas que prometen fibra en cajas llenas, técnicos que encuentran ocupado el puerto «libre», alarmas de equipos que nadie sabe a quién afectan, ONT que contabilidad paga y nadie encuentra. El capítulo 1 lo mostró con un solo puerto ocupado; multiplicado por miles, se vuelve el principal costo oculto de la operación.

La forma de medirla es la **exactitud del inventario** (*inventory accuracy*): de los registros revisados, qué porcentaje coincide con la realidad. Se obtiene de la conciliación automática para lo activo y de **auditorías de campo** por muestreo para lo pasivo: una cuadrilla abre un número de cajas elegidas al azar y compara. Las prácticas que la mantienen alta son conocidas:

1. **Nada a mano sin orden**: todo cambio en la red pasa por el OSS o se registra después con una orden de regularización.
2. **Cierre con datos validados**: la app del técnico obliga a escanear la serie y valida que el puerto exista y esté libre antes de cerrar.
3. **Descubrimiento diario** de los equipos activos, con su bandeja de diferencias atendida.
4. **Auditorías de la planta pasiva** por muestreo, priorizando las zonas con más órdenes fallidas.

Ponte en el lugar de quien atiende esa bandeja.

> **Laboratorio interactivo: Inventario frente a realidad**
>
> Mira lo que el descubrimiento de anoche leyó en la `OLT-NORTE-1` y lo que dice el inventario. Para cada diferencia, elige qué hacer: copiar el dato de la red al inventario, mandar a revisar, o dar de baja el registro. Mira cómo cambia la exactitud del inventario y qué pasa cuando copias a ciegas.
>

>
> Se usa en la página: https://aaramirez.github.io/oss/03-inventario-fisico.html#03-lab-2

> **Un caso real.** Un operador FTTH de la región descubrió, al preparar la migración a un sistema de inventario nuevo, que casi uno de cada diez puertos de sus cajas terminales figuraba libre cuando estaba ocupado, o al revés. Las instalaciones fallidas por «puerto ocupado» eran la primera causa de segunda visita. En vez de auditar toda la red a la vez, empezó por las zonas con más ventas, hizo obligatorio escanear la serie y fotografiar la caja al cerrar cada orden, y activó el descubrimiento diario de las ONT conectadas en cada puerto PON. Como cada ONT conectada delata qué puerto PON está en uso, la conciliación encontró por sí sola buena parte de los errores. En un año, las segundas visitas por esa causa bajaron a una fracción.

> **En la práctica.** Si trabajas en campo, la foto de la caja y el escaneo de la serie no son burocracia: son lo que evita que el próximo técnico encuentre ocupado el puerto que el sistema le dio. Si trabajas en la red, cada cambio hecho a mano es deuda; si es urgente, hazlo, pero deja la orden de regularización el mismo día. Y si trabajas en finanzas, pregunta por la exactitud del inventario: un número bajo explica compras de equipos que quizá ya están en una bodega.

Lo que te llevas de este capítulo: **un inventario vale lo que vale su coincidencia con la red real.**

### Pruébate

- **¿Qué niveles tiene la cadena de contención del inventario físico, del sitio a la ONT?**
  Respuesta: Sitio (central), sala y rack, equipo (la OLT), ranura y tarjeta, puerto y módulo óptico; y en la calle, armario con splitters, caja NAP con sus puertos y la ONT en la casa.
- **Nombra tres reglas de una buena convención de nombres.**
  Respuesta: Que los nombres sean únicos, legibles por personas, estables (sin datos que cambian, como la IP o el cliente), con jerarquía visible cuando ayuda y validados por el sistema.
- **¿Por qué cada objeto necesita además un identificador interno?**
  Respuesta: Porque el mismo equipo puede tener nombres distintos en distintos sistemas y el nombre puede corregirse; el identificador interno nunca cambia y es el que usan los sistemas para hablar entre ellos.
- **¿Qué estados recorre una ONT y qué evento la lleva a «instalada»?**
  Respuesta: En tránsito, en bodega, asignada a una cuadrilla, instalada, en falla o reparación, recuperada y dada de baja. Pasa a instalada cuando el técnico escanea su serie y cierra la orden en la app.
- **¿Por qué el inventario de una red de fibra no puede llenarse solo con descubrimiento automático?**
  Respuesta: Porque la planta externa es pasiva: splitters, cajas, cables y empalmes no tienen electricidad ni programas y no pueden informar nada. Se registran a mano, desde el diseño y desde el cierre en campo.
- **¿Qué es la deuda de inventario y cómo se mide?**
  Respuesta: Es la diferencia acumulada entre lo que dice el inventario y lo que hay en la red, causada por cambios sin registrar y errores de carga. Se mide con la exactitud del inventario: el porcentaje de registros que coinciden con la realidad, por conciliación automática y auditorías de campo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un MIB y qué es un OID en SNMP, y cómo se lee un número como 1.3.6.1.2.1.47?
   Pista: busca «SNMP OID MIB tree».
2. ¿Qué describe el modelo YANG `ietf-hardware` de la [RFC 8348](https://www.rfc-editor.org/rfc/rfc8348) y en qué se parece a la ENTITY-MIB?
   Pista: busca «[RFC 8348](https://www.rfc-editor.org/rfc/rfc8348) hardware management YANG».
3. ¿Qué es LLDP y cómo permite descubrir qué puerto de un equipo está conectado a qué puerto de otro?
   Pista: busca «Link Layer Discovery Protocol IEEE 802.1AB».
4. ¿Qué es un SFP y por qué los módulos ópticos son enchufables en lugar de venir soldados a la tarjeta?
   Pista: busca «SFP transceiver multi-source agreement».
5. ¿Cómo se calcula la depreciación de un equipo de red y por qué le importa a finanzas que una ONT esté «instalada» o «en bodega»?
   Pista: busca «depreciación activo fijo equipos de telecomunicaciones».

### Para saber más

- [La planta en el mapa, capítulo 37 de Cómo funciona un telco](https://aaramirez.github.io/telco/37-la-planta-en-el-mapa.html) · lectura
- [RFC 6933: Entity MIB versión 4 (IETF, inglés)](https://www.rfc-editor.org/rfc/rfc6933) · norma
- [Documentación de NetBox (inglés)](https://netboxlabs.com/docs/netbox/) · referencia
- [TMF639 Resource Inventory: especificación en GitHub (TM Forum, inglés)](https://github.com/tmforum-apis/TMF639_ResourceInventory) · norma
