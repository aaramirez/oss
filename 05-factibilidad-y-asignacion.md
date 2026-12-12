---
titulo: "Factibilidad, reserva y asignación de recursos"
curso: "OSS: los sistemas que operan la red"
posicion: "Capítulo 05 de 12"
url: https://aaramirez.github.io/oss/05-factibilidad-y-asignacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Factibilidad, reserva y asignación de recursos

*Antes de que Carmen apriete «Contratar», el OSS ya contestó si en su casa se puede instalar. Este capítulo abre esa respuesta pieza por pieza y muestra cómo se aparta un puerto para que dos ventas no lo prometan a la vez, y cómo se libera cuando la venta se cae.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/oss/05-factibilidad-y-asignacion.html.

Un miércoles por la noche, Carmen Díaz escribe en la página de Fibra Ejemplo «Las Acacias, manzana 14, casa 214» y aprieta «Ver planes». En menos de dos segundos la página le muestra tres opciones: 200, 500 y 1.000 megas. Elige «Hogar 500 + Voz». Ese mismo miércoles, a la misma hora, Andrés, vendedor de la tienda del centro, atiende a un vecino de la casa 219 que quiere lo mismo. Los dos pedidos caen en la misma caja de la misma manzana, y los dos se quedan con un puerto distinto, sin que nadie se entere de que estuvieron a un segundo de chocar.

Detrás de esos dos segundos hay tres preguntas que el OSS responde sin que nadie las vea. La primera, **¿se puede?**: si en esa dirección hay red, una caja con lugar y un puerto de la central con capacidad. La segunda, **¿para quién?**: apartar lo que se va a usar para que la venta siguiente no lo prometa otra vez. La tercera, **¿hasta cuándo?**: devolver lo apartado si la venta se cae, porque un puerto guardado para nadie es una venta que no se podrá hacer.

Este capítulo recorre las tres. Usa el inventario físico y el lógico de los capítulos 3 y 4, y deja el puerto de Carmen listo para que la orden de servicio del capítulo 6 lo use.

> **Imagínalo así.** Piensa en la venta de entradas de un cine por Internet. Primero eliges la función y la página te muestra qué butacas están libres: eso es la factibilidad. Cuando tocas una butaca, la página la pinta de gris para todos los demás y te da diez minutos para pagar: eso es la reserva. Si pagas, la butaca es tuya y el día de la función te sientas en ella: eso es la asignación. Si no pagas a tiempo, la butaca vuelve a estar libre para otro: eso es la liberación. Y si la página fuera descuidada, dos personas podrían comprar la misma butaca al mismo tiempo y descubrirlo en la sala, a oscuras.

La analogía tiene un límite: la butaca se libera sola al terminar la función; el puerto de Carmen, solo cuando alguien avisa que ella se fue (capítulo 11).

## Factibilidad: dirección, cobertura, caja con puerto libre y capacidad del puerto PON

**Factibilidad** (*feasibility*, también llamada viabilidad técnica o calificación del servicio, *service qualification*) es la respuesta del OSS a una pregunta concreta: **¿se puede dar este servicio en esta dirección?** No es lo mismo que la **cobertura** (*coverage*), que es el mapa general de las zonas donde hay red. Que la fibra pase por el barrio no garantiza que la casa 214 tenga dónde conectarse.

El capítulo 36 de «Cómo funciona un telco», [OSS: del pedido al servicio funcionando](https://aaramirez.github.io/telco/36-oss.html), presenta las tres condiciones de una dirección factible en fibra, y el 37, [La planta en el mapa](https://aaramirez.github.io/telco/37-la-planta-en-el-mapa.html), muestra cómo las responde un **GIS** (*Geographic Information System*, sistema de información geográfica), el mapa donde se dibuja la planta, incluido el problema de convertir una dirección escrita en un punto del mapa. Aquí se abre la respuesta completa, eslabón por eslabón, tal como la arma el OSS.

### La cadena de la factibilidad

La respuesta para la casa de Carmen recorre la red al revés, desde la casa hasta la central, y en cada eslabón hace una pregunta:

1. **¿La dirección existe y es única?** El sistema **normaliza** (*normalizes*) lo que escribió Carmen: la convierte en una dirección del catálogo de direcciones del operador, con su código, y la ubica en el mapa. «Las Acacias, mz 14, casa 214» y «Urb. Las Acacias casa 214» tienen que terminar en el mismo registro. Si la dirección no se encuentra o tiene dos candidatas, la respuesta no es «no», sino «no sé»: hay que pedir más datos.
2. **¿Está en la zona servida?** Las Acacias es una **zona construida** (*built area*): sus 512 casas ya tienen la red pasando por delante. A cada una de esas casas la industria la llama **hogar pasado** (*home passed*): una casa a la que se le puede instalar sin obra en la calle.
3. **¿Hay una caja cerca, con un puerto libre?** La caja de la manzana 14 es la **NAP-ACA-14**; NAP es *Network Access Point*, punto de acceso a la red, la caja en la calle donde se conecta la **acometida** (*drop cable*), el cable de fibra que llega hasta la casa. Tiene 16 puertos, uno por cada casa de la manzana. El sistema revisa dos cosas: que la casa esté dentro del largo máximo de acometida que acepta el operador (Fibra Ejemplo usa 250 metros por recorrido real, no en línea recta) y que la caja tenga un puerto en estado «libre».
4. **¿La cadena hacia atrás tiene lugar?** La caja cuelga de un **splitter** (divisor óptico) del armario `ARM-ACA-01`, a la entrada del barrio, y ese splitter cuelga del puerto **PON** (*Passive Optical Network*, red óptica pasiva) `0/5/3` de la `OLT-NORTE-1`, en la central Norte. Un puerto PON es una salida de la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central que atiende a todas las casas de una zona por una misma fibra. En Las Acacias cada puerto tiene un tope de 64 casas, por el diseño de la planta. Si ya tuviera 64 equipos, no habría dónde.
5. **¿El puerto PON aguanta el plan pedido?** Un puerto **GPON** (*Gigabit-capable Passive Optical Network*, red óptica pasiva con capacidad de gigabits) reparte unos 2,5 gigabits por segundo de bajada entre todas las casas que cuelgan de él. Fibra Ejemplo tiene una regla de venta: el plan de 1.000 megas solo se ofrece si el uso del puerto en la hora de más tráfico está por debajo del 60 %. Los planes de 200 y 500 se venden mientras haya lugar.
6. **¿Llega luz suficiente?** El presupuesto óptico de Las Acacias se calculó al diseñar la planta, y la casa más lejana del barrio queda dentro del rango que acepta una **ONT** (*Optical Network Terminal*, terminal de red óptica), el equipo donde termina la fibra en la casa: de −8 a −27 dBm para una ONT GPON clase B+. El OSS no recalcula la luz en cada venta; usa la distancia estimada y marca las casas que el diseño dejó al límite. El cálculo completo está en el curso [GPON: la red óptica pasiva](https://aaramirez.github.io/gpon/temario.html).

*Diagrama: **La cadena de la factibilidad para la casa 214.** De izquierda a derecha, el camino que recorre la respuesta: la casa de Carmen, la acometida hasta la caja `NAP-ACA-14` de la manzana 14 (16 puertos), la fibra de distribución hasta el splitter del armario `ARM-ACA-01`, la troncal de unos 3 km y el puerto PON `0/5/3` de la `OLT-NORTE-1` (tope de 64 casas, unos 2,5 Gbit/s de bajada compartidos). Debajo de cada eslabón, la pregunta que el OSS le hace y el dato que mira en el inventario. A la derecha, las tres respuestas posibles: sí, sí con otra opción, o no, siempre con el motivo.* ([ver el diagrama](https://aaramirez.github.io/oss/05-factibilidad-y-asignacion.html#05-diagrama-1))

### Tres respuestas, siempre con motivo

El resultado no es un «sí» o un «no» a secas. La industria lo ordena en tres respuestas, y las **APIs abiertas** (*Open APIs*) del TM Forum, la asociación de operadores que publica contratos comunes entre sistemas, las fijan en la **TMF645** (*Service Qualification*, calificación del servicio):

- **Calificado** (*qualified*): se puede, tal como se pidió.
- **Alternativa** (*alternate*): no se puede lo pedido, pero sí otra cosa. Por ejemplo, 1.000 megas no, porque el puerto PON va cargado, pero 500 sí. O sí se puede, pero con una obra que tarda tres semanas.
- **No calificado** (*unqualified*): no se puede. La casa está fuera de la zona, la caja está llena y no hay obra prevista, o la dirección no aparece.

En los tres casos la respuesta trae el **motivo**. «No hay cobertura» es lo que escucha el cliente; «caja NAP-ACA-14 con 16 de 16 puertos ocupados» es lo que necesitan saber ventas, el área que planifica la red y el gerente que decide si se amplía. Una respuesta sin motivo no se puede discutir ni corregir.

Pruébalo en un mapa de las cuatro manzanas que cuelgan del puerto PON de Carmen, más una calle vecina.

> **Laboratorio interactivo: ¿Hay puerto?**
>
> Toca una casa del mapa y elige un plan. Mira la cadena de preguntas que recorre la factibilidad, cuál falla y qué respuesta recibe el vendedor: calificado, alternativa o no calificado, con el motivo. Prueba la casa 214 de Carmen, una casa de la calle de atrás, una de la manzana con la caja llena y pide 1.000 megas en el puerto más cargado.
>
> Valores de ejemplo. La regla de Fibra Ejemplo para vender 1.000 megas es un uso del puerto PON menor al 60 % en la hora de más tráfico.
>
> Se usa en la página: https://aaramirez.github.io/oss/05-factibilidad-y-asignacion.html#05-lab-1

Una consulta de factibilidad no aparta nada: es una pregunta. Entre el «sí» que leyó Carmen y el momento en que apretó «Contratar» pasaron tres minutos, y en esos tres minutos el puerto pudo dejar de estar libre. Por eso la factibilidad tiene una fecha de vencimiento corta y, cuando la venta se concreta, el OSS vuelve a preguntar justo antes de reservar.

### Práctica (en la terminal): Lee el contrato de una consulta de factibilidad

El TM Forum publica en GitHub, gratis y sin registro, la especificación de la API de factibilidad, TMF645. Vas a descargarla y buscar las tres respuestas posibles y los estados por los que pasa un servicio. Solo descargas un archivo de texto a tu carpeta actual.

```
# Windows (PowerShell)
curl.exe -sL -o tmf645.json https://raw.githubusercontent.com/tmforum-apis/TMF645_ServiceQualification/main/TMF645-ServiceQualification-v4.0.0.swagger.json
$d = Get-Content tmf645.json -Raw | ConvertFrom-Json
$d.definitions.CheckServiceQualification.properties.qualificationResult.description
$d.definitions.ServiceStateType.enum
$d.paths.PSObject.Properties.Name

# macOS y Linux
curl -sL -o tmf645.json https://raw.githubusercontent.com/tmforum-apis/TMF645_ServiceQualification/main/TMF645-ServiceQualification-v4.0.0.swagger.json
grep -m 1 -A 2 '"qualificationResult": {' tmf645.json
grep -A 10 '"ServiceStateType": {' tmf645.json
grep -o '"/[a-zA-Z]*ServiceQualification[a-zA-Z/{}]*"' tmf645.json
```

1. Lee la descripción de `qualificationResult` y ubica las tres respuestas de esta sección: `qualified`, `alternate` y `unqualified`.
2. Mira la lista de estados de un servicio. Busca los dos primeros: `feasibilityChecked` (factibilidad revisada) y `reserved` (reservado). ¿Qué estados vienen después?
3. Mira las direcciones de la API: hay una para comprobar una dirección concreta (`checkServiceQualification`) y otra para preguntar qué servicios hay en un lugar (`queryServiceQualification`). Borra el archivo cuando termines.

**Qué observar:** la especificación separa **revisar** de **reservar**: son dos estados distintos en la vida de un servicio, como la consulta y la butaca gris del cine. También distingue entre «¿puedo dar esto aquí?» y «¿qué puedo dar aquí?», que son las dos preguntas que hace ventas. Si los nombres cambian, puede ser que el TM Forum haya publicado otra versión; el archivo 4.0.0 sigue en el mismo repositorio.

## Reservar al vender, asignar al instalar y liberar si la venta se cae

Cuando Carmen aprieta «Contratar», el OSS ya no pregunta: **aparta**. Toma los recursos que el servicio va a necesitar y los saca de la lista de disponibles, a nombre de su pedido. Esa es la **reserva** (*reservation*). Unos días después, cuando el técnico conecta la fibra en su casa, la reserva se convierte en **asignación** (*assignment*): el recurso deja de estar «guardado para Carmen» y pasa a estar «en uso por el servicio de Carmen». Si la venta se cae antes, la reserva se **libera** (*release*) y el recurso vuelve a estar disponible.

¿Por qué dos pasos y no uno? Porque entre la venta y la instalación pasan días, y en esos días pueden pasar muchas cosas: Carmen puede arrepentirse, el área de crédito puede rechazar el contrato o el técnico puede encontrar que el puerto 6 de la caja está roto y conectarla en el 7. Reservar compromete el recurso sin darlo por usado; asignar lo da por usado cuando la calle lo confirma.

### Qué se reserva para Carmen

Una venta de «Hogar 500 + Voz» reserva más que un puerto. Para Carmen, el OSS apartó:

| Recurso | Qué le tocó | Dónde vive |
|---|---|---|
| Puerto de la caja | puerto 6 de la `NAP-ACA-14` | inventario físico (capítulo 3) |
| Lugar en el puerto PON | `0/5/3` de la `OLT-NORTE-1`, ONT número 5 (`0/5/3/5`) | inventario físico y lógico |
| Número de teléfono | `(02) 555-0148` | inventario lógico (capítulo 4) |
| Perfil de velocidad | 500 de bajada y 250 de subida | catálogo de servicios (capítulo 2) |
| Equipo | una ONT de la marca A, sin número de serie todavía | bodega: el número de serie llega cuando el técnico la instala |

Las **VLAN** (*Virtual LAN*, red local virtual), los carriles separados por donde viaja cada servicio, no se reservan una por cliente: en Fibra Ejemplo son las mismas para todos (100 para Internet, 30 para voz, 50 para gestión y 40 para televisión), así que el servicio de Carmen las usa sin quitárselas a nadie. Un recurso compartido no se reserva; uno exclusivo, sí.

La ONT número 5 merece una nota. Cada equipo que cuelga de un puerto PON lleva un número dentro de ese puerto, el **ONU-ID** (*Optical Network Unit identifier*, identificador de la unidad óptica), que en GPON va de 0 a 253. A Carmen le tocó el 5 porque era el más bajo libre: un vecino que tenía el 5 se dio de baja el mes anterior y el inventario lo liberó a tiempo.

### Los estados de un recurso

Todo recurso que se puede reservar recorre una vida corta de estados, y el inventario guarda en cuál está cada uno:

- **Libre** (*available*): se puede ofrecer.
- **Reservado** (*reserved*): apartado para un pedido, con fecha de vencimiento.
- **Asignado** o **en uso** (*assigned*, *in use*): lo usa un servicio activo.
- **En cuarentena** (*quarantine*): recién liberado, pero todavía no se ofrece. Se usa sobre todo con los números de teléfono: si el `(02) 555-0148` se le diera a otro cliente al día siguiente de una baja, el nuevo dueño recibiría las llamadas del anterior.
- **Bloqueado** (*blocked*): no se puede usar por otra razón, como un puerto roto o una caja en obra.

*Diagrama: **La vida de un recurso reservable.** Cinco estados como cajas, unidos por flechas con el evento que provoca cada cambio. De «libre» a «reservado», cuando se vende; de «reservado» a «asignado», cuando el técnico confirma la instalación; de «reservado» de vuelta a «libre», cuando la venta se cancela o la reserva vence. De «asignado» a «en cuarentena», con la baja del servicio, y de «en cuarentena» a «libre», cuando pasa el plazo. Abajo, aparte, «bloqueado», al que se llega desde cualquier estado por daño u obra. Las flechas que devuelven recursos están en verde: son las que más se olvidan.* ([ver el diagrama](https://aaramirez.github.io/oss/05-factibilidad-y-asignacion.html#05-diagrama-2))

### Liberar a tiempo

Liberar parece lo más fácil de los tres pasos, y es el que más falla. Una venta puede caerse por muchas puertas: el cliente no contesta para agendar, el área de crédito la rechaza, se cancela por teléfono, el técnico encuentra que la casa está deshabitada. Cada una de esas puertas tiene que terminar en el mismo lugar: **una orden de liberación al inventario**. Si una sola puerta se olvida de hacerlo, el puerto queda reservado para nadie. La última sección del capítulo trata esos puertos.

En la industria, este trabajo tiene sus propios contratos. La API **TMF685** (*Resource Pool Management*, gestión de grupos de recursos) del TM Forum define cómo pedir una reserva sobre un grupo de recursos, como los puertos de una caja o un bloque de números, y cómo consultarla y cancelarla; la **TMF716** (*Resource Reservation*, reserva de recursos) la refina en versiones más nuevas, y la **TMF652** (*Resource Ordering*, órdenes de recursos) pide la asignación cuando el servicio se construye. Lo importante no es el número de cada una, sino que reservar, asignar y liberar son tres operaciones separadas, cada una con su pedido y su respuesta.

## Reglas de asignación: el primer libre, el más cercano o el más balanceado

Cuando hay más de un recurso posible, alguien tiene que elegir. Las **reglas de asignación** (*assignment rules*) son esa decisión escrita, para que no dependa del vendedor ni del día. Hay tres familias, y casi todos los operadores las combinan.

**El primer libre** (*first available*). Se toma el recurso libre con el número más bajo: el puerto 6 si del 1 al 5 están ocupados, el ONU-ID 5 si es el más bajo libre. Es simple, predecible y deja los recursos ordenados: los ocupados juntos al principio y los libres juntos al final. Su defecto es que no mira nada más.

**El más cercano** (*nearest*). Entre varias cajas posibles, se elige la que queda más cerca de la casa por recorrido real. Ahorra cable, horas de técnico y pérdida de luz. En Las Acacias casi siempre hay una sola caja posible, la de la manzana, pero en un edificio con dos cajas por piso o en una calle entre dos barrios la regla decide.

**El más balanceado** (*load balanced*). Entre varias opciones que sirven igual, se elige la que tiene más holgura: el puerto PON menos cargado, el splitter con más salidas libres, la tarjeta de la OLT con menos clientes. Reparte el tráfico y deja margen para crecer, a costa de que los recursos queden salpicados.

*Diagrama: **Tres reglas, tres elecciones distintas.** Tres columnas con el mismo caso: un edificio nuevo al lado de Las Acacias con tres cajas posibles. La `NAP-EDI-01` está a 150 m y su puerto PON va al 60 %; la `NAP-EDI-02`, a 40 m y al 72 %; la `NAP-EDI-03`, a 110 m y al 35 %. La regla del primer libre elige la primera de la lista, la 01; la del más cercano, la 02; la del más balanceado, la 03. Debajo de cada columna, lo que gana y lo que arriesga: orden, cable o margen de tráfico.* ([ver el diagrama](https://aaramirez.github.io/oss/05-factibilidad-y-asignacion.html#05-diagrama-3))

Los operadores suelen encadenarlas: primero filtran por distancia (solo cajas a menos de 250 metros), luego por capacidad (solo puertos PON con lugar y con holgura para el plan pedido), y al final, entre los que quedan, toman el primer libre. El orden de los filtros es una decisión del negocio, y vive en el OSS como una regla escrita, no en la cabeza de cada vendedor.

Las mismas tres familias valen para los recursos lógicos. Una dirección IP se toma del primer libre de un **pool** (grupo de direcciones) del **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha), el equipo que conecta a cada cliente con Internet; un número de teléfono, del primer libre de un bloque que ya pasó la cuarentena; y entre dos pools, el más balanceado.

## Dos vendedores y el mismo puerto: la concurrencia

Volvamos al miércoles por la noche. La web de Carmen y la tienda de Andrés hicieron lo mismo con dos segundos de diferencia: preguntaron cuál era el primer puerto libre de la `NAP-ACA-14` y recibieron la misma respuesta, el 6. Si cada uno hubiera escrito después, al terminar de llenar el contrato, «el puerto 6 es mío», el inventario habría guardado la última escritura y borrado la primera sin avisar. Las dos órdenes habrían salido con el puerto 6, y uno de los dos técnicos lo habría encontrado ocupado.

Ese problema tiene nombre: **condición de carrera** (*race condition*). Ocurre cuando dos procesos leen el mismo dato, deciden algo con lo que leyeron y escriben, y el resultado depende de quién llega primero. Cada proceso hizo bien su parte; el error está en el hueco entre leer y escribir. A la posibilidad de que varios procesos trabajen sobre los mismos datos al mismo tiempo se la llama **concurrencia** (*concurrency*).

El hueco se cierra de dos maneras, y las dos están en todos los sistemas de inventario serios:

- **Bloqueo** (*lock*), también llamado bloqueo pesimista. Quien va a reservar «toma la llave» de la caja: mientras la tiene, nadie más puede reservar en ella. El segundo vendedor espera una fracción de segundo y, cuando le toca, lee la caja ya actualizada y recibe el puerto 7. Es seguro y simple; su costo es que en las cajas muy pedidas se forma una fila.
- **Escritura condicional** (*conditional update*), también llamada control optimista. No se bloquea nada; cada uno escribe «el puerto 6 es mío **solo si todavía está libre**». La base de datos hace la comprobación y la escritura en un solo movimiento que no se puede partir, una operación **atómica** (*atomic*). El primero gana; al segundo la base le contesta «no cambió nada», y el sistema vuelve a buscar y toma el 7.

*Diagrama: **Dos ventas y el mismo puerto, con y sin cuidado.** Dos franjas, cada una con tres participantes: la venta web de Carmen, la venta de Andrés en la tienda y el inventario; el tiempo corre hacia abajo. Arriba, sin cuidado: ① y ② las dos ventas preguntan por el primer puerto libre, ③ y ④ las dos reciben «el 6», ⑤ y ⑥ las dos escriben «el 6 es mío» y el inventario se queda con la última escritura, sin avisar a nadie. Abajo, con escritura condicional: las mismas lecturas, pero cada venta escribe «el 6, si sigue libre» (⑤ y ⑥). La de Carmen llega primero y gana (⑦); Andrés recibe «no cambió nada» (⑧), busca otra vez (⑨) y se queda con el 7 (⑩). Al pie de cada franja, el resultado.* ([ver el diagrama](https://aaramirez.github.io/oss/05-factibilidad-y-asignacion.html#05-diagrama-4))

Dos ventas sobre la misma caja en el mismo segundo parecen raras, pero el día en que abre la venta en un barrio nuevo, con todos los canales trabajando a la vez, pasan muchas veces. Y cada choque que el sistema no detecta se descubre en la calle, con un técnico y un cliente esperando.

Míralo pasar en cámara lenta, y fíjate en lo que cambia cuando la caja tiene un solo puerto libre.

> **Laboratorio interactivo: Dos ventas, un puerto**
>
> Elige si el inventario reserva sin cuidado, con bloqueo o con escritura condicional, cuántos puertos libres quedan en la caja y cuántos milisegundos separan a las dos ventas. Aprieta «Vender» y mira, paso a paso, qué lee y qué escribe cada una y con qué puerto queda cada orden. Después simula mil pares de ventas y cuenta los choques.
>
> Cada venta tarda 300 ms entre leer el primer puerto libre y escribir su reserva. Los números son de ejemplo; en un sistema real el hueco dura menos, pero las ventas son miles.
>
> Se usa en la página: https://aaramirez.github.io/oss/05-factibilidad-y-asignacion.html#05-lab-2

### Práctica (en la terminal): Provoca una condición de carrera en tu computadora

Vas a simular dos ventas al mismo tiempo sobre una caja de 16 puertos, con una base de datos pequeña que viene incluida en **Python**, el lenguaje de programación. Primero sin cuidado y después con una escritura condicional. Todo ocurre en un archivo de tu carpeta actual. Guarda el programa como `reservas.py`.

```
import sqlite3, threading, time

def preparar():
    db = sqlite3.connect("caja.db")
    db.execute("DROP TABLE IF EXISTS puerto")
    db.execute("CREATE TABLE puerto (n INTEGER PRIMARY KEY, estado TEXT, orden TEXT)")
    for n in range(1, 17):
        db.execute("INSERT INTO puerto VALUES (?, ?, NULL)", (n, "ocupado" if n <= 5 else "libre"))
    db.commit(); db.close()

def vender_sin_cuidado(orden):
    db = sqlite3.connect("caja.db", timeout=5)
    n = db.execute("SELECT MIN(n) FROM puerto WHERE estado = 'libre'").fetchone()[0]
    time.sleep(0.2)  # el vendedor tarda en confirmar
    db.execute("UPDATE puerto SET estado = 'reservado', orden = ? WHERE n = ?", (orden, n))
    db.commit(); db.close()
    print(orden, "cree que tiene el puerto", n)

def vender_con_cuidado(orden):
    db = sqlite3.connect("caja.db", timeout=5)
    while True:
        n = db.execute("SELECT MIN(n) FROM puerto WHERE estado = 'libre'").fetchone()[0]
        time.sleep(0.2)
        cambio = db.execute("UPDATE puerto SET estado = 'reservado', orden = ? WHERE n = ? AND estado = 'libre'", (orden, n))
        db.commit()
        if cambio.rowcount == 1:
            print(orden, "se queda con el puerto", n); break
        print(orden, ": el puerto", n, "ya no estaba libre, prueba otra vez")
    db.close()

for vender in (vender_sin_cuidado, vender_con_cuidado):
    preparar()
    print("==", vender.__name__)
    hilos = [threading.Thread(target=vender, args=(o,)) for o in ("OS-77120", "OS-77121")]
    for h in hilos: h.start()
    for h in hilos: h.join()
    db = sqlite3.connect("caja.db")
    print("En la base:", db.execute("SELECT n, orden FROM puerto WHERE estado = 'reservado'").fetchall())
    db.close()
```

```
# Windows (PowerShell)
python reservas.py
Remove-Item caja.db

# macOS y Linux
python3 reservas.py
rm caja.db
```

1. Mira la primera parte de la salida: las dos órdenes dicen tener el puerto 6. Lee la línea «En la base»: ¿cuál de las dos quedó registrada?
2. Mira la segunda parte: una orden gana el 6 y la otra recibe el aviso de que ya no estaba libre, vuelve a buscar y se queda con el 7.
3. Compara las dos funciones: la única diferencia está en la condición `AND estado = 'libre'` y en mirar `rowcount`, cuántas filas cambió la escritura.

**Qué observar:** sin cuidado, las dos ventas creen haber reservado, pero la base solo guarda la última escritura: la reserva de `OS-77120` desapareció sin un error. Ese es el peligro de la condición de carrera: no avisa. Con la escritura condicional, la base hace la comprobación y el cambio en un solo paso, y la segunda venta se entera a tiempo. El retraso de 0,2 segundos exagera el hueco para que lo veas siempre; en un sistema real dura milisegundos y el choque aparece solo de vez en cuando, que es lo que lo hace difícil de encontrar.

## Reservas vencidas y puertos fantasma

Una reserva sin fecha de vencimiento es una promesa que nadie va a cobrar. Por eso toda reserva nace con un **plazo** (*expiry*): Fibra Ejemplo usa 15 días, que alcanzan para agendar e instalar casi todas las ventas. Cuando el plazo se cumple y la instalación no llegó, la reserva **vence** y el recurso vuelve a estar libre.

Elegir el plazo es un equilibrio entre dos errores:

- **Plazo corto**: los puertos vuelven pronto a la venta, pero una instalación que se atrasó por lluvia, por un permiso del condominio o porque el cliente cambió la cita puede encontrarse con que su puerto ya se lo dieron a otro.
- **Plazo largo**: las ventas lentas están protegidas, pero cada venta que se cayó sin aviso deja un puerto guardado durante semanas, y en una caja de 16 puertos tres reservas muertas son casi un 20 % de la capacidad.

La salida habitual es un plazo razonable con **renovación** (*renewal*) automática mientras la orden esté viva: si la instalación tiene cita, la reserva se extiende hasta la cita. Así vence solo lo que de verdad quedó abandonado.

### Puertos fantasma

Lo peor no es la reserva vencida, que el sistema libera sola. Lo peor es el **puerto fantasma** (*ghost port*): un recurso que el inventario muestra en un estado y la calle en otro. Hay dos tipos, y son espejo uno del otro:

- **Ocupado en el sistema, libre en la calle.** Una reserva sin vencimiento de una venta caída, una baja que nunca liberó el puerto, un cambio de puerto del técnico que no volvió al sistema. El efecto es comercial: la factibilidad dice «caja llena» y se pierde una venta donde había lugar.
- **Libre en el sistema, ocupado en la calle.** Una instalación que se hizo sin registrar, o un técnico que conectó en el puerto 7 y dejó anotado el 6. El efecto es operativo: el sistema reserva un puerto que ya tiene una acometida, y el técnico siguiente llega a una caja donde su puerto está usado.

Los dos se combaten con lo mismo: cerrar cada camino que puede dejar un recurso mal contado, y **auditar** (*audit*) cada cierto tiempo lo que dice el inventario contra lo que dice la red. La OLT sabe qué ONT tiene conectadas en cada puerto PON y con qué número de serie; si el inventario dice otra cosa, uno de los dos miente. Esa conciliación es tema del capítulo 3, y la fuerza de campo, que es la que ve la caja con sus propios ojos, la del capítulo 9.

> **Laboratorio interactivo: Reservas que vencen**
>
> Mueve el plazo de las reservas, el porcentaje de ventas que se caen sin aviso y cuánto tarda en promedio una instalación. Enciende o apaga la liberación automática al vencer y la renovación con cita. Mira, a lo largo de 90 días, cuántos puertos quedan bloqueados sin cliente, cuántas ventas se pierden por «caja llena» y cuántas instalaciones llegan tarde a su propio puerto.
>
> Modelo simplificado: los 64 puertos de las cajas de las manzanas 13 a 16, con 26 en uso el día 0. Cada corrida sortea las ventas de nuevo.
>
> Se usa en la página: https://aaramirez.github.io/oss/05-factibilidad-y-asignacion.html#05-lab-3

> **Un caso real.** Un operador FTTH de la región revisó por qué sus vendedores rechazaban tantas ventas «por falta de puertos» en barrios donde la red se había construido con holgura. La auditoría encontró que una parte importante de los puertos ocupados del sistema no tenía ninguna ONT conectada en la OLT. Las causas eran tres: reservas sin vencimiento de ventas que nunca se instalaron, bajas que desactivaban el servicio pero no liberaban el puerto, y cambios de puerto hechos en la calle que nunca se registraron. La corrección tuvo dos partes: una limpieza única, caja por caja, cruzando el inventario con lo que veía cada OLT, y tres reglas permanentes: toda reserva con plazo, toda baja con su orden de liberación y todo cierre de instalación con el puerto confirmado por el técnico. Las ventas rechazadas en esos barrios bajaron en pocas semanas, sin tender un metro de fibra.

## Cuándo ampliar: las tendencias de uso salen del NMS y la decisión de ampliar se registra aquí

Llega un día en que la respuesta correcta es «no hay lugar». La caja tiene sus 16 puertos en uso o el puerto PON está tan cargado que no se puede vender otro plan de 1.000 megas. Ese día la factibilidad dice la verdad, pero el negocio necesita saberlo **antes**, con tiempo para construir.

El trabajo se reparte entre dos sistemas:

- **El NMS** (*Network Management System*, sistema de gestión de red) mide. Sabe cuánto tráfico pasa por cada puerto PON en la hora de más uso, cómo creció en los últimos meses y cuándo, al ritmo actual, cruzará un umbral. Las tendencias, los umbrales y los gráficos son tema del curso [NMS: la gestión de red](https://aaramirez.github.io/nms/temario.html).
- **El OSS** cuenta y decide. Sabe cuántos puertos quedan libres en cada caja, cuántas reservas hay en curso y cuántas ventas se rechazaron por falta de lugar. Y es donde se **registra la decisión** de ampliar: un proyecto de ampliación con sus recursos nuevos en estado **planificado** (*planned*).

Las reglas para disparar la decisión suelen ser simples y combinan las dos miradas. Por ejemplo: una caja con más del 80 % de sus puertos en uso o reservados, un puerto PON con más del 70 % de uso en la hora pico durante cuatro semanas, o más de cinco ventas rechazadas en una zona en un mes. Cada regla dispara una revisión; la ampliación misma (dividir un puerto PON en dos, agregar un splitter, poner una caja nueva) la diseña el área de ingeniería con las herramientas del curso GPON.

El estado «planificado» cambia la respuesta de la factibilidad. Una caja que todavía no existe pero tiene fecha de construcción permite responder **alternativa** en lugar de **no calificado**: «se puede, a partir del 15 de marzo». El vendedor no pierde al cliente; le ofrece una fecha. Y si la obra se atrasa, el OSS sabe exactamente a qué pedidos avisar.

*Diagrama: **De la tendencia a la caja nueva.** Cinco participantes: el NMS, el OSS (inventario y factibilidad), el área de ingeniería, la cuadrilla de obra y ventas; el tiempo corre hacia abajo. ① El NMS avisa que un puerto PON pasó el 70 % de uso en la hora pico durante cuatro semanas. ② El OSS suma sus datos: puertos libres, reservas y ventas rechazadas en la zona, y abre una revisión. ③ Ingeniería diseña la ampliación y ④ el OSS registra los recursos nuevos como «planificados», con fecha. ⑤ Desde ese momento, la factibilidad responde «alternativa, desde tal fecha». ⑥ Cuando la obra termina, la cuadrilla confirma lo construido y ⑦ el OSS pasa los recursos a «libres»: ventas ya puede ofrecerlos sin condición.* ([ver el diagrama](https://aaramirez.github.io/oss/05-factibilidad-y-asignacion.html#05-diagrama-5))

> **En la práctica.** Si trabajas en ventas o en atención, la frase que más vale es el **motivo** de una respuesta de factibilidad. «No hay cobertura» cierra la conversación; «la caja de su manzana está llena y hay una ampliación prevista para marzo» la mantiene abierta, y deja al cliente en una lista para avisarle. Si un vendedor ve que una casa «sin puertos» tiene vecinos que se dieron de baja hace meses, vale la pena reportarlo: puede ser un puerto fantasma. Y si trabajas en planificación, las ventas rechazadas por zona son un indicador tan importante como el tráfico: el NMS te dice dónde se llena la red, pero solo el OSS te dice dónde se está perdiendo dinero por no tener lugar.

A Carmen le tocó el puerto 6 de la `NAP-ACA-14`, el ONU-ID 5 del puerto `0/5/3` y el número `(02) 555-0148`, todo reservado a nombre de su pedido por 15 días. Andrés, en la tienda, se quedó con el puerto 7 para su vecino, y ninguno de los dos supo que estuvieron a un segundo de chocar. Lo que te llevas de este capítulo: **reservar, asignar y liberar a tiempo; un puerto mal contado es una venta perdida o una instalación fallida.**

### Pruébate

- **¿Qué diferencia hay entre cobertura y factibilidad?**
  Respuesta: La cobertura es el mapa general de las zonas donde hay red; la factibilidad es la respuesta para una dirección concreta y un servicio concreto: si hay una caja al alcance con un puerto libre y si la cadena hacia la central tiene lugar y capacidad.
- **¿Cuáles son las tres respuestas posibles de una consulta de factibilidad y qué debe traer siempre cada una?**
  Respuesta: Calificado (se puede tal como se pidió), alternativa (no lo pedido, pero sí otra cosa o con una obra) y no calificado (no se puede). Las tres traen el motivo.
- **¿Por qué se reserva al vender y se asigna al instalar, en lugar de asignar de una vez?**
  Respuesta: Porque entre la venta y la instalación pasan días: la venta se puede caer o el técnico puede usar otro puerto. La reserva compromete el recurso sin darlo por usado; la asignación lo da por usado cuando la calle lo confirma.
- **Las VLAN 100 y 30 de Carmen, ¿se reservan para ella?**
  Respuesta: No. Son compartidas por todos los clientes de Fibra Ejemplo: el servicio las usa sin quitárselas a nadie. Solo se reservan los recursos exclusivos, como el puerto de la caja, el ONU-ID o el número de teléfono.
- **¿Qué es una condición de carrera y cómo la evita una escritura condicional?**
  Respuesta: Dos procesos leen el mismo dato, deciden con lo que leyeron y escriben, y el resultado depende de quién llega primero. La escritura condicional dice «el puerto es mío solo si sigue libre» y la base comprueba y escribe en un solo paso atómico: el segundo recibe «no cambió nada» y busca otro.
- **Nombra los dos tipos de puerto fantasma y su efecto.**
  Respuesta: Ocupado en el sistema y libre en la calle, que hace perder ventas; y libre en el sistema y ocupado en la calle, que hace fallar instalaciones.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la geocodificación y por qué en muchos barrios de América Latina es difícil convertir una dirección en un punto del mapa?
   Pista: busca «geocodificación direcciones informales» y «what3words» o «plus codes».
2. ¿Qué es GeoJSON y cómo se guarda en ese formato un polígono de cobertura?
   Pista: busca «GeoJSON Polygon [RFC 7946](https://www.rfc-editor.org/rfc/rfc7946)».
3. ¿Qué es un interbloqueo (*deadlock*) entre dos procesos que se bloquean y cómo lo detecta una base de datos?
   Pista: busca «deadlock detection database».
4. ¿Qué significa que una base de datos ofrezca transacciones con aislamiento «serializable» y qué costo tiene?
   Pista: busca «niveles de aislamiento de transacciones SQL».
5. ¿Cómo reparte un puerto GPON su capacidad de subida entre las casas, y qué es la asignación dinámica de ancho de banda?
   Pista: busca «GPON DBA T-CONT».

### Para saber más

- [OSS: del pedido al servicio funcionando, capítulo 36 de Cómo funciona un telco](https://aaramirez.github.io/telco/36-oss.html) · lectura
- [La planta en el mapa: GIS e inventario de red, capítulo 37 de Cómo funciona un telco](https://aaramirez.github.io/telco/37-la-planta-en-el-mapa.html) · lectura
- [TMF645 Service Qualification: especificación en GitHub (TM Forum, inglés)](https://github.com/tmforum-apis/TMF645_ServiceQualification) · norma
- [TMF685 Resource Pool Management: especificación en GitHub (TM Forum, inglés)](https://github.com/tmforum-apis/TMF685_ResourcePool) · norma
- [Optimistic concurrency control (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Optimistic_concurrency_control) · lectura
