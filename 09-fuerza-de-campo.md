---
titulo: "La fuerza de trabajo en campo: la cuadrilla dentro de la orden"
curso: "OSS: los sistemas que operan la red"
posicion: "Capítulo 09 de 12"
url: https://aaramirez.github.io/oss/09-fuerza-de-campo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La fuerza de trabajo en campo: la cuadrilla dentro de la orden

*Una instalación de fibra es un paso más de la orden de servicio, con una diferencia: lo hace una persona en la calle. Este capítulo muestra cómo el OSS agenda, despacha y recibe de vuelta el trabajo del técnico, y por qué un número de serie mal escrito puede dejar a un cliente sin Internet.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/oss/09-fuerza-de-campo.html.

El viernes a las 7:30, Jorge abre la aplicación de su celular en el estacionamiento de la central Norte de Fibra Ejemplo. Tiene cinco visitas en el día. La segunda es la de Carmen Díaz, casa 214 del barrio Las Acacias, con la ventana de 9 a 12 que ella eligió el miércoles por la noche. La app le muestra lo que necesita saber antes de arrancar la camioneta: el producto («Hogar 500 + Voz»), la caja `NAP-ACA-14` en la manzana 14 con el puerto 6 reservado, la ruta desde la visita anterior y la lista de materiales que debería llevar.

A las 10:40 Jorge toca el timbre. A las 11:05 Carmen navega. En medio, Jorge pasó la fibra, conectó la ONT, midió la luz, escaneó el número de serie y apretó «Cerrar». Ese último botón no es un trámite: con él, el OSS recibe el dato que le faltaba para activar el servicio en la red.

El [capítulo 1](https://aaramirez.github.io/oss/01-que-es-el-oss.html) presentó la **fuerza de trabajo en campo** (*field workforce*) como una de las piezas del OSS. Este capítulo la mira desde adentro de la orden: cuándo hace falta una persona, cómo se agenda y se despacha, qué recoge la app y qué se rompe cuando lo que se recoge está mal. La gestión de campo a fondo (tipos de orden, rutas, auditorías, garantías, contratistas) es del curso [Gestión de servicio en campo](https://aaramirez.github.io/gestion-de-servicio-en-campo/temario.html); aquí se ve como un paso más del sistema.

## Cuándo la orden necesita a una persona

> **Imagínalo así.** Piensa en la central de un servicio de reparaciones a domicilio. Muchos problemas se resuelven por teléfono: «apague el aparato, espere diez segundos y vuelva a encenderlo». Pero otros necesitan a alguien que vaya, con la herramienta justa, a la hora que el cliente puede abrir la puerta. La central no manda a cualquiera: mira quién está cerca, quién sabe hacer ese trabajo y quién lleva el repuesto en el camión. Y cuando el técnico vuelve, la central necesita saber qué hizo de verdad, porque la próxima llamada de ese cliente empieza por ahí.

En un operador, la central de la analogía es el sistema de **gestión de la fuerza de trabajo** (*workforce management*, **WFM**), o de **gestión de servicio en campo** (*field service management*, **FSM**), los dos nombres que usa el mercado para el sistema que agenda, asigna y sigue el trabajo de las cuadrillas. Una **cuadrilla** (*field crew*) es un técnico o un pequeño equipo que sale a la calle con un vehículo y herramientas.

La pregunta de fondo es cuándo una orden de servicio necesita una visita. La respuesta sale del propio pedido y del inventario:

| Situación | ¿Hace falta visita? | Por qué |
|---|---|---|
| Alta en una casa sin fibra | Sí | Hay que tender la **acometida** (*drop*), el último tramo de fibra de la caja a la casa, y conectar la ONT |
| Alta en una casa que ya tiene fibra y ONT de un cliente anterior | A veces no | Si el inventario confirma que la acometida y la ONT siguen ahí, se activa a distancia |
| Cambio de plan de 200 a 500 Mbps | No | Cambian perfiles en la red; nada físico (capítulo 11) |
| Mudanza | Sí, en la casa nueva | Allí hay que instalar; en la vieja, quizá retirar el equipo |
| Baja del servicio | A veces | Para retirar la ONT, si el operador la recupera |
| Falla sin luz en una sola casa | Casi siempre | Una fibra doblada o un conector sucio no se arreglan desde la central |

El OSS no improvisa esa decisión: está escrita en el **catálogo de servicios** (*service catalog*), la receta técnica de cada servicio que presentó el capítulo 2. La receta del servicio de Internet residencial dice, por ejemplo, «si no hay acometida registrada en esta dirección, agregar una tarea de instalación en campo». Cuando el gestor de órdenes descompone el pedido de Carmen (capítulo 6), esa regla produce una **orden de trabajo** (*work order*): la tarea de campo, con su dirección, su tipo, su duración estimada y los datos técnicos que el técnico necesita.

La orden de trabajo es hija de la orden de servicio `OS-77120`. Esa relación importa: el gestor de órdenes no puede seguir con la activación hasta que la orden de trabajo vuelva cerrada, y cuando vuelve, trae datos que la activación necesita. El TM Forum, la asociación de la industria que publica las APIs abiertas que el capítulo 1 presentó, define dos contratos para este tramo: la **TMF646** (*Appointment Management*, gestión de citas), que busca horarios libres y reserva la cita, y la **TMF697** (*Work Order Management*, gestión de órdenes de trabajo), que crea la orden de trabajo y avisa cada cambio de estado.

*Diagrama: **La orden de trabajo dentro del alta de Carmen.** Cinco participantes: el gestor de órdenes, el sistema de fuerza de campo, la app del técnico, el inventario y la activación. En la agenda (① a ③) el gestor pide horarios libres, la fuerza de campo ofrece ventanas y se confirma la del viernes de 9 a 12. En el despacho (④ y ⑤) la orden se asigna a la cuadrilla de Jorge y llega a su app. En la casa (⑥) Jorge instala y mide. En el cierre (⑦ a ⑨) la app manda la serie de la ONT, la luz y el puerto usado; el sistema de campo actualiza el inventario y avisa al gestor, que recién entonces dispara la activación (⑩). A la derecha, cuánto dura cada fase: la agenda y el cierre son segundos; la espera hasta el día de la cita, días.* ([ver el diagrama](https://aaramirez.github.io/oss/09-fuerza-de-campo.html#09-diagrama-1))

Fíjate en la flecha ⑩. La activación no arranca cuando la orden se crea ni cuando el técnico sale de la central: arranca cuando la orden de trabajo vuelve cerrada con datos válidos. Por eso este capítulo dice que la instalación es parte del sistema, no un trámite al costado.

## Agendamiento y ventanas acordadas con el cliente

Cuando Carmen apretó «Contratar», la página le ofreció horarios para la visita. Esos horarios no son un calendario fijo: los calcula el sistema de campo en ese momento.

El cálculo cruza tres cosas. **La capacidad**: cuántas horas de técnico hay disponibles en esa zona y ese día, descontando las que ya están tomadas. **La habilidad** (*skill*): no todos los técnicos hacen todo; instalar una casa no es lo mismo que **empalmar** (*splice*), unir dos fibras por fusión, en un cable troncal. **La duración estimada**: un alta con acometida nueva puede tomar dos horas; un cambio de equipo, cuarenta minutos.

Con eso el sistema arma **ventanas** (*time slots*), franjas de varias horas en las que el técnico se compromete a llegar: de 9 a 12, de 12 a 15, de 15 a 18. Se ofrecen franjas y no horas exactas porque el trabajo de campo tiene incertidumbre: la visita anterior puede alargarse, el tránsito puede cambiar. Una franja de tres horas le da al despacho margen para ordenar la ruta.

La capacidad de una franja se calcula de forma sencilla. Si en la zona Norte trabajan ocho cuadrillas de instalación, cada franja tiene tres horas y un alta típica toma una hora y media de trabajo más media hora de traslado, cada cuadrilla puede hacer una o dos visitas por franja. El sistema ofrece la franja mientras quede capacidad; cuando se llena, desaparece de la página. Muchos operadores reservan además una parte para reparaciones urgentes, que no se pueden agendar con días de anticipación.

*Diagrama: **La agenda de la zona Norte en una semana.** Cada fila es un día, de lunes a viernes; cada columna, una franja (9 a 12, 12 a 15 y 15 a 18). Dentro de cada celda, una barra muestra cuánta capacidad está tomada: azul para altas, naranja para reparaciones y gris para la parte reservada a urgencias, que no se vende. Las celdas llenas aparecen tachadas: ya no se ofrecen a la venta. La estrella marca la cita de Carmen, el viernes de 9 a 12. Abajo, la cuenta de una franja: ocho cuadrillas, tres horas, dos horas por alta con traslado.* ([ver el diagrama](https://aaramirez.github.io/oss/09-fuerza-de-campo.html#09-diagrama-2))

En la API TMF646, este diálogo tiene dos pasos. El primero, `searchTimeSlot` (buscar franjas), recibe la dirección, el tipo de trabajo y el rango de fechas, y devuelve las franjas disponibles. El segundo, `appointment` (cita), reserva la franja elegida. La cita tiene su propio ciclo de vida: **inicializada** (*initialized*), **confirmada** (*confirmed*), **completada** (*completed*), **cancelada** (*cancelled*) o **fallida** (*failed*), cuando la visita ocurrió pero el trabajo no se pudo hacer.

### Práctica (en la terminal): Lee el contrato de una cita técnica

El TM Forum publica gratis en GitHub la especificación de su API de citas, TMF646. Vas a descargarla y ver qué estados puede tener una cita y qué operaciones ofrece. Solo descargas un archivo de texto a tu carpeta actual.

```
# Windows (PowerShell)
curl.exe -sL -o tmf646.json https://raw.githubusercontent.com/tmforum-apis/TMF646_AppointmentManagement/main/TMF646-Appointment-v4.0.0.swagger.json
$d = Get-Content tmf646.json -Raw | ConvertFrom-Json
$d.definitions.AppointmentStateType.enum
$d.definitions.SearchTimeSlotStateType.enum
$d.paths.PSObject.Properties.Name
$d.definitions.Appointment.properties.PSObject.Properties.Name

# macOS y Linux
curl -sL -o tmf646.json https://raw.githubusercontent.com/tmforum-apis/TMF646_AppointmentManagement/main/TMF646-Appointment-v4.0.0.swagger.json
grep -A 9 '"AppointmentStateType": {' tmf646.json
grep -A 8 '"SearchTimeSlotStateType": {' tmf646.json
grep -o '"/[a-zA-Z]*"' tmf646.json | sort -u
```

1. Ubica los cinco estados de una cita y piensa qué evento del mundo real lleva a cada uno: el cliente confirma, el técnico termina, el cliente no estaba.
2. Mira las dos direcciones principales de la API: `/searchTimeSlot` y `/appointment`. La primera pregunta, la segunda reserva.
3. Si usaste PowerShell, revisa la lista de campos de una cita: busca `validFor` (la franja), `relatedPlace` (la dirección) y `relatedEntity` (con qué otra cosa está relacionada, por ejemplo la orden de trabajo). Borra el archivo cuando termines.

**Qué observar:** buscar franjas y reservar una son operaciones separadas, y eso explica por qué a veces la página ofrece una franja que al confirmar ya no existe: otro cliente la tomó en el medio, el mismo problema de concurrencia que el capítulo 5 vio con los puertos. Que exista el estado `failed`, distinto de `cancelled`, también enseña algo: una cita puede cumplirse (el técnico fue) y aun así no lograr el trabajo. Si ves otros nombres, puede que el TM Forum haya publicado una versión más nueva en el mismo repositorio.

## Despacho y rutas: quién va a dónde y en qué orden

Agendar promete una franja; **despachar** (*dispatch*) decide quién la cumple. La noche anterior, o de madrugada, el sistema de campo toma todas las órdenes del día siguiente y las reparte entre las cuadrillas disponibles. Durante el día, el despacho sigue: entra una reparación urgente, un técnico se atrasa, otro termina antes.

Para cada orden, el sistema busca la cuadrilla que cumple tres condiciones: **tiene la habilidad** que la orden pide, **trabaja en esa zona** y **le alcanza el tiempo** para llegar dentro de la franja sin romper sus otras citas. Entre las que cumplen, elige la que menos kilómetros suma.

Ordenar las visitas de cada cuadrilla es un problema con nombre propio: el **problema de rutas de vehículos con ventanas de tiempo** (*vehicle routing problem with time windows*, **VRPTW**). Es de los problemas difíciles de la computación: con pocas visitas se puede probar todo, pero con decenas de cuadrillas y cientos de órdenes las combinaciones son demasiadas, y los sistemas usan **heurísticas** (*heuristics*), reglas prácticas que encuentran una solución buena sin garantizar la mejor. La más simple es «ir siempre a la visita más cercana que todavía llegue a tiempo»; las herramientas del mercado combinan varias y mejoran la ruta de a poco.

Y cuando algo cambia a mitad del día, el despacho tiene que avisar al cliente: una franja incumplida sin aviso es una de las quejas más comunes de un operador.

> **Laboratorio interactivo: Despachador del día**
>
> Ocho órdenes en el mapa de la zona Norte y tres cuadrillas que salen de la central: Jorge y Marta hacen de todo; Raúl, solo reparaciones y retiros. Asigna cada orden a una cuadrilla y mira la ruta que resulta, la hora de llegada a cada casa y si cae dentro de la franja acordada. Prueba también el botón de despacho automático, que usa la regla de la visita más cercana, y compara: ¿cuántas citas cumple cada plan y cuántos kilómetros recorre?
>
> Datos inventados: 25 km/h en la ciudad, un alta toma 90 minutos, una reparación 45 y un retiro 30. Las cuadrillas salen de la central a las 8:00 y no tocan el timbre antes de que empiece la franja: si llegan antes, esperan.
>
> Se usa en la página: https://aaramirez.github.io/oss/09-fuerza-de-campo.html#09-lab-1

### Práctica (en el navegador): Compara dos órdenes de visita en un mapa real

Vas a medir con un mapa público cuánto cambia el tiempo de una ruta según el orden de las visitas. Usa OpenStreetMap, gratuito y sin registro, con tres direcciones de tu ciudad que conozcas (no hace falta que sean de clientes).

1. Abre `https://www.openstreetmap.org/directions` y elige el modo en auto.
2. Elige un punto de partida (la «central») y tres destinos: A, B y C. Calcula el tramo de la partida a A, luego de A a B, luego de B a C, y anota el tiempo de cada tramo.
3. Repite con otro orden: partida a C, C a B, B a A.
4. Suma los dos recorridos y compáralos. Agrega a cada visita una hora y media de trabajo y mira a qué hora llegarías a la última en cada caso si sales a las 8:00.

**Qué observar:** el mismo trabajo puede costar media hora más o menos según el orden. Con tres visitas hay seis órdenes posibles; con ocho, más de cuarenta mil, y por eso el despacho real usa heurísticas en lugar de probarlo todo. Fíjate también en que la hora de llegada a la última visita acumula todos los atrasos anteriores: es la que más riesgo tiene de salirse de su franja. Los tiempos del mapa son estimados y no cuentan el tránsito del momento.

## La app del técnico: pasos, fotos, mediciones y número de serie

El técnico es la punta del OSS en la calle, y su herramienta es una **app** en el celular o la tableta. Reemplazó a la orden en papel y hace dos trabajos: le **entrega** al técnico lo que necesita saber y le **pide** lo que el sistema necesita de vuelta.

Lo que entrega, en la orden de Carmen:

- El cliente, la dirección, el teléfono y la franja.
- El producto y lo que implica: Internet de 500 Mbps de bajada y 250 de subida, más una línea fija, así que hay que conectar un teléfono a la ONT.
- Los recursos reservados: la caja `NAP-ACA-14` y su puerto 6, el armario `ARM-ACA-01` de la entrada del barrio, el puerto PON `0/5/3` de la `OLT-NORTE-1`.
- Los pasos, en orden: tender la acometida, colocar la **roseta** (*optical wall outlet*), la caja de pared donde termina la fibra dentro de la casa, conectar la ONT, medir, escanear y probar.

Lo que pide, y que el sistema valida antes de dejar cerrar:

- **El número de serie de la ONT** instalada, escaneado del código de barras de la etiqueta y no escrito a mano: `EJMP0002D214`.
- **La potencia óptica** (*optical power*), la cantidad de luz que llega a la casa, medida en **dBm** (decibelios referidos a un milivatio) con un **medidor de potencia** (*power meter*) en la roseta o leída de la propia ONT. Carmen recibe −21,4 dBm. Una ONT GPON de clase B+ funciona entre −8 y −27 dBm, según la norma UIT-T G.984.2; con −21,4 queda dentro del rango y con margen. El curso [GPON](https://aaramirez.github.io/gpon/temario.html) explica de dónde salen esos números.
- **El puerto realmente usado** en la caja. Si el puerto 6 estaba dañado y Jorge usó el 7, el inventario tiene que saberlo.
- **Fotos** de la caja abierta, de la acometida y del equipo instalado, con la hora y la ubicación del celular.
- **La conformidad del cliente**: una firma en la pantalla o un código que le llega a su celular.

Las validaciones son la parte que más vale. Una app bien hecha no deja escribir una potencia de +5 dBm (imposible en la casa) ni cerrar sin foto de la caja, y compara el número de serie escaneado con dos listas: la de equipos que ese técnico lleva en su camioneta y la de equipos que la OLT está viendo en ese puerto. Si no coincide con ninguna, algo anda mal y conviene saberlo en la casa, no tres horas después.

Muchas apps también **trabajan sin conexión** (*offline*): guardan todo cuando no hay señal y lo mandan cuando vuelve, lo que obliga al sistema a aceptar datos que llegan tarde y en desorden.

## Cerrar en campo y actualizar el inventario

Cerrar una orden de trabajo no es marcarla como terminada: es **devolver al OSS lo que pasó en la calle**, con el detalle suficiente para que el resto de la orden siga sola.

Cuando Jorge aprieta «Cerrar», el sistema de campo hace cuatro cosas, en orden:

1. **Valida** los datos: que la serie exista y esté asignada a la camioneta de Jorge, que la potencia esté en rango, que estén las fotos.
2. **Actualiza el inventario**: la ONT `EJMP0002D214` pasa de «en camioneta de Jorge» a «instalada en casa 214»; el puerto 6 de `NAP-ACA-14` pasa de «reservado» a «en uso»; se registra la acometida nueva. El capítulo 3 describe ese ciclo del equipo.
3. **Cierra la orden de trabajo** con un **código de cierre** (*closure code*), una etiqueta estándar de cómo terminó: «instalado», «cliente ausente», «sin factibilidad técnica», «falta material».
4. **Avisa al gestor de órdenes**, que con la serie en la mano dispara la activación: dar de alta la ONT en el puerto `0/5/3` de la `OLT-NORTE-1`, crear la cuenta en el RADIUS y dejar la configuración en el ACS (capítulo 8).

En muchos operadores la activación ocurre mientras el técnico sigue en la casa. La OLT ve aparecer la ONT con su serie, el orquestador la registra con el número 5 en ese puerto (dirección `0/5/3/5`), la ONT arma sus VLAN (100 para Internet, 30 para la voz, 50 para la gestión) y Jorge comprueba en la app que la sesión en el `BNG-NORTE-1` está arriba. Solo entonces se despide. Que el técnico se vaya sabiendo que el cliente ya navega es lo que separa una instalación de una visita.

*Diagrama: **La vida de una orden de trabajo.** De izquierda a derecha, los estados del camino feliz: creada, agendada, asignada, en camino, en sitio y cerrada. Debajo de cada estado, qué sistema lo cambia y qué dato deja (la franja, la cuadrilla, la hora de salida con el GPS, la llegada, la serie y la potencia). Hacia abajo salen las ramas que no terminan en «instalado»: cliente ausente y falta material, que vuelven a «agendada» con una cita nueva; sin factibilidad técnica, que devuelve la orden al gestor (capítulo 6) para que decida, y cancelada por el cliente. Las flechas de vuelta muestran que una orden puede pasar más de una vez por la agenda, y cada vuelta cuesta una visita.* ([ver el diagrama](https://aaramirez.github.io/oss/09-fuerza-de-campo.html#09-diagrama-3))

### Cuando el dato que vuelve está mal

Ahora el caso que todo operador conoce. En la misma semana, otra cuadrilla instala en la casa 231 de Las Acacias. El técnico conecta la ONT `EJMP0002E531`, pero en lugar de escanearla escribe la serie a mano y se le invierten dos dígitos: carga `EJMP0002E351`. La app no la compara con nada y deja cerrar.

Lo que sigue es una cadena. El gestor de órdenes recibe el cierre y manda a la activación dar de alta la ONT `EJMP0002E351` en el puerto. La OLT obedece, pero esa ONT no está conectada en ese puerto: la que está es la `E531`, que la OLT muestra como **no autorizada** (*unauthorized*), una ONT que se presenta y que nadie dio de alta. El cliente no tiene servicio. La orden cae a la bandeja de **fallout**, las órdenes trabadas que necesitan a una persona (capítulo 6). Y en el inventario quedaron dos mentiras: la ONT `E351` figura instalada en la casa 231, aunque sigue en la bodega o en otra camioneta, y la `E531` figura en bodega, aunque está colgada en una pared.

Arreglarlo cuesta una llamada del cliente, una persona en la bandeja que compare lo que ve la OLT con lo que dice el inventario, una corrección de datos y, a veces, una segunda visita. Prevenirlo cuesta una validación en la app. Pruébalo tú.

> **Laboratorio interactivo: Cierre con datos malos**
>
> Eres el técnico de la casa 231. Elige cómo cargas el número de serie (escaneado, escrito a mano con un error o sin cargar) y si la app valida contra lo que ve la OLT. Aprieta «Cerrar orden» y sigue la cadena paso a paso: qué recibe el gestor de órdenes, qué hace la OLT, qué queda en el inventario y cuánto cuesta arreglarlo.
>
> Se usa en la página: https://aaramirez.github.io/oss/09-fuerza-de-campo.html#09-lab-2

## Materiales y bodega móvil

Para instalar, Jorge necesita cosas: una ONT, un rollo de acometida, conectores, una roseta, grapas. Todo eso sale de una bodega, viaja en su camioneta y una parte termina en la casa del cliente. El OSS tiene que saber dónde está cada cosa, aunque no todas se cuentan igual.

Los materiales se dividen en dos clases. Los **serializados** (*serialized*) tienen un número de serie único y se siguen uno por uno: la ONT es el ejemplo principal, porque además de costar dinero, la red la reconoce por su serie. Los **no serializados** (*non-serialized*) se cuentan por cantidad: metros de acometida, cantidad de conectores. De los primeros se sabe en qué camioneta o en qué casa está cada uno; de los segundos, cuántos hay en cada lugar.

La camioneta funciona como una **bodega móvil** (*van stock*): cada técnico tiene asignado un stock que el sistema descuenta cuando cierra una orden. Así se puede saber, antes del despacho, si la cuadrilla de Jorge lleva el material que piden sus cinco visitas del día, y reponerlo al final de la jornada. La ONT de Carmen hace este recorrido en el inventario:

*Diagrama: **El camino de una ONT, de la bodega a la casa y de vuelta.** De izquierda a derecha: la bodega central recibe la ONT `EJMP0002D214` del fabricante; pasa a la camioneta de Jorge con una salida firmada; se instala en la casa 214 con el cierre de la orden de trabajo; si un día Carmen se da de baja, vuelve con una orden de retiro a la bodega, donde se prueba y se reacondiciona o se da de baja. Arriba de cada flecha, el documento que mueve el equipo de un lugar a otro; abajo, el estado del equipo en el inventario. El tramo marcado en naranja es el que se rompe con una serie mal cargada: el inventario mueve una ONT que no se movió.* ([ver el diagrama](https://aaramirez.github.io/oss/09-fuerza-de-campo.html#09-diagrama-4))

El costo y la compra de cada ONT viven en el **ERP** (*Enterprise Resource Planning*, planificación de recursos de la empresa), el sistema de finanzas, compras y bodegas (curso [Sistemas ERP](https://aaramirez.github.io/sistemas-erp/temario.html)). El OSS necesita saber dónde está la ONT; el ERP, cuánto vale. Cuando no coinciden, aparecen equipos «perdidos» que en realidad están instalados con la serie equivocada.

> **Un caso real.** Un operador FTTH de la región tenía, cada mes, varios cientos de órdenes de alta en la bandeja de fallout con el mismo motivo: «la ONT no aparece en la OLT». Al revisarlas, la gran mayoría tenía la serie mal cargada en campo: dígitos invertidos, una O en lugar de un cero, la serie del equipo de la caja de al lado. La solución tuvo tres partes: el escaneo del código de barras pasó a ser obligatorio, la app empezó a comparar la serie con las ONT no autorizadas que la OLT veía en ese puerto antes de dejar cerrar, y la bodega dejó de entregar equipos sin registrarlos en la camioneta del técnico. Las órdenes trabadas por ese motivo casi desaparecieron, y con ellas una buena parte de las segundas visitas.

## Indicadores: instalación al primer intento, puntualidad y órdenes por cuadrilla

Lo que no se mide no se mejora, y el trabajo de campo tiene unos pocos indicadores que todas las áreas miran.

**Instalación al primer intento** (*first-time right*, **FTR**). De todas las altas que se visitaron, cuántas quedaron funcionando en esa primera visita. Se calcula como altas completas en la primera visita ÷ altas visitadas. Una visita que termina en «cliente ausente», «falta material» o «sin factibilidad» la baja. Es el indicador más caro de todos, porque cada segunda visita cuesta horas de técnico y días de espera del cliente.

**Puntualidad** (*on-time arrival*). De todas las citas, en cuántas el técnico llegó dentro de la franja acordada. Depende del despacho más que del técnico: una ruta mal armada hace llegar tarde aunque el técnico no pierda un minuto.

**Órdenes por cuadrilla por día** (*jobs per crew per day*). La productividad. Sube con buenas rutas y buen material, pero subirla a costa de apurar instalaciones suele bajar el siguiente indicador.

**Reincidencia** (*repeat visits*). De las instalaciones de un mes, cuántas tuvieron una falla o una visita de reparación en los treinta días siguientes. Una instalación con la acometida mal fijada o un conector sucio funciona el día de la visita y falla a la semana. Es el indicador que mide la calidad del trabajo y no solo su velocidad.

Los cuatro salen de los datos que la app recoge: los estados con su hora, los códigos de cierre, la ubicación al llegar. Sin la hora real de llegada no hay puntualidad, y con códigos de cierre en texto libre no se pueden contar las causas.

> **En la práctica.** Si trabajas en ventas o en atención, la franja que le ofreces al cliente viene de la capacidad real de las cuadrillas: si no aparece la del sábado es porque está llena, no porque el sistema falle. Si un cliente dice «el técnico no vino», mira el estado de la orden de trabajo antes de reagendar: «en camino» con la ubicación del GPS es una conversación distinta de «sin asignar». Si trabajas en campo, escanear la serie en lugar de escribirla te ahorra la llamada de mañana. Y si trabajas en sistemas, la validación más rentable que puedes agregar a una app de campo es comparar la serie con lo que la OLT ve en ese puerto.

Lo que te llevas de este capítulo cabe en una frase: **lo que el técnico registra en campo es el inventario de mañana.**

### Pruébate

- **¿Cómo decide el OSS si una orden de servicio necesita una visita?**
  Respuesta: Con las reglas del catálogo de servicios y lo que dice el inventario: si en la dirección no hay acometida o ONT registradas, la receta agrega una orden de trabajo de campo. Un cambio de plan, en cambio, solo toca perfiles de la red.
- **¿Qué tres cosas cruza el sistema de campo para ofrecer una franja horaria?**
  Respuesta: La capacidad de horas de técnico libres en la zona y el día, la habilidad que pide el trabajo y la duración estimada de la visita.
- **¿Qué diferencia hay entre agendar y despachar?**
  Respuesta: Agendar compromete una franja con el cliente; despachar decide qué cuadrilla la cumple y en qué orden dentro de su ruta, y se ajusta durante el día.
- **Nombra cuatro datos que la app del técnico debe devolver al cerrar un alta.**
  Respuesta: El número de serie de la ONT instalada (escaneado), la potencia óptica medida, el puerto realmente usado en la caja, las fotos y la conformidad del cliente.
- **Una ONT recibe −28,5 dBm en la roseta. ¿Debería la app dejar cerrar el alta como «instalado»?**
  Respuesta: No. Está por debajo de −27 dBm, el límite de una ONT GPON clase B+: puede funcionar a ratos o no funcionar, y hay que revisar conectores, empalmes o la acometida antes de cerrar.
- **¿Por qué una serie mal escrita deja dos errores en el inventario y no uno?**
  Respuesta: Porque marca como instalada una ONT que sigue en bodega o en otra camioneta, y deja en bodega la que de verdad quedó colgada en la casa. Además, la activación falla porque la OLT no ve la serie que se cargó.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un medidor de potencia PON y por qué mide a una longitud de onda específica (por ejemplo, 1.490 nm)?
   Pista: busca «PON power meter 1490 1577 nm».
2. ¿Qué es el problema del viajante y por qué se dice que es «NP-difícil»?
   Pista: busca «travelling salesman problem NP-hard».
3. ¿Cómo funciona la geocodificación, que convierte una dirección escrita en coordenadas en un mapa?
   Pista: busca «geocoding Nominatim OpenStreetMap».
4. ¿Qué información guarda un código de barras Code 128 o un código QR en la etiqueta de un equipo?
   Pista: busca «Code 128 vs QR code serial number label».
5. ¿Qué es la sincronización con resolución de conflictos en una app que trabaja sin conexión?
   Pista: busca «offline-first sync conflict resolution».

### Para saber más

- [Gestión de servicio en campo: el curso completo de la cuadrilla y su sistema](https://aaramirez.github.io/gestion-de-servicio-en-campo/temario.html) · curso
- [OSS: del pedido al servicio funcionando, capítulo 36 de Cómo funciona un telco](https://aaramirez.github.io/telco/36-oss.html) · lectura
- [Una instalación sin tocar nada, capítulo 40 de Cómo funciona un telco](https://aaramirez.github.io/telco/40-una-instalacion-sin-tocar-nada.html) · lectura
- [TMF646 Appointment Management: especificación en GitHub (TM Forum, inglés)](https://github.com/tmforum-apis/TMF646_AppointmentManagement) · norma
- [Vehicle routing problem (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Vehicle_routing_problem) · lectura
