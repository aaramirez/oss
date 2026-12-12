---
titulo: "El ciclo de vida del servicio: cambios, mudanzas, migraciones y bajas"
curso: "OSS: los sistemas que operan la red"
posicion: "Capítulo 11 de 12"
url: https://aaramirez.github.io/oss/11-ciclo-de-vida-del-servicio.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El ciclo de vida del servicio: cambios, mudanzas, migraciones y bajas

*Un servicio no termina cuando se activa: sube de plan, se muda, cambia de tecnología y un día se da de baja. Cada uno de esos momentos es una orden de cumplimiento con sus propias trampas. Este capítulo las recorre y muestra por qué liberar un recurso importa tanto como asignarlo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/oss/11-ciclo-de-vida-del-servicio.html.

Los capítulos anteriores siguieron el alta de Carmen Díaz hasta que navegó. Pero el alta es solo el primer día de un servicio que puede durar años. En la vida de un cliente pasan cosas: su vecina Elena Paredes, que entró al barrio con 200 megas, un día pide 500. Carmen, un año después de instalarse, se muda al barrio Los Pinos, al otro lado de la ciudad. Fibra Ejemplo decide pasar a sus clientes a una tecnología más rápida. Y un día, Carmen se va.

Cada uno de esos momentos es una **orden de cumplimiento** (*fulfillment order*), como el alta: el BSS pide un cambio, el OSS lo descompone en tareas, reserva y libera recursos, activa en la red y registra cómo quedó. El [capítulo 1](https://aaramirez.github.io/oss/01-que-es-el-oss.html) lo adelantó: toda vez que el servicio tiene que quedar distinto de como estaba, hay una orden. Lo que cambia es qué se toca y en qué orden.

> **Imagínalo así.** Piensa en el contrato de arriendo de una oficina en un edificio. Pedir una oficina más grande en el mismo piso es un trámite chico: se cambia el número del contrato, pero la llave, el estacionamiento y la casilla de correo siguen iguales. Mudarse a otro edificio es otra cosa: hay que conseguir la oficina nueva antes de soltar la vieja, mover los teléfonos y avisar el cambio de dirección. Y cuando la empresa se va, alguien tiene que recibir las llaves, revisar que no quede nada adentro y volver a ofrecer la oficina. Si nadie se ocupa de eso, el edificio sigue pagando una oficina vacía que figura como ocupada.

Ese último caso es el que más le cuesta a un operador: los recursos que nadie libera. Este capítulo recorre los cuatro momentos del ciclo de vida y termina con la disciplina que los ordena a todos: la gestión de cambios.

## Cambio de plan: qué recursos cambian y cuáles se quedan

Elena Paredes vive en la casa 14 de la calle Los Sauces, en Las Acacias. Fue la primera clienta del barrio: su ONT es la número 1 del puerto `0/5/3` de la `OLT-NORTE-1`. Contrató «Hogar 200» y, dos años después, entra a la app y elige «Hogar 500».

Lo primero que tiene que saber el OSS es **qué cambia en la red**. La respuesta sale del catálogo de servicios del capítulo 2: entre «Hogar 200» y «Hogar 500», la receta técnica cambia en un solo recurso, el **perfil de velocidad** (*speed profile*), el conjunto de límites de subida y bajada que la red aplica a la conexión. Todo lo demás se queda: el puerto PON, la ONT, la caja, las **VLAN** (*Virtual LAN*, red local virtual, los carriles separados por servicio), la dirección IP y el número de teléfono.

Por eso un cambio de plan no necesita visita ni corte. En el BSS es una orden de producto; en el OSS, una orden de servicio con la acción `modify` (modificar) sobre el servicio de Internet, con una característica nueva: la velocidad. El gestor de órdenes la descompone en una sola tarea de activación: cambiar el perfil.

Dónde se cambia depende de dónde vive la velocidad en la red. En Fibra Ejemplo vive en un solo lugar: la política del **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha), que recibe del **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios) qué política aplicar a cada sesión. Cambiar el plan es cambiar `PLAN-200` por `PLAN-500` en el RADIUS y avisarle al BNG que la sesión de Elena cambió. Ese aviso es un **CoA** (*Change of Authorization*, cambio de autorización), un mensaje definido en la [RFC 5176](https://www.rfc-editor.org/rfc/rfc5176) que el RADIUS manda al BNG para cambiar una sesión abierta sin cortarla. Elena sigue navegando y, unos segundos después, navega más rápido.

*Diagrama: **El cambio de plan de Elena, mensaje por mensaje.** Seis participantes: el BSS, el gestor de órdenes, el inventario, la activación, el RADIUS y el BNG. En el pedido (① y ②) el BSS manda una orden con la acción `modify` y la velocidad nueva, y el gestor la acepta. En el diseño (③ y ④) el gestor consulta el inventario: el puerto, la ONT y las VLAN no cambian; solo el perfil. En la activación (⑤ a ⑧) la activación cambia `PLAN-200` por `PLAN-500` en el RADIUS, el RADIUS manda un CoA al `BNG-NORTE-1`, el BNG aplica la política nueva a la sesión abierta y contesta con un CoA-ACK. En el cierre (⑨ y ⑩) el inventario registra el perfil nuevo y el gestor avisa al BSS, que prorratea la factura. A la derecha: todo el cambio toma segundos y Elena no pierde la conexión.* ([ver el diagrama](https://aaramirez.github.io/oss/11-ciclo-de-vida-del-servicio.html#11-diagrama-1))

Si la velocidad viviera en varios lugares (un perfil en la OLT, otro en el BNG, otro en el ACS), el cambio de plan sería tres tareas en lugar de una, y cualquiera de ellas podría fallar y dejar a Elena con 500 megas en un equipo y 200 en otro. El capítulo 43 de «Cómo funciona un telco», [Cambio de plan](https://aaramirez.github.io/telco/43-cambio-de-plan.html), cuenta esa diferencia y el prorrateo de la factura; el curso [BNG](https://aaramirez.github.io/bng/temario.html) muestra el CoA por dentro.

### Práctica (en la terminal): Lee el mensaje que cambia un plan sin cortar

La [RFC 5176](https://www.rfc-editor.org/rfc/rfc5176) es pública. Vas a descargarla y buscar los seis tipos de mensaje que define para cambiar o cortar una sesión abierta, y el puerto por el que viajan. Solo descargas un archivo de texto.

```
# Windows (PowerShell)
curl.exe -sL -o rfc5176.txt https://www.rfc-editor.org/rfc/rfc5176.txt
Select-String -Path rfc5176.txt -Pattern "^\s+4[0-5] - "
Select-String -Path rfc5176.txt -Pattern "UDP port 3799"

# macOS y Linux
curl -sL -o rfc5176.txt https://www.rfc-editor.org/rfc/rfc5176.txt
grep -E "^ +4[0-5] - " rfc5176.txt
grep -n "UDP port 3799" rfc5176.txt
```

1. Ubica los tres mensajes de cambio: `CoA-Request` (pedido), `CoA-ACK` (aceptado) y `CoA-NAK` (rechazado).
2. Ubica los tres de corte: `Disconnect-Request`, `Disconnect-ACK` y `Disconnect-NAK`.
3. Lee la línea del puerto UDP 3799 y fíjate en quién escucha en él: el equipo de red, no el servidor. Borra el archivo cuando termines.

**Qué observar:** el cambio de plan en caliente es un pedido y una respuesta, con un «sí» o un «no» explícito. El OSS puede, y debe, esperar el `CoA-ACK` antes de dar la orden por cumplida: un `CoA-NAK` significa que el BNG no aplicó el cambio y Elena sigue en 200. Los mismos mensajes `Disconnect` sirven para cortar una sesión, por ejemplo en una suspensión por falta de pago.

## Mudanza: liberar en una dirección y asignar en otra

Un año después de instalarse, Carmen se muda al barrio Los Pinos, que atiende la `OLT-SUR-1` de la central Sur. Para ella es un trámite: «quiero llevarme mi Internet y mi número». Para el OSS es la orden más delicada del ciclo de vida, porque combina dos órdenes en una: **un alta en la dirección nueva y una baja en la vieja**, con un número de teléfono que tiene que pasar de una a otra sin perderse.

En la orden de servicio, la mudanza se ve así: un ítem con la acción `add` para el servicio en Los Pinos, otro con `delete` para el de Las Acacias y una relación entre los dos que dice «el segundo depende del primero». Esa relación es el corazón del asunto. El gestor de órdenes (capítulo 6) tiene que decidir el orden, y hay dos caminos:

- **Activar primero y liberar después.** Se reserva, se instala y se activa en Los Pinos; cuando Carmen navega allí, recién se desactiva Las Acacias. Carmen nunca queda sin servicio por culpa del operador, y si algo falla en Los Pinos, todavía tiene lo de antes. A cambio, por unas horas o días hay dos juegos de recursos ocupados para una sola clienta.
- **Liberar primero y activar después.** Se desactiva Las Acacias el día que Carmen se va y se activa Los Pinos cuando llega el técnico. Ahorra recursos, pero Carmen queda sin servicio en el medio, y si la instalación nueva se atrasa, el corte se alarga.

Casi todos los operadores eligen el primer camino. Lo que pasa en la red, paso a paso:

1. **Factibilidad en Los Pinos** (capítulo 5): ¿hay caja con puerto libre en la dirección nueva?
2. **Reserva**: el puerto 3 de la caja `NAP-PIN-06` y un lugar en el puerto PON `0/2/4` de la `OLT-SUR-1`.
3. **Visita**: una cuadrilla de la zona Sur tiende la acometida e instala. La ONT de Carmen, `EJMP0002D214`, puede viajar con ella: es la misma caja y el inventario solo cambia su ubicación.
4. **Activación en Los Pinos**: la `OLT-SUR-1` da de alta la ONT, el RADIUS autoriza la sesión en el BNG de la central Sur, y el número `(02) 555-0148` se registra en la dirección nueva. Carmen navega con una dirección IP nueva, de otro BNG, pero con el mismo número de teléfono.
5. **Desactivación en Las Acacias**: la `OLT-NORTE-1` borra la ONT número 5 del puerto `0/5/3`; el RADIUS cierra la configuración vieja.
6. **Liberación**: el puerto 6 de `NAP-ACA-14` vuelve a estar libre, y también el número 5 dentro del puerto `0/5/3`. La acometida de la casa 214 se queda: es un recurso pasivo que servirá al próximo cliente de esa casa.
7. **Cierre**: el inventario de servicios registra la dirección nueva, y el BSS cambia la dirección de facturación.

*Diagrama: **La orden de mudanza: dos órdenes en una.** Dos carriles horizontales, uno por dirección, y el tiempo corriendo de izquierda a derecha. Arriba, Los Pinos, en verde: factibilidad, reserva, visita, activación y verificación. Abajo, Las Acacias, en naranja: el servicio sigue funcionando hasta que una flecha vertical, que sale de «verificación» en Los Pinos, dispara la desactivación y la liberación. En el medio, el número `(02) 555-0148`, que pasa de un carril al otro en el momento de la activación. A la derecha, el cierre que actualiza el inventario y el BSS. Una franja gris marca el tiempo en que Carmen tiene dos juegos de recursos ocupados.* ([ver el diagrama](https://aaramirez.github.io/oss/11-ciclo-de-vida-del-servicio.html#11-diagrama-2))

La pregunta que este capítulo repite es: **¿qué queda pendiente si la orden se corta a la mitad?** Una orden de mudanza que se detiene después del paso 4 deja a Carmen navegando en Los Pinos, pero a la `OLT-NORTE-1` con una ONT registrada que ya no está ahí, al RADIUS con una cuenta de más y al puerto 6 de la caja `NAP-ACA-14` ocupado por nadie. Ese es el **puerto fantasma** del capítulo 5: figura ocupado, no se puede vender y nadie lo usa. Pruébalo.

> **Laboratorio interactivo: Mudanza**
>
> Muda a Carmen de Las Acacias a Los Pinos. Elige el orden de la orden (activar primero o liberar primero) y avanza paso a paso. Mira qué recursos se reservan, se asignan y se liberan en cada barrio y si Carmen tiene servicio. Después corta la orden en un paso cualquiera y mira qué queda pendiente y quién tendría que arreglarlo.
>
> Se usa en la página: https://aaramirez.github.io/oss/11-ciclo-de-vida-del-servicio.html#11-lab-1

## Baja: desactivar, liberar recursos y recuperar el equipo

Tiempo después, Carmen decide irse de Fibra Ejemplo. La baja parece la orden más sencilla, porque solo hay que apagar. Pero es la que más deja tirado si se hace mal, porque nadie reclama por un recurso que sobra.

Una baja bien hecha tiene tres partes.

**Desactivar.** Es la mudanza sin la parte nueva: la `OLT-SUR-1` borra la ONT de su puerto, el RADIUS borra la cuenta, el ACS deja de gestionar el equipo y el número deja de sonar. En el inventario de servicios, los servicios de Carmen pasan al estado **terminado** (*terminated*). La desactivación espera la fecha que diga el BSS: la del fin del contrato o la del último día pagado.

**Liberar.** Cada recurso vuelve a su lugar, pero no todos de la misma forma:

- El **puerto de la caja** y el lugar en el puerto PON se liberan enseguida: no tienen historia.
- La **dirección IP**, si era fija, pasa por una **cuarentena** (*quarantine*): un tiempo sin asignarse a nadie, para que no le lleguen al cliente nuevo conexiones dirigidas al anterior.
- El **número de teléfono** tiene reglas propias. Si Carmen se lo lleva a otro operador por **portabilidad numérica** (*number portability*), el número sale del operador y no se libera. Si no, entra en cuarentena por el plazo que fijan el operador o el regulador, antes de dárselo a otro cliente.
- La **acometida** y la **roseta** se quedan en la casa, como un recurso pasivo listo para el próximo cliente.

**Recuperar el equipo.** La ONT es del operador. Una **orden de retiro** (*equipment recovery order*) agenda una visita o le pide a Carmen que la devuelva en una oficina. Cuando llega a la bodega se prueba y se reacondiciona o se retira, el camino de vuelta que dibujó el capítulo 9. Si la ONT no vuelve, el BSS puede cobrarla.

*Diagrama: **Qué pasa con cada recurso en cada orden.** Una tabla: las filas son los recursos de Carmen (puerto de la caja, lugar en el puerto PON, ONT, VLAN, perfil de velocidad, dirección IP, número de teléfono y acometida); las columnas, tres órdenes (cambio de plan, mudanza y baja). Cada celda dice qué le pasa al recurso: «igual» en blanco, «cambia» en azul, «se libera» en verde, «cuarentena» en ámbar y «se recupera» en violeta. Se ve de un vistazo que el cambio de plan toca una sola fila, que la mudanza toca la mitad y que la baja libera todo, pero no todo de la misma forma.* ([ver el diagrama](https://aaramirez.github.io/oss/11-ciclo-de-vida-del-servicio.html#11-diagrama-3))

La regla del capítulo está en esa tabla: **liberar es tan importante como asignar**. Un operador con miles de bajas al año que no libera bien termina con cajas que figuran llenas y están medio vacías, ventas que se rechazan por falta de cobertura donde sí la hay, y ONT que nadie sabe dónde están. El capítulo 3 llamó a eso deuda de inventario; las bajas mal cerradas son una de sus fuentes principales.

### Práctica (en la terminal): Los estados de un servicio en la API del inventario

El inventario de servicios del TM Forum, TMF638, define los estados por los que pasa un servicio de su alta a su baja, y las acciones que se le pueden aplicar. Vas a descargar la especificación y leerlos. Solo descargas un archivo de texto.

```
# Windows (PowerShell)
curl.exe -sL -o tmf638.json https://raw.githubusercontent.com/tmforum-apis/TMF638_ServiceInventory/main/TMF638-ServiceInventory-v4.0.0.swagger.json
$d = Get-Content tmf638.json -Raw | ConvertFrom-Json
$d.definitions.ServiceStateType.enum
$d.definitions.OrderItemActionType.enum

# macOS y Linux
curl -sL -o tmf638.json https://raw.githubusercontent.com/tmforum-apis/TMF638_ServiceInventory/main/TMF638-ServiceInventory-v4.0.0.swagger.json
grep -A 10 '"ServiceStateType": {' tmf638.json
grep -A 8 '"OrderItemActionType": {' tmf638.json
```

1. Ordena los seis estados del servicio en el orden en que los vive el servicio de Carmen: de la factibilidad a la baja.
2. Relaciona cada acción (`add`, `modify`, `delete`, `noChange`) con una orden de este capítulo.
3. Piensa en la mudanza: ¿qué acción lleva el servicio de Los Pinos y cuál el de Las Acacias? Borra el archivo al terminar.

**Qué observar:** `terminated` es un estado, no un borrado: el servicio de Carmen sigue en el inventario después de la baja, con su historia, y eso permite responder meses después qué recursos usó y cuándo se liberaron. Que exista `inactive`, distinto de `terminated`, permite representar un servicio suspendido, que conserva sus recursos aunque no funcione. `noChange` sirve en las órdenes compuestas: en una mudanza, el servicio de voz puede quedar igual mientras el de Internet se mueve.

## Migrar de tecnología: de GPON a XGS-PON por lotes

Hasta aquí, el cliente pidió el cambio. Ahora lo pide el operador. Fibra Ejemplo instaló Las Acacias con **GPON** (*Gigabit-capable Passive Optical Network*, red óptica pasiva con capacidad de gigabits, norma UIT-T G.984), que reparte unos 2,5 Gbit/s de bajada entre todas las casas de un puerto. Con planes de 1.000 megas cada vez más vendidos, el puerto se queda corto. La tecnología siguiente es **XGS-PON** (*10-Gigabit-capable Symmetric PON*, PON simétrica de 10 gigabits, norma UIT-T G.9807.1), que da casi 10 Gbit/s de bajada y de subida por puerto.

La buena noticia es que no hay que tocar la calle: XGS-PON usa otras **longitudes de onda** (*wavelengths*), otros «colores» de luz, y puede viajar por la misma fibra y los mismos splitters que GPON. Lo que cambia está en las puntas: en la central, el puerto de la OLT; en la casa, la ONT. Las dos tecnologías conviven en la misma fibra mientras dura la migración. El curso [GPON](https://aaramirez.github.io/gpon/temario.html) explica cómo conviven, y el curso [OLT](https://aaramirez.github.io/olt/temario.html), qué tarjetas se usan.

*Diagrama: **GPON y XGS-PON en la misma fibra.** A la izquierda, en la central, un puerto de la OLT que habla las dos tecnologías. En el medio, la misma fibra y los mismos splitters de siempre, sin cambios. A la derecha, las casas: unas con ONT GPON (luz de 1.490 nm de bajada y 1.310 nm de subida) y otras con ONT XGS-PON (1.577 nm de bajada y 1.270 nm de subida). Cada ONT escucha solo su color y descarta el otro. Abajo, una barra de capacidad: 2,5 Gbit/s de bajada para las casas GPON y casi 10 Gbit/s para las XGS-PON, que se van llenando a medida que se migran clientes.* ([ver el diagrama](https://aaramirez.github.io/oss/11-ciclo-de-vida-del-servicio.html#11-diagrama-4))

Para el OSS, una migración es un **cambio masivo** (*mass change*): miles de órdenes parecidas que se ejecutan por **lotes** (*batches*) en **ventanas de mantenimiento** (*maintenance windows*), los horarios de madrugada en que se permite tocar la red. Cada lote mueve un grupo de clientes, por ejemplo los de un puerto PON. Para cada cliente, el OSS tiene que:

- **Planificar**: elegir a quién se migra primero (los de 1.000 megas y los puertos más llenos), reservar los puertos nuevos y las ONT XGS-PON.
- **Cambiar el equipo**: una visita o un envío de la ONT nueva, con una orden de retiro de la vieja (capítulo 9).
- **Mover el servicio**: dar de alta la ONT nueva en el puerto nuevo, con el mismo perfil, las mismas VLAN y el mismo número.
- **Liberar**: borrar la ONT vieja del puerto GPON y devolverla a la bodega.
- **Registrar**: que el inventario diga qué clientes están en cada tecnología, porque el mismo plan necesita recetas distintas en cada una.

El tamaño del lote es una decisión de riesgo. Lotes grandes terminan antes, pero si algo sale mal, sale mal para muchos a la vez, y quizá no haya tiempo de volver atrás antes de que amanezca. Lotes chicos son más seguros, pero la migración dura meses. Casi siempre se empieza con un **piloto** (*pilot*) pequeño para descubrir los problemas cuando todavía son baratos.

> **Laboratorio interactivo: Migración por lotes**
>
> Hay que migrar los 8 puertos PON de Las Acacias, unas 205 casas. Mueve cuántos puertos se migran por ventana, la probabilidad de que un puerto salga mal y cuánto dura la vuelta atrás. Mira cuántas noches lleva la migración, cuántos clientes quedan expuestos en cada ventana y si alcanza el tiempo antes de las 6:00. Agrega un piloto y compara.
>
> Datos de ejemplo: 8 puertos PON en Las Acacias, unas 26 casas por puerto, ventana de 1:00 a 6:00 (300 minutos). Cada puerto corta a sus clientes unos 25 minutos mientras se mueve. Para toda la red: unos 3.850 puertos, 8 centrales trabajando en paralelo.
>
> Se usa en la página: https://aaramirez.github.io/oss/11-ciclo-de-vida-del-servicio.html#11-lab-2

## Gestión de cambios en la red: ventanas, aprobación y riesgo

Un cambio de plan, una migración, la actualización del software de una OLT y el reemplazo de una tarjeta tienen algo en común: tocan la red que usan los clientes. La **gestión de cambios** (*change management*) es la disciplina que decide cuándo, cómo y con qué permiso se toca. Viene de **ITIL** (*Information Technology Infrastructure Library*), el conjunto de buenas prácticas de gestión de servicios de tecnología más usado en la industria, que el curso [Arquitectura de sistemas de un telco](https://aaramirez.github.io/arquitectura-de-sistemas-telco/temario.html) presenta con sus primos COBIT e ISO 20000.

Cada cambio empieza con una **solicitud de cambio** (*change request*) que dice qué se va a tocar, por qué, cuándo, qué puede salir mal y cómo se vuelve atrás. Con eso se clasifica:

- **Cambio estándar** (*standard change*): repetido, de bajo riesgo y con un procedimiento aprobado de antemano. El cambio de plan de Elena es uno: se hace miles de veces por mes y nadie lo aprueba uno por uno.
- **Cambio normal** (*normal change*): necesita evaluación y aprobación. La migración de un puerto PON lo es. La aprueba un **comité de cambios** (*Change Advisory Board*, **CAB**), un grupo de personas de red, sistemas, atención y negocio que revisa el riesgo y los cambios que chocan entre sí.
- **Cambio de emergencia** (*emergency change*): se hace ya, para arreglar una falla, con aprobación rápida y revisión posterior.

El **riesgo** de un cambio se piensa como dos números: la **probabilidad** de que salga mal y el **impacto** si sale mal. El impacto lo calcula el inventario de servicios, con el mismo análisis del capítulo 10: tocar la tarjeta 5 de la `OLT-NORTE-1` pone en juego a 205 clientes y dos acuerdos de nivel de servicio. Por eso esos cambios van en la **ventana de mantenimiento**, de madrugada, con aviso previo a los clientes empresa (y entonces el tiempo de corte no cuenta para su acuerdo, como vimos) y con el **plan de vuelta atrás** (*rollback plan*) escrito y probado.

*Diagrama: **El recorrido de un cambio en la red.** De izquierda a derecha: la solicitud de cambio; la evaluación, donde el inventario de servicios calcula el impacto y se estima la probabilidad; la clasificación en estándar, normal o de emergencia; la aprobación del comité de cambios para los normales; la ventana de mantenimiento con aviso a los clientes; la ejecución; la verificación, que compara el estado de la red antes y después. De la verificación salen dos caminos: si está bien, el cierre con el inventario actualizado; si no, la vuelta atrás, que regresa la red al estado anterior y abre un análisis. Debajo de cada paso, quién lo hace: el OSS, el comité o el NOC.* ([ver el diagrama](https://aaramirez.github.io/oss/11-ciclo-de-vida-del-servicio.html#11-diagrama-5))

El OSS participa en casi todos los pasos: calcula el impacto, marca los servicios como «en mantenimiento» para que atención lo sepa, suspende las alarmas esperadas y, al final, verifica que los servicios volvieron.

## La automatización de cambios masivos

Migrar 205 casas a mano es posible; migrar cien mil, no. Los cambios masivos se automatizan: un programa toma la lista de clientes del inventario, arma los comandos de cada lote, los ejecuta en la ventana, verifica cada servicio y, si algo falla, vuelve atrás solo. Las herramientas para hacerlo (scripts, recetas de Ansible, APIs de las plataformas de gestión, el lote piloto y la verificación) se presentan en el capítulo 30 de «Cómo funciona un telco», [Automatización de red](https://aaramirez.github.io/telco/30-automatizacion-de-red.html). Aquí basta con la idea: la automatización multiplica lo bueno y lo malo, y por eso un cambio masivo se automatiza **con** gestión de cambios, no en su lugar.

> **Un caso real.** Un operador FTTH de la región revisó su inventario después de cinco años de operación y encontró que una parte importante de los puertos de sus cajas figuraban ocupados por servicios dados de baja. Las bajas se cerraban en el BSS, que dejaba de facturar, pero la orden hacia el OSS fallaba en silencio cuando el equipo ya no respondía, y nadie la rescataba. El resultado eran ventas rechazadas en zonas que sí tenían puertos libres. La solución fue doble: una conciliación que comparaba los servicios activos del inventario con los contratos vigentes del BSS y con lo que veían las OLT, y una regla para que ninguna baja se diera por cerrada hasta que el inventario confirmara la liberación de cada recurso.

> **En la práctica.** Si trabajas en ventas, un cambio de plan bien diseñado no necesita visita: si el sistema te pide agendar una para subir de 200 a 500, pregunta por qué. Si trabajas en atención, una mudanza se agenda con la fecha en que el cliente llega a la casa nueva, no con la que se va de la vieja. Si trabajas en finanzas, revisa cuántas bajas del mes tienen todavía recursos sin liberar y equipos sin recuperar: es plata parada. Y si trabajas en la red, ningún cambio sin solicitud: el que «solo tarda cinco minutos» es el que nadie sabe deshacer.

Lo que te llevas de este capítulo cabe en una frase: **liberar es tan importante como asignar: un recurso que no se libera es capacidad perdida.**

### Pruébate

- **¿Qué recurso cambia en un cambio de plan de 200 a 500 megas y cuáles se quedan igual?**
  Respuesta: Cambia solo el perfil de velocidad (la política del BNG). Se quedan el puerto PON, la ONT, la caja, las VLAN, la dirección IP y el número.
- **¿Para qué sirve un CoA en un cambio de plan?**
  Respuesta: Para que el RADIUS le diga al BNG que cambie la política de una sesión abierta sin cortarla: el cliente sigue navegando y sube de velocidad en segundos.
- **¿Por qué en una mudanza conviene activar primero en la dirección nueva y liberar después la vieja?**
  Respuesta: Porque el cliente nunca queda sin servicio por culpa del operador, y si la instalación nueva falla, todavía tiene la anterior. El costo es tener dos juegos de recursos ocupados por un tiempo.
- **¿Qué queda pendiente si una mudanza se corta justo después de activar en la dirección nueva?**
  Respuesta: La desactivación y la liberación de la dirección vieja: la OLT sigue con la ONT registrada, el RADIUS con la cuenta vieja y el puerto de la caja ocupado por nadie (un puerto fantasma).
- **¿Por qué un número de teléfono o una IP fija no se reasignan enseguida después de una baja?**
  Respuesta: Por la cuarentena: para que al cliente nuevo no le lleguen llamadas o conexiones dirigidas al anterior.
- **¿Qué diferencia hay entre un cambio estándar y uno normal?**
  Respuesta: El estándar es repetido, de bajo riesgo y viene aprobado de antemano; el normal necesita evaluación de riesgo y la aprobación del comité de cambios.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo funciona la portabilidad numérica entre operadores y quién lleva la base de datos de los números portados?
   Pista: busca «portabilidad numérica base de datos centralizada».
2. ¿Qué es un multiplexor por división de longitud de onda (WDM) y cómo separa dos colores de luz en una misma fibra?
   Pista: busca «WDM filtro coexistencia GPON XGS-PON».
3. ¿Qué son 25G-PON y 50G-PON, y qué norma define a la segunda?
   Pista: busca «ITU-T G.9804 50G-PON».
4. ¿Qué es el prorrateo de una factura y cómo se calcula cuando el plan cambia a mitad de mes?
   Pista: busca «prorrateo cambio de plan facturación».
5. ¿Qué es un análisis posterior a un incidente «sin culpables» (*blameless postmortem*) y por qué se recomienda?
   Pista: busca «blameless postmortem».

### Para saber más

- [Cambio de plan: la velocidad en caliente, capítulo 43 de Cómo funciona un telco](https://aaramirez.github.io/telco/43-cambio-de-plan.html) · lectura
- [Automatización de red, capítulo 30 de Cómo funciona un telco](https://aaramirez.github.io/telco/30-automatizacion-de-red.html) · lectura
- [RFC 5176: Dynamic Authorization Extensions to RADIUS (inglés)](https://www.rfc-editor.org/rfc/rfc5176) · norma
- [UIT-T G.9807.1: XGS-PON (inglés)](https://www.itu.int/rec/T-REC-G.9807.1) · norma
- [Change management en ITSM (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Change_management_%28ITSM%29) · lectura
