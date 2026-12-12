---
titulo: "Producto, servicio y recurso: las tres capas que ordenan todo"
curso: "OSS: los sistemas que operan la red"
posicion: "Capítulo 02 de 12"
url: https://aaramirez.github.io/oss/02-producto-servicio-recurso.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Producto, servicio y recurso: las tres capas que ordenan todo

*Lo que vende el BSS, lo que entrega el OSS y lo que se ocupa en la red son tres cosas distintas. Este capítulo las separa con una analogía de cocina, descompone el plan de Carmen pieza por pieza y muestra por qué esa separación le ahorra a un operador meses de trabajo cuando cambia de equipos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/oss/02-producto-servicio-recurso.html.

Un lunes, el área de ingeniería de Fibra Ejemplo anuncia que las próximas centrales se equiparán con OLT de la marca B, más baratas que las de la marca A. En la reunión, la gerenta comercial pregunta lo único que le importa: «¿Tengo que cambiar algún plan, algún precio o alguna pantalla de venta?». La respuesta correcta es «no, ninguno». Que esa respuesta sea posible, y que sea cierta, depende de una decisión de diseño que se toma mucho antes: separar lo que se **vende** de lo que se **entrega** y de lo que se **usa** en la red.

Esas son las tres capas de este capítulo: **producto**, **servicio** y **recurso**. Las define el modelo de datos de la industria y las usan casi todos los sistemas de un operador, aunque cada uno les ponga otros nombres. Si las tienes claras, el resto del curso se ordena solo: el inventario guarda recursos, el gestor de órdenes trabaja con servicios y el BSS vende productos.

## La analogía del restaurante

> **Imagínalo así.** Piensa en un restaurante. El **menú** dice «Lasaña de la casa, 12 dólares, con bebida incluida los martes». Eso es lo que el cliente pide y paga; no dice cuánta harina lleva. En la cocina hay un **recetario**: la lasaña necesita una masa, una salsa boloñesa y una bechamel, cada una con sus pasos y sus cantidades. El cliente nunca lo ve. Y en la **despensa** están los ingredientes: harina, tomates, carne, leche. Se cuentan, se acaban, se reponen y se apartan para los pedidos del día.

Las tres capas del operador son esas tres partes del restaurante:

- **El plato del menú es el producto**: lo que se vende, con su nombre comercial, su precio y sus promociones. «Hogar 500 + Voz».
- **La receta es el servicio**: lo que hay que entregar para que el producto exista, descrito en términos técnicos. «Un servicio de Internet de 500/250 y un servicio de telefonía».
- **Los ingredientes son los recursos**: lo que la red tiene en cantidad limitada y se le asigna a cada cliente. Un puerto, una ONT, una VLAN, una dirección IP, un número de teléfono.

Fíjate en lo que la analogía deja ver. El mesero no necesita saber de qué marca es la harina, y el cocinero no necesita saber cuánto cuesta el plato. Si el proveedor de tomates cambia, **el menú no se reimprime**: solo se ajusta la receta, o ni eso. Y una misma salsa boloñesa sirve para la lasaña y para los espaguetis: las recetas se reutilizan.

La analogía tiene un límite. El plato se come y se termina; el servicio de Carmen dura años, y sus ingredientes (el puerto, la ONT, la VLAN) quedan ocupados todo ese tiempo. Por eso el operador no solo necesita recetas: necesita recordar qué ingredientes quedaron en cada plato servido. Esa memoria es el inventario de los capítulos 3 y 4.

*Diagrama: **Las tres capas.** Tres franjas, de arriba hacia abajo. Arriba, en naranja, el producto, que vive en el catálogo de productos del BSS: nombre, precio, promoción y plazo. En el medio, en violeta, el servicio, que vive en el catálogo de servicios del OSS, partido en dos pisos: el servicio que ve el cliente (CFS, en cajas blancas) y el servicio técnico (RFS, en fucsia). Abajo, en azul, los recursos, que viven en el inventario: puerto, ONT, VLAN, IP, perfil y número. A la izquierda, la pieza del restaurante que corresponde a cada franja: menú, recetario y despensa. A la derecha, quién habla en esa capa: ventas y finanzas arriba, el OSS en el medio, la red abajo.* ([ver el diagrama](https://aaramirez.github.io/oss/02-producto-servicio-recurso.html#02-diagrama-1))

## Producto: lo que se vende

El **producto** (*product*) es lo que el cliente compra y el operador factura. Vive en el **catálogo de productos** (*product catalog*) del BSS, que es el dueño de esta capa; el curso [BSS: los sistemas del negocio del operador](https://aaramirez.github.io/bss/temario.html) lo estudia a fondo. Aquí basta con saber qué tiene y qué no.

El modelo de datos del TM Forum, el **SID** (*Shared Information/Data model*, modelo compartido de información y datos), distingue dos piezas dentro del producto:

- La **especificación de producto** (*product specification*): qué es, en términos comerciales. «Internet residencial de 500 megas de bajada y 250 de subida, con una línea de teléfono fija».
- La **oferta de producto** (*product offering*): cómo se vende. Precio mensual, cargo de instalación, promoción de tres meses, plazo de 12 meses, canales donde se ofrece (web, tienda, televenta) y desde cuándo hasta cuándo está a la venta.

Una misma especificación puede tener varias ofertas: «Hogar 500 + Voz» a precio normal en la tienda y con descuento en la web durante diciembre. Para la red son idénticas; para facturación, no.

Cuando Carmen compra, el BSS crea su **producto** como una instancia: «Carmen Díaz tiene un Hogar 500 + Voz desde el 3 de diciembre, pedido `PC-48213`». Ese registro sabe el precio, el plazo y la fecha de corte, pero **no sabe nada de la red**: ni el puerto, ni la VLAN, ni la marca de la ONT. Lo único técnico que lleva son las **características** (*characteristics*) que el cliente eligió y que el OSS necesita: la velocidad, si quiere voz, la dirección de instalación.

Esa es la frontera: **el producto dice qué se prometió; el servicio, cómo se cumple.**

## Servicio orientado al cliente (CFS) y servicio orientado al recurso (RFS)

La capa del servicio es la del OSS, y tiene dos pisos que conviene no mezclar.

El **CFS** (*Customer Facing Service*, servicio orientado al cliente) es el servicio tal como lo percibe y lo nombra el cliente: «mi Internet» y «mi teléfono». Tiene características que el cliente entiende, como la velocidad o el número de línea, y **no dice con qué tecnología se entrega**. El Internet de 500/250 de Carmen es el mismo CFS si le llega por fibra GPON, por XGS-PON o por radio. Por eso al CFS también se le llama servicio comercialmente visible: es lo que el BSS pide en la orden y lo que atención ve en la pantalla.

El **RFS** (*Resource Facing Service*, servicio orientado al recurso) es el servicio técnico que la red necesita para que el CFS funcione. El cliente nunca lo ve ni lo nombra, y **sí depende de la tecnología**. Para el Internet de Carmen hacen falta, entre otros:

- un **acceso GPON**: la ONT dada de alta en un puerto PON, con su canal de gestión;
- una **sesión de banda ancha** en el BNG, del tipo **IPoE** (*IP over Ethernet*, IP sobre Ethernet), con el perfil de velocidad del plan;

y para su teléfono:

- una **línea SIP** en la plataforma de voz: una cuenta del protocolo **SIP** (*Session Initiation Protocol*, protocolo de inicio de sesión), el que usan los teléfonos sobre IP para registrarse y hacer llamadas, con el número asignado.

|  | CFS | RFS |
|---|---|---|
| Quién lo ve | El cliente, el BSS, atención | Solo el OSS y la red |
| Ejemplo | Internet 500/250, Telefonía fija | Acceso GPON, sesión IPoE, línea SIP |
| Depende de la tecnología | No | Sí |
| Si cambia la tecnología | Queda igual | Cambia o se reemplaza |

La regla práctica para distinguirlos: **si el cliente podría reclamar por él con sus propias palabras, es un CFS**. «Se me cayó el Internet» es un reclamo sobre un CFS. Nadie llama para decir «se cayó mi sesión IPoE».

Hay un detalle importante. Un RFS puede servir a varios CFS. El acceso GPON de Carmen es uno solo, y por él viajan su Internet y su teléfono. Si un día Carmen da de baja la voz, se borra la línea SIP, pero el acceso GPON se queda, porque el Internet lo sigue usando. Si el OSS no supiera que ese RFS es compartido, podría liberar el puerto al dar de baja la voz y dejarla sin Internet. El capítulo 11 vuelve sobre esta trampa en las bajas.

## Recursos: lo que se ocupa en la red

Los **recursos** (*resources*) son las cosas concretas de la red que se asignan a un servicio. Tienen tres rasgos que los separan de los servicios: son **finitos** (hay 64 lugares de ONT por puerto PON en el diseño de Las Acacias, y no más), tienen **estado** (libre, reservado, asignado, en reparación) y **se pueden contar** (cuántos quedan libres en una caja, en un puerto, en un bloque de direcciones).

Se dividen en dos familias. Los **recursos físicos** (*physical resources*) se pueden tocar: un puerto de la caja NAP, un puerto PON, una ONT. Los **recursos lógicos** (*logical resources*) se configuran: una VLAN, una dirección IP, un perfil de velocidad, un número de teléfono. El capítulo 3 trata los primeros y el 4, los segundos.

Estos son los de Carmen:

| Recurso | Tipo | Valor de Carmen | Se acaba | Quién lo usa |
|---|---|---|---|---|
| Puerto de la caja **NAP** (*Network Access Point*, punto de acceso a la red, la caja de la manzana donde se conecta el cable de cada casa) | Físico | Puerto 6 de `NAP-ACA-14` | Sí: 16 por caja | Acceso GPON |
| Puerto **PON** (*Passive Optical Network*, red óptica pasiva) | Físico | `0/5/3` de la `OLT-NORTE-1` | Sí: 64 ONT por puerto | Acceso GPON |
| Número de ONT en el puerto | Lógico | 5 (`0/5/3/5`) | Sí: hasta 128 por puerto en muchas OLT GPON | Acceso GPON |
| **ONT** (*Optical Network Terminal*, terminal de red óptica) | Físico | Marca A, serie `EJMP0002D214` | Sí: las que haya en bodega | Acceso GPON |
| **VLAN** (*Virtual LAN*, red local virtual) | Lógico | 100 Internet, 30 voz, 50 gestión | Sí: 4.094 por dominio | Sesión, línea SIP, acceso |
| Perfil de velocidad | Lógico | 500/250 | No: se comparte | Sesión IPoE |
| Dirección IP | Lógico | `100.64.12.142`, del bloque del `BNG-NORTE-1` | Sí: las del bloque | Sesión IPoE |
| Número de teléfono | Lógico | `(02) 555-0148` | Sí: los del plan de numeración | Línea SIP |

Dos filas merecen comentario. El **perfil de velocidad** es un recurso que no se agota: cientos de clientes usan el mismo perfil 500/250. Se registra igual, porque el servicio tiene que decir cuál usa, pero nadie lo «reserva». Y la VLAN 100 tampoco es solo de Carmen: en el diseño de Fibra Ejemplo todos los clientes residenciales de la OLT comparten la VLAN de Internet, y cada cliente se distingue por su puerto y su número de ONT. El curso [OLT: la cabecera de la red de fibra](https://aaramirez.github.io/olt/temario.html) explica cómo la OLT separa ese tráfico.

## El catálogo de servicios: las recetas técnicas, versionadas

El **catálogo de servicios** (*service catalog*) es el recetario del OSS. Para cada CFS y cada RFS guarda una **especificación de servicio** (*service specification*): un molde que dice qué características tiene, qué valores admite, de qué otros servicios depende y qué recursos necesita. A su lado hay un **catálogo de recursos** (*resource catalog*) con los moldes de cada tipo de recurso: qué es un «puerto PON GPON», qué datos tiene una «ONT marca A».

La especificación del CFS de Internet residencial de Fibra Ejemplo, simplificada, dice:

- **Nombre e identificador**: `CFS-INTERNET-RES`, versión 3.
- **Características**: velocidad de bajada (200, 500 o 1.000 Mbps), velocidad de subida (la mitad de la bajada), dirección IP fija (sí o no).
- **Depende de**: un RFS de acceso (`RFS-ACCESO-GPON` o, desde la versión 3, `RFS-ACCESO-XGSPON`) y un RFS de sesión (`RFS-SESION-IPOE`).
- **Reglas**: 1.000 Mbps solo si el acceso es XGS-PON o si el puerto GPON tiene capacidad; IP fija solo con un recargo del producto.

Con esa receta, el gestor de órdenes no improvisa: lee el molde y sabe qué hijos crear y qué recursos pedir. Así, agregar un plan nuevo de 800 megas es agregar un valor a una característica y probarlo, no programar un flujo nuevo.

### Versiones y ciclo de vida

Las recetas cambian. Un día la sesión pasa de **PPPoE** (*Point-to-Point Protocol over Ethernet*, protocolo punto a punto sobre Ethernet) a IPoE; otro día se agrega XGS-PON. Si el catálogo cambiara la receta sin más, los servicios ya instalados quedarían descritos con un molde que ya no es el suyo. Por eso cada especificación tiene **versión** (*version*) y **estado de ciclo de vida** (*lifecycle status*): en diseño, en pruebas, activa, en retiro y retirada.

Las reglas de fondo son tres. **Las órdenes nuevas usan la versión activa.** **Cada servicio instalado recuerda con qué versión se construyó.** Y **una versión no se retira mientras queden servicios vivos que la usen**, salvo que se los migre. Así conviven, en la misma red, clientes con la receta de 2022 y clientes con la de este año, y el OSS sabe tratar a cada uno.

*Diagrama: **Tres versiones de una misma receta.** Una línea de tiempo de izquierda a derecha con tres barras, una por versión del CFS de Internet residencial. La versión 1 (sesión PPPoE, solo GPON) estuvo activa al principio y hoy está retirada: ya no le quedan clientes. La versión 2 (sesión IPoE, solo GPON) está en retiro: no se vende, pero sigue sosteniendo a miles de clientes instalados. La versión 3 (IPoE, GPON o XGS-PON) es la activa: con ella se armó el pedido de Carmen. Debajo de cada barra, cuántos servicios vivos la usan; las flechas punteadas muestran las migraciones de clientes de una versión a la siguiente.* ([ver el diagrama](https://aaramirez.github.io/oss/02-producto-servicio-recurso.html#02-diagrama-4))

En el mercado, el TM Forum publica dos APIs para estos catálogos: la **TMF633** (*Service Catalog*) y la **TMF634** (*Resource Catalog*); la del catálogo de productos del BSS es la **TMF620** (*Product Catalog*). Míralas por dentro.

### Práctica (en la terminal): Mira cómo una especificación de producto apunta a la de servicio

Vas a descargar las especificaciones públicas del catálogo de productos (TMF620) y del catálogo de servicios (TMF633) del TM Forum y listar los campos de sus moldes. Solo descargas dos archivos de texto a tu carpeta actual.

```
# Windows (PowerShell)
curl.exe -sL -o tmf620.json https://raw.githubusercontent.com/tmforum-apis/TMF620_ProductCatalog/main/TMF620-ProductCatalog-v4.1.0.swagger.json
curl.exe -sL -o tmf633.json https://raw.githubusercontent.com/tmforum-apis/TMF633_ServiceCatalog/main/TMF633-ServiceCatalog-v4.0.0.swagger.json
(Get-Content tmf620.json -Raw | ConvertFrom-Json).definitions.ProductSpecification.properties.PSObject.Properties.Name
(Get-Content tmf633.json -Raw | ConvertFrom-Json).definitions.ServiceSpecification.properties.PSObject.Properties.Name
(Get-Content tmf633.json -Raw | ConvertFrom-Json).definitions.ResourceSpecificationRef.properties.PSObject.Properties.Name

# macOS y Linux
curl -sL -o tmf620.json https://raw.githubusercontent.com/tmforum-apis/TMF620_ProductCatalog/main/TMF620-ProductCatalog-v4.1.0.swagger.json
curl -sL -o tmf633.json https://raw.githubusercontent.com/tmforum-apis/TMF633_ServiceCatalog/main/TMF633-ServiceCatalog-v4.0.0.swagger.json
python3 -c "import json; print(list(json.load(open('tmf620.json'))['definitions']['ProductSpecification']['properties']))"
python3 -c "import json; print(list(json.load(open('tmf633.json'))['definitions']['ServiceSpecification']['properties']))"
python3 -c "import json; print(list(json.load(open('tmf633.json'))['definitions']['ResourceSpecificationRef']['properties']))"
```

1. En la lista de la especificación de producto (TMF620) busca `serviceSpecification` y `resourceSpecification`: son las flechas que bajan del producto a las otras capas.
2. En la especificación de servicio (TMF633) busca `version`, `lifecycleStatus`, `specCharacteristic`, `serviceSpecRelationship` y `resourceSpecification`.
3. Mira qué datos tiene una referencia a un recurso: un identificador, un nombre y una versión, nada más. Borra los archivos al terminar.

**Qué observar:** el producto no copia las recetas: las **referencia** por identificador y versión, y la especificación de servicio hace lo mismo con los recursos. Cada capa apunta a la de abajo sin meterse en ella. Los campos `version` y `lifecycleStatus` son el versionado de esta sección, y `serviceSpecRelationship` es como se dice, en la norma, que un CFS depende de un RFS. Si los nombres cambiaron, el TM Forum pudo publicar una versión nueva; los archivos de esta versión siguen en los mismos repositorios.

## Descomponer un plan de 500 megas con telefonía

Ahora junta todo con el pedido de Carmen. **Descomponer** (*decompose*) es partir lo que se vendió en servicios y recursos siguiendo las recetas. Lo hace el gestor de órdenes, el tema del capítulo 6, pero la lógica es la de este capítulo.

1. **Del producto a los CFS.** El BSS manda la orden de servicio `OS-77120` para el producto «Hogar 500 + Voz». La especificación del producto dice que se realiza con dos CFS: `CFS-INTERNET-RES` con bajada 500 y subida 250, y `CFS-VOZ-RES` con una línea.
2. **De cada CFS a sus RFS.** El catálogo dice que el Internet necesita un `RFS-ACCESO-GPON` (porque en la dirección de Carmen la red es GPON) y un `RFS-SESION-IPOE`; la voz necesita un `RFS-LINEA-SIP` y **el mismo** acceso. El gestor no crea dos accesos: reconoce que ya hay uno en la orden y lo comparte.
3. **De cada RFS a sus recursos.** El acceso GPON pide al inventario un puerto en la caja NAP, un puerto PON con lugar, un número de ONT y una ONT (la que el técnico instale); la sesión pide el perfil 500/250 y una dirección del bloque del BNG; la línea SIP pide un número de teléfono y la VLAN 30.

*Diagrama: **El árbol de «Hogar 500 + Voz».** De arriba hacia abajo. En la raíz, en naranja, el producto de Carmen. Debajo, en violeta, sus dos CFS: Internet 500/250 y Telefonía fija. Debajo, en fucsia, los tres RFS: acceso GPON, sesión IPoE y línea SIP; el acceso GPON tiene dos flechas gruesas que llegan desde arriba, porque lo comparten el Internet y la voz. En la fila de abajo, en azul, los recursos con los valores de Carmen: puerto 6 de NAP-ACA-14, puerto PON 0/5/3 con la ONT 5, la ONT EJMP0002D214 y la VLAN 50 cuelgan del acceso; el perfil 500/250, la VLAN 100 y la IP 100.64.12.142, de la sesión; el número (02) 555-0148 y la VLAN 30, de la línea SIP.* ([ver el diagrama](https://aaramirez.github.io/oss/02-producto-servicio-recurso.html#02-diagrama-2))

El orden también importa, y sale de las mismas recetas: no se puede abrir la sesión antes de que exista el acceso, ni registrar la línea SIP antes de que la ONT esté en línea. La figura siguiente muestra la conversación entre sistemas mientras se arma el árbol.

*Diagrama: **La descomposición, mensaje por mensaje.** Cuatro participantes: el BSS, el gestor de órdenes, el catálogo de servicios y el inventario; el tiempo corre hacia abajo. En el pedido (①), el BSS manda la orden OS-77120 con dos CFS. En la receta (② a ⑤), el gestor pide al catálogo la versión activa de cada CFS y recibe sus RFS: dos para el Internet, uno más para la voz, y la indicación de que el acceso es compartido. En los recursos (⑥ y ⑦), el gestor pide al inventario los recursos de los tres RFS y recibe nueve recursos reservados. Al final (⑧), el gestor tiene el plan: un árbol con dos CFS, tres RFS y nueve recursos, listo para la orquestación. A la derecha, las fases y cuánto tardan: todo en segundos.* ([ver el diagrama](https://aaramirez.github.io/oss/02-producto-servicio-recurso.html#02-diagrama-3))

Hazlo tú. Cada pieza del plan de Carmen tiene su capa, y algunas engañan.

> **Laboratorio interactivo: Descompón el plan**
>
> Arrastra cada pieza del plan «Hogar 500 + Voz» a su capa: producto, servicio al cliente (CFS), servicio técnico (RFS) o recurso. En el celular o con el teclado, toca la pieza y después la capa. Al acertar todas, mira el árbol completo y cuántos recursos comparten los dos servicios.
>
> Piezas sin ubicar (arrástralas o tócalas y después toca una capa):
>
> Se usa en la página: https://aaramirez.github.io/oss/02-producto-servicio-recurso.html#02-lab-1

## Por qué separar: cambiar de equipos sin tocar el producto

Volvamos a la reunión del principio. Fibra Ejemplo instala OLT de la marca B en las centrales nuevas. ¿Qué cambia en cada capa?

- **Producto**: nada. «Hogar 500 + Voz» se vende igual, al mismo precio, en todas las centrales.
- **CFS**: nada. El Internet sigue siendo 500/250 y la voz sigue siendo una línea.
- **RFS**: casi nada. El acceso sigue siendo GPON; la especificación del RFS no cambia, aunque el inventario ahora sabe que unos accesos están en OLT de la marca A y otros en la marca B.
- **Recursos**: aquí sí cambia. Los puertos de la marca B se numeran de otra manera, los perfiles tienen otros nombres y los comandos para dar de alta una ONT son distintos. Eso lo absorben el catálogo de recursos y el **adaptador** de la marca B en la activación (capítulo 8).

Ahora imagina el mismo cambio en un operador **sin capas**, donde cada producto del catálogo guarda directamente los comandos de la OLT que hay que ejecutar. Si el catálogo tiene 30 productos (planes, combos, promociones con velocidad distinta), los 30 tienen comandos de la marca A escritos adentro. Para vender en las centrales de la marca B hay que duplicar o editar los 30, probarlos todos y mantener dos copias de cada uno para siempre. Con capas, se escribe **un** adaptador nuevo y se prueba una vez.

*Diagrama: **Con y sin capas, al cambiar de fabricante.** Dos paneles. A la izquierda, sin capas: seis productos, cada uno con una flecha directa hacia la OLT de la marca A y otra, nueva, hacia la de la marca B; las flechas se cruzan y suman doce caminos que hay que probar. A la derecha, con capas: los mismos seis productos bajan a dos CFS, que bajan a tres RFS, que llegan a la activación; solo ahí hay dos adaptadores, uno por marca. El cambio queda encerrado en una caja resaltada al pie. Debajo de cada panel, cuántas piezas hay que tocar: doce frente a una.* ([ver el diagrama](https://aaramirez.github.io/oss/02-producto-servicio-recurso.html#02-diagrama-5))

El mismo razonamiento vale para cambios más grandes. Si el operador pasa un barrio de GPON a **XGS-PON** (*10-Gigabit-capable Symmetric PON*, PON simétrica de 10 gigabits), el producto y el CFS quedan igual, el RFS de acceso cambia por otro (`RFS-ACCESO-XGSPON`) y los recursos cambian casi todos: otro puerto, otra ONT. Y si lo que cambia es comercial, por ejemplo una promoción nueva, solo se toca el producto: la red ni se entera. **Cada tipo de cambio se queda en su capa.**

> **Laboratorio interactivo: Cambia el fabricante**
>
> Elige un cambio: OLT de otra marca, paso a XGS-PON, un plan nuevo de 800 megas o una promoción. Mira qué piezas de cada capa cambian (naranja) y cuáles quedan igual (verde). Después mueve el número de productos del catálogo y compara cuántas piezas hay que editar y probar con capas y sin ellas, cuando cada producto guarda sus propios comandos.
>
> Se usa en la página: https://aaramirez.github.io/oss/02-producto-servicio-recurso.html#02-lab-2

La separación tiene un costo, y conviene decirlo: más modelos que mantener, más consultas entre sistemas y la tentación de crear especificaciones para todo. Por eso los operadores pequeños suelen empezar con un catálogo de servicios mínimo, dos o tres CFS y unos pocos RFS, y lo hacen crecer cuando aparece el segundo fabricante o la segunda tecnología, que es justo cuando la separación empieza a pagar.

> **Un caso real.** Un operador FTTH de la región creció con un sistema de activación en el que cada plan comercial tenía escrito su propio guion de comandos para la OLT. Cuando compró una segunda marca de OLT, el equipo de sistemas tuvo que duplicar los guiones de más de cuarenta planes y promociones, y durante meses aparecieron clientes que, según la central donde estaban, navegaban a la velocidad de otro plan. La solución fue dar un paso atrás: definir unos pocos servicios técnicos (acceso, sesión y voz) con sus perfiles, hacer que cada plan apuntara a esos servicios y dejar los comandos solo en un adaptador por marca. El siguiente cambio de fabricante, años después, se resolvió escribiendo un adaptador más.

> **En la práctica.** Si trabajas en producto o en ventas, puedes crear promociones y combos sin pedir nada a la red siempre que no inventes una característica técnica nueva; si la inventas (una velocidad que no existe en el catálogo de servicios), alguien tiene que crear la receta antes de vender. Si trabajas en atención, habla con el cliente en CFS («su servicio de Internet»), pero busca la falla en los RFS y los recursos. Y si trabajas en la red, recuerda que un perfil creado a mano en una OLT, sin pasar por el catálogo, es un ingrediente que ninguna receta conoce.

Lo que te llevas de este capítulo: **el producto no conoce a la red y la red no conoce al producto; el servicio es el puente entre los dos.**

### Pruébate

- **¿Qué diferencia hay entre un producto, un servicio y un recurso?**
  Respuesta: El producto es lo que se vende y se factura (nombre, precio, promoción); el servicio es lo que hay que entregar para cumplirlo, descrito técnicamente; el recurso es lo que la red tiene en cantidad limitada y se asigna a cada servicio (puerto, ONT, VLAN, IP, número).
- **¿Cómo distingues un CFS de un RFS?**
  Respuesta: El CFS es el servicio que el cliente percibe y podría nombrar en un reclamo («mi Internet»), y no depende de la tecnología. El RFS es el servicio técnico que lo hace posible (acceso GPON, sesión IPoE), lo ve solo el operador y depende de la tecnología.
- **¿Por qué el acceso GPON de Carmen no se libera si da de baja la voz?**
  Respuesta: Porque ese RFS es compartido: lo usan el CFS de Internet y el de voz. Mientras el Internet siga activo, el acceso y sus recursos (puerto, ONT) siguen asignados.
- **¿Para qué sirve versionar las especificaciones del catálogo de servicios?**
  Respuesta: Para que las órdenes nuevas usen la receta activa sin romper los servicios ya instalados, que recuerdan con qué versión se construyeron. Una versión no se retira mientras tenga servicios vivos, salvo que se migren.
- **Fibra Ejemplo cambia la marca de sus OLT. ¿Qué capas cambian?**
  Respuesta: El producto y el CFS no cambian; el RFS casi no cambia; los recursos y la forma de configurarlos sí cambian, y eso lo absorben el catálogo de recursos y el adaptador de la nueva marca en la activación.
- **¿Por qué el perfil de velocidad 500/250 no se «reserva» como un puerto?**
  Respuesta: Porque no se agota: lo comparten todos los clientes de ese plan. Se registra qué perfil usa cada servicio, pero no hace falta apartarlo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué otras entidades además de producto, servicio y recurso define el modelo SID del TM Forum, y qué es un «dominio» en ese modelo?
   Pista: busca «TM Forum SID domains GB922».
2. ¿Qué es YANG y cómo se usa para describir un servicio de red de forma que una máquina lo entienda?
   Pista: busca «[RFC 8309](https://www.rfc-editor.org/rfc/rfc8309) service models YANG».
3. ¿Qué es TOSCA y por qué algunos orquestadores describen sus servicios con plantillas en ese lenguaje?
   Pista: busca «OASIS TOSCA network service».
4. ¿Qué es el versionado semántico (mayor.menor.parche) y cuándo un cambio en una especificación rompe la compatibilidad?
   Pista: busca «semantic versioning».
5. ¿Qué es IMS y qué papel cumple en la telefonía fija de un operador de fibra?
   Pista: busca «IP Multimedia Subsystem 3GPP».

### Para saber más

- [TMF633 Service Catalog: especificación en GitHub (TM Forum, inglés)](https://github.com/tmforum-apis/TMF633_ServiceCatalog) · norma
- [TMF620 Product Catalog: especificación en GitHub (TM Forum, inglés)](https://github.com/tmforum-apis/TMF620_ProductCatalog) · norma
- [OSS: del pedido al servicio funcionando, capítulo 36 de Cómo funciona un telco](https://aaramirez.github.io/telco/36-oss.html) · lectura
- [El orquestador, capítulo 38 de Cómo funciona un telco](https://aaramirez.github.io/telco/38-el-orquestador.html) · lectura
- [RFC 8309: Service Models Explained (IETF, inglés)](https://www.rfc-editor.org/rfc/rfc8309) · norma
