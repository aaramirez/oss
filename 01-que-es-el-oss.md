---
titulo: "Del pedido al servicio funcionando: qué es el OSS"
curso: "OSS: los sistemas que operan la red"
posicion: "Capítulo 01 de 12"
url: https://aaramirez.github.io/oss/01-que-es-el-oss.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Del pedido al servicio funcionando: qué es el OSS

*Entre el botón «Contratar» y la luz verde de la ONT trabajan una docena de sistemas que nadie ve. Este capítulo los presenta uno por uno, separa lo que es del OSS de lo que es del BSS y del NMS, y sigue un alta de punta a punta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/oss/01-que-es-el-oss.html.

Un miércoles a las ocho de la noche, Carmen Díaz entra a la página de Fibra Ejemplo desde el sofá de su casa, escribe su dirección, elige el plan «Hogar 500 + Voz» y aprieta «Contratar». La página le contesta en dos segundos: «¡Listo! Te visitaremos el viernes entre las 9 y las 12». El viernes a las 10:40 un técnico conecta una cajita blanca en la sala, la luz se pone verde y, a las 11:05, Carmen ya navega a 500 megas y tiene tono en el teléfono.

Para Carmen pasaron dos cosas: un clic y una visita. Para Fibra Ejemplo pasaron decenas. Alguien tuvo que saber si en esa cuadra había una caja con un puerto libre, guardar ese puerto para que nadie más lo vendiera, decidir qué cuadrilla iba y a qué hora, configurar tres equipos de la red en el orden correcto, comprobar que el servicio funcionaba y avisarle al área que cobra que ya podía empezar a facturar. Ninguna de esas tareas la hizo una persona con una planilla: la hicieron sistemas que conversan entre sí.

Esos sistemas se llaman **OSS** (*Operations Support Systems*, sistemas de soporte a la operación): los programas que saben qué hay en la red, la configuran y mandan a las personas que trabajan en la calle. Este curso los recorre uno por uno siguiendo el pedido de Carmen, y este primer capítulo dibuja el mapa: qué hace el OSS, qué no hace, con quién se reparte el trabajo y por dónde pasa un alta de punta a punta.

## La analogía de la mudanza

> **Imagínalo así.** Piensa en una empresa de mudanzas. Antes de aceptar un trabajo, alguien mira qué camiones y cuántas cajas hay disponibles ese día, y si el camión grande entra por la calle del destino. Al aceptar, se aparta un camión y un equipo de cargadores para esa fecha, para no prometérselos a otro cliente. El día de la mudanza, cada persona recibe su lista de tareas en orden: primero embalar, después cargar, al final armar los muebles. Y si un mueble se rompe en el camino, alguien tiene que enterarse rápido, decidir qué hacer y anotar lo que pasó.

Cada pieza de la analogía tiene su sistema en un operador:

- **Saber qué camiones y cajas hay** es el **inventario** (*inventory*): el registro de cada equipo, puerto, fibra, **dirección IP** (*Internet Protocol address*, la dirección que identifica a un equipo en la red) y número de teléfono de la red, y de qué cliente usa cada cosa.
- **Ver si el camión entra en la calle** es la **factibilidad** (*feasibility*): responder, para una dirección concreta, si se puede instalar el servicio.
- **Apartar el camión para una fecha** es la **reserva de recursos** (*resource reservation*): sacar un puerto de los disponibles para que dos vendedores no se lo prometan a dos clientes.
- **La lista de tareas en orden** es la **orden de servicio** (*service order*) y su **orquestación** (*orchestration*): partir el pedido en pasos, ejecutarlos en la secuencia correcta y deshacerlos si uno falla.
- **El equipo de cargadores** es la **fuerza de trabajo en campo** (*field workforce*): las cuadrillas de técnicos, con su agenda y sus rutas.
- **Enterarse de lo que se rompe y anotarlo** es la **gestión de servicio** (*service management*): saber qué clientes quedan afectados cuando algo falla y si se cumple lo prometido.

La analogía tiene un límite que conviene decir desde ya. En una mudanza, el camión vuelve vacío y se olvida del cliente. En un operador, el servicio queda funcionando durante años, y el OSS tiene que **recordar cómo quedó**: qué puerto, qué equipo, qué configuración. Esa memoria es lo que permite, meses después, cambiar el plan, atender una falla o desconectar al cliente cuando se va.

## El mapa en una página

Si leíste la parte «Los sistemas del negocio» de «Cómo funciona un telco», ya tienes el mapa. El [capítulo 33](https://aaramirez.github.io/telco/33-oss-y-bss.html) separa las dos familias de sistemas: los del negocio, que se ocupan del cliente y del dinero, y los de operación, que se ocupan de la red. El [capítulo 36](https://aaramirez.github.io/telco/36-oss.html) recorre el OSS en el orden en que actúa sobre un cliente nuevo; el [37](https://aaramirez.github.io/telco/37-la-planta-en-el-mapa.html) muestra cómo se dibuja la planta de fibra en un mapa, y el [38](https://aaramirez.github.io/telco/38-el-orquestador.html) presenta al orquestador, el traductor entre lo que se vendió y lo que la red tiene que hacer. Allí cada pieza ocupa unas páginas; aquí ocupa un capítulo entero.

Este curso parte de ese mapa y lo abre en cuatro partes. La primera, en la que estás, pone el marco: qué es el OSS y las tres capas que ordenan todo (producto, servicio y recurso). La segunda trata de **saber qué hay**: el inventario físico, el inventario lógico y la factibilidad. La tercera, de **hacerlo funcionar**: la orden de servicio, la orquestación, la activación de los equipos y la cuadrilla en la casa. La cuarta, de **mantenerlo vivo**: ver la red con los ojos del cliente, acompañar los cambios del servicio y el camino hacia una red que se corrige sola.

*Diagrama: **Dónde estamos.** Cuatro franjas, de arriba hacia abajo. Arriba, el BSS (naranja), con el canal de venta, el CRM, el catálogo de productos y la facturación. En el medio, el OSS (violeta), el tema de este curso, con sus seis piezas: catálogo de servicios, inventario, gestor de órdenes, orquestador, activación y fuerza de campo. A la derecha del OSS, el NMS (verde), que vigila alarmas y rendimiento. Abajo, la red (azul): los equipos que el OSS configura en un alta, que este capítulo presenta más adelante (la OLT, el BNG con su RADIUS, el ACS y la ONT en la casa, unida por fibra). Las flechas violetas son las que este curso explica: el pedido que baja del BSS, las órdenes que el OSS manda a la red y la confirmación que sube.* ([ver el diagrama](https://aaramirez.github.io/oss/01-que-es-el-oss.html#01-diagrama-1))

## BSS, OSS y NMS

En casi cualquier operador conviven tres familias de sistemas. Saber cuál hace qué ahorra muchas discusiones, porque el mismo dato aparece en las tres y cada una lo mira desde otro lado.

**El BSS** (*Business Support Systems*, sistemas de soporte al negocio) se ocupa del **cliente y del dinero**. Ahí viven el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente), la ficha de Carmen con su teléfono y su historia; el **catálogo de productos** (*product catalog*), los planes con sus precios y promociones; el **pedido comercial** (*product order*), lo que Carmen compró; la **facturación** (*billing*) y la **cobranza** (*collections*). El BSS sabe que Carmen compró «Hogar 500 + Voz» a tal precio, pero no sabe en qué puerto de qué equipo está conectada. Todo eso se estudia a fondo en el curso [BSS: los sistemas del negocio del operador](https://aaramirez.github.io/bss/temario.html).

**El OSS** se ocupa del **servicio y de los recursos de la red** que lo hacen posible. Sabe que el Internet de Carmen sale por el puerto 3 de la tarjeta 5 de una **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central que atiende a todas las casas de una zona; que ese es un puerto **PON** (*Passive Optical Network*, red óptica pasiva), del que cuelgan por fibra decenas de casas; que la **ONT** (*Optical Network Terminal*, terminal de red óptica) de Carmen, el equipo donde termina la fibra en su casa, tiene tal número de serie; que su tráfico va por la **VLAN** (*Virtual LAN*, red local virtual) 100, un carril separado dentro de la red, y que su teléfono tiene tal número. Convierte el pedido comercial en trabajo técnico, lo ejecuta y guarda cómo quedó. Es el tema de este curso.

**El NMS** (*Network Management System*, sistema de gestión de red) se ocupa de la **salud de los equipos**: recibe sus **alarmas** (*alarms*), los avisos de que algo anda mal, y mide su **rendimiento** (*performance*), cuánto tráfico pasa, cuánta luz llega, cuántos errores hay. El NMS sabe que un puerto PON perdió la señal a las 3:12, pero no sabe, por sí solo, que de ese puerto cuelgan Carmen y unos veinticinco vecinos más. Lo estudia a fondo el curso [NMS: la gestión de red](https://aaramirez.github.io/nms/temario.html).

Una forma rápida de distinguirlos es mirar de qué habla cada uno:

| Pregunta | Quién la responde | Por qué |
|---|---|---|
| ¿Cuánto paga Carmen y cuándo vence su factura? | BSS | Es dinero y contrato |
| ¿Hay un puerto libre cerca de su casa? | OSS | Es un recurso de la red |
| ¿Qué técnico va el viernes y a qué hora? | OSS | Es trabajo de campo dentro de la orden |
| ¿En qué puerto, con qué VLAN y con qué IP quedó? | OSS | Es el inventario del servicio |
| ¿Por qué el puerto PON de Carmen da alarma de pérdida de señal? | NMS | Es la salud de un equipo |
| ¿A qué clientes empresa afecta esa alarma y qué se les prometió? | OSS, con datos del NMS | Es el servicio visto por el cliente |
| ¿Puede Carmen subir su plan a 1.000 megas? | BSS pregunta, OSS responde | El producto es del BSS; si la red puede darlo, lo dice el OSS |

Las fronteras no siempre son nítidas, y cada operador las dibuja un poco distinto. Muchos productos del mercado mezclan funciones: hay plataformas para proveedores de Internet pequeños que juntan en una sola pantalla el CRM, la facturación, un inventario sencillo y la activación. Lo que no cambia es la regla de fondo: **cada dato tiene un solo dueño**, al que los demás le preguntan. El precio es del BSS; el puerto, del OSS; la alarma, del NMS. A ese dueño se le llama **fuente de verdad** (*source of truth*), y el capítulo 4 vuelve sobre él.

Pruébalo con veinte tareas reales de un operador. Algunas son fáciles; otras tienen un pie en dos sistemas, y la explicación dice por qué quedan de un lado.

> **Laboratorio interactivo: ¿OSS, BSS o NMS?**
>
> Lee cada tarea y elige qué sistema la hace. Después de cada respuesta verás por qué, y qué le pide ese sistema a los otros dos. Al final, mira cuántas tareas cayeron en cada familia: el OSS es el que más tiene, porque es el que hace el trabajo intermedio.
>
> Tarea 1 de 20
>
> Se usa en la página: https://aaramirez.github.io/oss/01-que-es-el-oss.html#01-lab-2

## Cumplimiento y aseguramiento

El trabajo del OSS se divide en dos grandes momentos, con nombres que vienen del mapa de procesos de la industria.

**Cumplimiento** (*fulfillment*) es todo lo que pasa desde que el cliente compra hasta que el servicio funciona: factibilidad, reserva, orden, instalación, activación y confirmación. Es el camino del pedido de Carmen, del miércoles a las ocho de la noche al viernes a las 11:05. También es cumplimiento cada cambio posterior: subir de plan, mudarse, agregar una línea, darse de baja. Toda vez que el servicio tiene que quedar distinto de como estaba, hay una orden de cumplimiento.

**Aseguramiento** (*assurance*) es todo lo que pasa después, para que el servicio siga funcionando y cumpla lo prometido: detectar que algo falló, saber a qué clientes afecta, avisar, reparar y medir la calidad. Aquí el OSS trabaja de la mano del NMS. El NMS ve al equipo («el puerto 0/5/3 perdió la señal»); el OSS traduce eso al lenguaje del cliente («se cayó el Internet de 25 clientes residenciales y de una farmacia con un acuerdo de atención en cuatro horas»).

El tercer momento de la operación diaria, la **facturación** (*billing*), es del BSS. Pero depende de los otros dos: se empieza a cobrar cuando el cumplimiento confirma que el servicio está activo, y se descuenta o se compensa cuando el aseguramiento registra que estuvo caído.

*Diagrama: **Cumplimiento y aseguramiento en la vida de un servicio.** La línea de tiempo corre de izquierda a derecha. A la izquierda, en violeta, el cumplimiento: del pedido a la activación, en horas o días, con sus pasos en orden. En el medio, una bandera verde marca el momento en que el servicio queda activo y el BSS empieza a cobrar. A la derecha, el aseguramiento, que dura años: un lazo que se repite de detectar, ubicar el impacto, reparar y verificar. Encima del aseguramiento, más órdenes de cumplimiento que aparecen de vez en cuando (cambio de plan, mudanza, baja), porque el servicio cambia durante su vida.* ([ver el diagrama](https://aaramirez.github.io/oss/01-que-es-el-oss.html#01-diagrama-3))

Cada momento tiene sus números, y las áreas los miran con atención. En el cumplimiento importan el **tiempo de instalación** (cuántos días pasan entre la venta y el servicio activo), el porcentaje de **instalaciones al primer intento** (*first-time right*) y cuántas órdenes se traban por el camino y necesitan que una persona las rescate. En el aseguramiento importan cuántas fallas hay, cuánto tarda en volver el servicio y cuántas veces se cumplió lo prometido a los clientes empresa. Los capítulos 6, 9 y 10 vuelven sobre cada uno.

## Las piezas del OSS

Dentro del OSS hay varias piezas, cada una con un trabajo preciso. En un operador grande cada pieza puede ser un producto distinto; en uno pequeño, varias viven en el mismo sistema. Conviene conocerlas por separado porque, aunque se junten, el trabajo es el mismo.

**El catálogo de servicios** (*service catalog*) es el recetario técnico. Para cada producto que vende el BSS dice qué servicios hacen falta y qué recursos usa cada servicio: «Hogar 500 + Voz» necesita un servicio de Internet y uno de telefonía; el de Internet necesita un acceso óptico, un perfil de velocidad y una sesión de banda ancha. El capítulo 2 lo abre completo.

**El inventario** (*inventory*) es la memoria. Tiene tres partes: el **inventario físico** (*physical inventory*), lo que se puede tocar, como centrales, racks, equipos, tarjetas, puertos, cajas y equipos de cliente (capítulo 3); el **inventario lógico** (*logical inventory*), lo que se configura, como VLAN, direcciones IP, perfiles y números de teléfono (capítulo 4), y el **inventario de servicios** (*service inventory*), que amarra cada servicio de cada cliente con los recursos que usa.

**El gestor de órdenes** (*service order management*) recibe el pedido del BSS, lo parte en tareas con dependencias («no se puede activar la ONT antes de instalarla»), sigue en qué paso está cada una y avisa al BSS de cada **hito** (*milestone*), como «agendado», «instalado» o «activo». Cuando una orden se traba, la manda a una bandeja para que una persona la resuelva. Lo trata el capítulo 6.

**El orquestador** (*orchestrator*) es el director que ejecuta el plan: llama a cada sistema en orden, reintenta lo que falla por un problema pasajero y, si un paso falla de verdad, deshace los anteriores para no dejar el servicio a medias. El capítulo 7 lo estudia a fondo.

**La activación** (*activation*) es la pieza que finalmente le habla a los equipos. Recibe una orden genérica («dar de alta la ONT con tal serie en tal puerto, con el perfil de 500 megas») y la traduce a los comandos de cada fabricante. Sus destinos en un alta de fibra son tres: la OLT, donde se da de alta la ONT; el **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios), que autoriza la conexión del cliente ante el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha); y el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración), que configura a distancia el equipo de la casa. El capítulo 8 la abre.

**La fuerza de trabajo en campo** (*workforce management*) agenda la visita con el cliente, elige la cuadrilla, arma las rutas y recibe de vuelta lo que el técnico hizo: el número de serie del equipo instalado, la luz medida, el puerto usado y las fotos. Es el capítulo 9.

Y una pieza más, que trabaja después del alta: **la gestión de servicio** (*service management*), que une las alarmas del NMS con el inventario de servicios para responder a quién afecta una falla y si se cumple lo prometido (capítulo 10).

*Diagrama: **Las piezas del OSS y cómo se hablan.** En el centro, el gestor de órdenes, que recibe el pedido del BSS (arriba). A su izquierda, el catálogo de servicios, que le dice cómo descomponer el pedido; a su derecha, el inventario, que le dice qué hay libre y guarda cómo quedó. Debajo, el orquestador ejecuta el plan con dos brazos: la activación, que baja a los equipos de la red (OLT, RADIUS y ACS), y la fuerza de campo, que manda a la cuadrilla a la casa. A la derecha, la gestión de servicio cruza las alarmas que llegan del NMS con el inventario. Cada flecha lleva lo que viaja por ella.* ([ver el diagrama](https://aaramirez.github.io/oss/01-que-es-el-oss.html#01-diagrama-4))

Con las piezas a la vista, el alta de Carmen se puede contar en diez mensajes. En la figura, el tiempo corre hacia abajo.

*Diagrama: **El alta de Carmen, mensaje por mensaje.** Seis participantes: el BSS, el gestor de órdenes, el inventario, la fuerza de campo, la activación y la red. En la fase de pedido (① y ②), el BSS manda la orden de servicio y el gestor la acepta. En la de reserva (③ y ④), el gestor pide al inventario un puerto y lo recibe apartado. En la de visita (⑤ y ⑥), la fuerza de campo agenda al técnico y, al cerrar en la casa, devuelve la serie de la ONT y la luz medida. En la de activación (⑦ y ⑧), la activación configura la OLT, el RADIUS y el ACS, y la red confirma que el servicio funciona. En la de cierre (⑨ y ⑩), el inventario registra cómo quedó y el gestor avisa al BSS que la orden está completa. A la derecha, cuánto suele tardar cada fase: segundos, salvo la visita, que se mide en días.* ([ver el diagrama](https://aaramirez.github.io/oss/01-que-es-el-oss.html#01-diagrama-2))

En la práctica hay más pasos, y algunos ocurren en paralelo, pero el orden de fondo es este: **primero se reserva, después se instala, después se activa, al final se confirma y se registra.** Síguelo tú, sistema por sistema.

> **Laboratorio interactivo: Sigue el pedido**
>
> Avanza el alta de Carmen mensaje por mensaje y mira qué sistema habla con cuál, qué dato viaja y en qué estado queda la orden. Después elige otro escenario, «El puerto reservado está ocupado» o «La ONT no aparece en la OLT», y mira dónde se traba el pedido y quién tiene que rescatarlo.
>
> Se usa en la página: https://aaramirez.github.io/oss/01-que-es-el-oss.html#01-lab-1

## TM Forum en una línea y las APIs del OSS

Como todos los operadores del mundo resuelven problemas parecidos, la industria se organizó para escribir mapas y contratos comunes. Lo hace el **TM Forum**, una asociación internacional de operadores y proveedores que publica un mapa de procesos (**eTOM**, *enhanced Telecom Operations Map*), un modelo de datos (**SID**, *Shared Information/Data model*) y un catálogo de **APIs abiertas** (*Open APIs*). El marco completo se estudia en el curso [BSS](https://aaramirez.github.io/bss/temario.html); aquí basta con lo que el OSS usa todos los días: sus APIs.

Una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) es la puerta por la que un programa le pide algo a otro, con reglas fijas sobre qué se pide y qué se contesta. Las del TM Forum funcionan sobre **HTTP** (*Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto), el mismo de la web, y llevan los datos en **JSON** (*JavaScript Object Notation*, notación de objetos de JavaScript), un formato de texto con campos con nombre. Cada una tiene un número que la identifica, y un proveedor que dice «cumplo la TMF641» promete que su sistema recibe pedidos con esa forma exacta. Estas son las que importan en este curso:

| API | Nombre en inglés | Qué hace | Quién la llama |
|---|---|---|---|
| TMF645 | Service Qualification | Pregunta si un servicio se puede dar en una dirección | El BSS, antes de vender |
| TMF641 | Service Ordering | Pide crear, cambiar o dar de baja un servicio | El BSS al OSS |
| TMF633 | Service Catalog | Publica las recetas de los servicios | El gestor de órdenes |
| TMF638 | Service Inventory | Consulta qué servicios tiene cada cliente | Atención, el BSS, la gestión de servicio |
| TMF652 | Resource Ordering | Pide reservar o asignar un recurso | El gestor de órdenes al inventario |
| TMF639 | Resource Inventory | Consulta qué recursos hay y quién los usa | Casi todos |
| TMF640 y TMF702 | Service Activation, Resource Activation | Ordenan configurar un servicio o un recurso en la red | El orquestador a la activación |
| TMF646 y TMF697 | Appointment, Work Order | Agendan la cita y piden el trabajo de campo | El gestor de órdenes a la fuerza de campo |

Así se ve, resumido, el pedido que el BSS de Fibra Ejemplo manda al OSS para Carmen. No hace falta leerlo entero: fíjate en que pide **servicios**, no productos ni puertos, y en la acción `add` (agregar) de cada uno.

```
POST /serviceOrdering/v4/serviceOrder
{
  "externalId": "PC-48213",
  "requestedCompletionDate": "2025-12-03T12:00:00-04:00",
  "serviceOrderItem": [
    {
      "id": "1",
      "action": "add",
      "service": {
        "serviceSpecification": { "id": "CFS-INTERNET-RES", "version": "3" },
        "serviceCharacteristic": [
          { "name": "velocidadBajada", "value": "500 Mbps" },
          { "name": "velocidadSubida", "value": "250 Mbps" }
        ],
        "place": [ { "role": "instalacion", "id": "DIR-ACA-14-214" } ]
      }
    },
    {
      "id": "2",
      "action": "add",
      "service": { "serviceSpecification": { "id": "CFS-VOZ-RES", "version": "2" } }
    }
  ]
}
```

El OSS contesta con la misma orden y un campo `state` (estado) en `acknowledged` («recibida»). A partir de ahí, cada vez que la orden cambia de estado (`inProgress`, en curso; `completed`, completa; `failed`, fallida), el OSS se lo avisa al BSS con un **evento** (*event*), un mensaje corto que dice «esto cambió». Así la página de Carmen puede mostrar «Tu instalación está agendada» sin que nadie lo escriba a mano.

*Diagrama: **Las APIs del OSS en el mapa.** Tres pisos: el BSS arriba, el OSS en el medio y la red abajo. Entre el BSS y el OSS cruzan dos APIs: la de factibilidad (TMF645), que pregunta antes de vender, y la de órdenes de servicio (TMF641), que pide el alta. Dentro del OSS, el gestor de órdenes usa la del catálogo de servicios (TMF633), la de órdenes de recursos (TMF652) y la de citas y trabajos de campo (TMF646 y TMF697). Hacia abajo, el orquestador usa las de activación (TMF640 y TMF702), y al costado, cualquiera consulta los inventarios de servicios y de recursos (TMF638 y TMF639). Las APIs del TM Forum llegan hasta el borde de la red; de ahí para abajo, cada equipo habla su propio idioma (capítulo 8).* ([ver el diagrama](https://aaramirez.github.io/oss/01-que-es-el-oss.html#01-diagrama-5))

### Práctica (en la terminal): Mira por dentro el contrato de una orden de servicio

El TM Forum publica en GitHub las especificaciones de sus APIs abiertas, gratis y sin registro. Vas a descargar la de órdenes de servicio, TMF641, y leer qué estados puede tener una orden y qué acciones admite. Solo descargas un archivo de texto a tu carpeta actual; no te conectas a ningún sistema de un operador.

```
# Windows (PowerShell)
curl.exe -sL -o tmf641.json https://raw.githubusercontent.com/tmforum-apis/TMF641_ServiceOrder/main/TMF641-ServiceOrdering-v4.2.0.swagger.json
$d = Get-Content tmf641.json -Raw | ConvertFrom-Json
$d.definitions.ServiceOrderStateType.enum
$d.definitions.ServiceOrderItemActionType.enum
$d.paths.PSObject.Properties.Name

# macOS y Linux
curl -sL -o tmf641.json https://raw.githubusercontent.com/tmforum-apis/TMF641_ServiceOrder/main/TMF641-ServiceOrdering-v4.2.0.swagger.json
grep -A 16 '"ServiceOrderStateType": {' tmf641.json
grep -A 10 '"ServiceOrderItemActionType": {' tmf641.json
grep -o '"/[a-zA-Z]*Order[a-zA-Z/{}]*"' tmf641.json
```

1. Lee la lista de estados de una orden y ubica los que aparecen en este capítulo: `acknowledged`, `inProgress`, `completed` y `failed`.
2. Busca los que no aparecen: `held`, `pending`, `partial` y los dos de cancelación. Piensa qué le pasa a una orden para quedar en cada uno.
3. Mira las acciones posibles de cada línea de la orden y las direcciones de la API (las que empiezan con `/serviceOrder` y `/cancelServiceOrder`). Borra el archivo cuando termines.

**Qué observar:** la especificación es un contrato: dice exactamente qué estados existen y qué acciones se pueden pedir. `add`, `modify` y `delete` son el alta, el cambio y la baja que recorren todo el curso. Que existan `partial` (parcial) y `held` (retenida) dice algo importante: una orden puede quedar a medias o esperando, y el OSS tiene que saber manejar esos casos. Si tu terminal muestra otros nombres, puede que el TM Forum haya publicado una versión nueva; el archivo de la versión 4.2.0 sigue en el mismo repositorio.

## El operador ficticio y el pedido que recorren el curso

Para que las ideas no queden en el aire, todo el curso sigue a un mismo operador inventado, **Fibra Ejemplo**, y a un mismo pedido. Fibra Ejemplo es el operador de [Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html), visto ahora desde sus sistemas de operación. Sus datos son ficticios y están elegidos para que las cuentas sean fáciles:

- **Cien mil clientes** de **FTTH** (*Fiber To The Home*, fibra hasta el hogar) en tres ciudades, atendidos desde ocho centrales.
- **OLT de dos fabricantes**, que llamaremos marca A y marca B, y ONT de las marcas A, B y C.
- **Un BSS** que vende planes de 200, 500 y 1.000 megas, con telefonía opcional; **un NMS** que recibe las alarmas de toda la red, y **un OSS** con las piezas de este capítulo.

Y el pedido:

- **La clienta**: Carmen Díaz, casa 214 del barrio Las Acacias (manzana 14), en la ciudad Norte.
- **El producto**: «Hogar 500 + Voz», Internet de 500 megabits por segundo de bajada y 250 de subida, más una línea de teléfono fija. Pedido comercial `PC-48213`, que en el OSS se vuelve la orden de servicio `OS-77120`.
- **Lo que le tocó en la red**: el puerto 6 de la caja **NAP** (*Network Access Point*, punto de acceso a la red, la caja de la manzana donde se conecta el cable de cada casa) `NAP-ACA-14`; el splitter del armario `ARM-ACA-01`, en la entrada del barrio; el puerto PON `0/5/3` (marco 0, tarjeta 5, puerto 3) de la `OLT-NORTE-1`, en la central Norte, donde su ONT es la número 5 (`0/5/3/5`); 4,1 km de fibra y −21,4 dBm de luz en la casa; una ONT de la marca A con número de serie `EJMP0002D214`; la VLAN 100 para Internet y la 30 para la voz; una sesión en el `BNG-NORTE-1`, y el número `(02) 555-0148`.

A lo largo del curso, ese pedido avanza. En la parte 2 vemos cómo el OSS supo que había un puerto libre para Carmen y cómo lo apartó. En la parte 3, cómo se partió en tareas, cómo se configuraron la OLT, el RADIUS y el ACS, y qué hizo el técnico en su casa. En la parte 4, qué pasa cuando se cae la tarjeta de la que cuelga, cuando Carmen se muda al otro lado de la ciudad un año después y cuando, al final, se da de baja y el OSS tiene que liberar todo lo que le había dado.

> **Un caso real.** Un operador FTTH de la región creció rápido con un BSS bien armado y casi nada de OSS: las ventas entraban por sistema, pero el puerto lo anotaba el técnico en una planilla y la activación la hacía una persona copiando comandos en la consola de la OLT. Mientras eran pocos miles de clientes, funcionó. Con decenas de miles aparecieron los síntomas clásicos: instalaciones en cajas que estaban llenas, clientes que navegaban a la velocidad de otro plan, servicios activos que nadie facturaba y cortes en los que nadie sabía a quién avisar. La solución no fue comprar un sistema enorme, sino ordenar primero lo básico: un inventario confiable, una orden de servicio con estados visibles para el BSS y la activación automática de los tres equipos de un alta. Las demás piezas llegaron después.

> **En la práctica.** Cuando un cliente pregunta «¿por qué tardan tanto en instalarme?», la respuesta casi siempre está en el OSS: en qué paso está la orden, si se trabó y por qué. Si trabajas en ventas o en atención, pide que tu pantalla muestre los hitos de la orden, no solo «en proceso». Si trabajas en finanzas, el punto más delicado es el último mensaje del alta: si el OSS no le avisa al BSS que el servicio quedó activo, el cliente navega sin que nadie le cobre. Y si trabajas en la red, recuerda que cada cambio que haces a mano en un equipo sin pasar por el OSS deja al inventario diciendo algo que ya no es cierto.

Lo que te llevas de este capítulo cabe en una frase: **el OSS traduce lo que se vendió en lo que la red tiene que hacer, y guarda la memoria de cómo quedó.**

### Pruébate

- **¿Qué distingue al OSS del BSS y del NMS?**
  Respuesta: El BSS se ocupa del cliente y del dinero (CRM, productos, pedidos, facturación); el OSS, del servicio y de los recursos de la red que lo sostienen (inventario, órdenes, activación, campo); el NMS, de la salud de los equipos (alarmas y rendimiento).
- **¿Qué es el cumplimiento y qué es el aseguramiento?**
  Respuesta: El cumplimiento lleva un pedido hasta el servicio funcionando (y también cada cambio posterior); el aseguramiento mantiene el servicio funcionando y cumpliendo lo prometido durante su vida.
- **Nombra las seis piezas del OSS que trabajan en un alta.**
  Respuesta: El catálogo de servicios, el inventario, el gestor de órdenes, el orquestador, la activación y la fuerza de trabajo en campo.
- **¿Qué tres equipos o sistemas de la red configura la activación en un alta de fibra?**
  Respuesta: La OLT (alta de la ONT y su perfil), el RADIUS (que autoriza al cliente ante el BNG) y el ACS (que configura el equipo de la casa).
- **¿Qué pide el BSS en una orden TMF641: productos, servicios o recursos?**
  Respuesta: Servicios, con sus características (por ejemplo, la velocidad) y una acción por cada uno: agregar, modificar o dar de baja. Los recursos los decide el OSS.
- **¿Por qué es tan importante el último mensaje del alta, el que avisa al BSS que la orden está completa?**
  Respuesta: Porque con él el BSS empieza a facturar y le confirma al cliente. Si se pierde, el cliente navega sin que se le cobre, o queda esperando una confirmación que no llega.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es FCAPS y cómo reparte la gestión de una red en cinco áreas?
   Pista: busca «FCAPS ISO network management model».
2. ¿Qué es OpenAPI (antes llamado Swagger) y por qué las especificaciones de las APIs se publican en archivos JSON o YAML?
   Pista: busca «OpenAPI Specification».
3. ¿Para qué sirven las direcciones `/hub` y `/listener` que aparecen en la especificación TMF641?
   Pista: busca «TM Forum Open API notification hub listener».
4. ¿Qué es la ODA (*Open Digital Architecture*) del TM Forum y qué llama «componentes»?
   Pista: busca «TM Forum ODA components».
5. ¿Por qué un operador separa en VLAN distintas el tráfico de Internet y el de la voz?
   Pista: busca «VLAN por servicio en FTTH».
6. ¿Qué mide un dBm y por qué −21,4 dBm es más luz que −25 dBm?
   Pista: busca «dBm potencia óptica escala logarítmica».

### Para saber más

- [OSS: del pedido al servicio funcionando, capítulo 36 de Cómo funciona un telco](https://aaramirez.github.io/telco/36-oss.html) · lectura
- [OSS y BSS: el mapa de los sistemas de un telco, capítulo 33 de Cómo funciona un telco](https://aaramirez.github.io/telco/33-oss-y-bss.html) · lectura
- [Operations support system (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Operations_support_system) · lectura
- [TMF641 Service Ordering: especificación en GitHub (TM Forum, inglés)](https://github.com/tmforum-apis/TMF641_ServiceOrder) · norma
- [Enhanced Telecom Operations Map, eTOM (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Enhanced_Telecom_Operations_Map) · lectura
