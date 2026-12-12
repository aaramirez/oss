---
titulo: "Orquestación: el director que coordina los sistemas"
curso: "OSS: los sistemas que operan la red"
posicion: "Capítulo 07 de 12"
url: https://aaramirez.github.io/oss/07-orquestacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Orquestación: el director que coordina los sistemas

*Una orden de servicio es un plan; alguien tiene que ejecutarlo paso a paso, recordar por dónde iba, reintentar lo que falló por un momento y deshacer lo hecho cuando algo falla de verdad. Este capítulo abre ese motor: flujos, eventos, compensación, idempotencia, intención y trazabilidad.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/oss/07-orquestacion.html.

El viernes a las 10:58, Jorge cierra la instalación en su app: ONT de la marca A con serie `EJMP0002D214`, conectada al puerto 6 de la `NAP-ACA-14`, con −21,4 dBm en la roseta. Dos segundos después, sin que nadie apriete nada, empiezan a moverse tres sistemas de la red. La OLT activa la ONT de Carmen, el ACS le prepara su configuración y el RADIUS crea su cuenta de 500 megas. A las 11:04 la orden está verde.

Ese viernes salió bien. Pero imagina otro viernes, en otra casa, en que la OLT y el ACS hicieron su parte y el RADIUS contestó con un error. ¿Qué queda en la red? Una ONT activa sin cuenta, un equipo con una configuración que no sirve y un cliente que ve la luz verde y no navega. Si nadie lo deshace, ese servicio a medias se queda así hasta que el cliente llame, y quizás después.

Lo que evita ese desorden es el **orquestador** (*orchestrator*): la pieza del OSS que ejecuta el plan que armó el gestor de órdenes (capítulo 6), paso por paso, recuerda por dónde iba, reintenta lo que falló por un momento y deshace lo hecho cuando algo falla de verdad. Este capítulo lo abre por dentro.

> **Imagínalo así.** Piensa en una agencia de viajes que te arma unas vacaciones: el vuelo, el hotel y el auto de alquiler, en ese orden. La agencia reserva el vuelo, después el hotel, y cuando va a reservar el auto la empresa le dice que no queda ninguno. La agencia no te deja con un vuelo y un hotel en una ciudad donde no te puedes mover: cancela el hotel, cancela el vuelo, en orden inverso, y te avisa. Si la página de la empresa de autos solo estaba lenta, en cambio, espera un poco y vuelve a intentar. Y si se cortó la llamada justo cuando el hotel decía «confirmado», antes de reservar otra vez pregunta «¿ya tienen una reserva a nombre de este viaje?», para no pagar dos habitaciones.

## Flujos de trabajo y motores de flujo

El capítulo 38 de «Cómo funciona un telco», [El orquestador: cómo una orden se vuelve configuración](https://aaramirez.github.io/telco/38-el-orquestador.html), presenta al orquestador como el director que pone orden entre los sistemas que piden y los que ejecutan: traduce órdenes de negocio en comandos, sigue una receta con pasos y dependencias, distingue errores pasajeros de definitivos y deshace lo hecho cuando hace falta. Aquí entramos en cómo está construido.

El corazón de un orquestador es un **motor de flujo** (*workflow engine*): un programa que ejecuta **flujos de trabajo** (*workflows*), recetas de pasos con sus condiciones, y que garantiza tres cosas que un programa común no garantiza.

**Recuerda dónde iba.** Un alta dura casi dos días, y en dos días los servidores se reinician, se actualizan o se caen. El motor guarda el estado de cada orden después de cada paso en una base de datos, de modo que si el servidor se reinicia a mitad de la orden de Carmen, al volver sabe que ya hizo la OLT y le falta el RADIUS. A eso se le llama **ejecución durable** (*durable execution*).

**Sabe esperar.** Muchos pasos no son instantáneos: esperar a que el técnico cierre la visita, esperar a que la ONT se conecte, esperar a que el cliente confirme una fecha. El motor tiene **temporizadores** (*timers*) y **esperas por eventos** (*event waits*): deja la orden dormida, sin gastar nada, hasta que llega el aviso o vence el plazo. «Esperar el cierre de campo hasta 72 horas; si no llega, marcar en riesgo» es una línea del flujo, no un programa aparte.

**Separa el qué del quién.** El flujo dice «crear la cuenta en el RADIUS»; quien lo hace es un **trabajador** (*worker*), un programa pequeño que toma esa tarea de una cola, habla con el RADIUS y devuelve el resultado. Si mañana el RADIUS cambia, se cambia el trabajador, no el flujo. Los trabajadores que hablan con los equipos de la red son los **adaptadores** (*adapters*) del capítulo 8.

Hay que distinguir dos cosas que se confunden: la **definición** del flujo (*workflow definition*), la receta, que se escribe una vez y tiene versiones, y la **instancia** (*workflow instance*), cada ejecución concreta de esa receta. El alta de Carmen es una instancia de «Alta FTTH, versión 7». Si mañana se publica la versión 8, las órdenes que ya empezaron siguen con la 7 hasta el final: cambiar la receta a mitad de una boda es mala idea.

*Diagrama: **Cómo está armado un motor de flujo.** A la izquierda, las definiciones de flujo con sus versiones («Alta FTTH v7», «Cambio de plan v3», «Baja v4»). En el centro, el motor, con las instancias en curso; cada una guarda su estado en la base de datos de abajo después de cada paso, y algunas duermen esperando un evento o un temporizador. A la derecha, las colas de tareas y los trabajadores que las toman: el adaptador de la OLT, el del ACS, el del RADIUS y el de la fuerza de campo, cada uno conectado a su sistema. Arriba, el gestor de órdenes que inicia las instancias y recibe sus avisos; abajo a la derecha, la bandeja de personas, que también es una cola: las tareas humanas se reparten igual que las de los sistemas.* ([ver el diagrama](https://aaramirez.github.io/oss/07-orquestacion.html#07-diagrama-1))

### Cómo se dibuja un flujo

Los flujos se pueden escribir como código o dibujar como diagramas. La notación de dibujo más usada es **BPMN** (*Business Process Model and Notation*, modelo y notación de procesos de negocio), una norma de la industria publicada también como ISO/IEC 19510. Tiene pocas piezas: **eventos** (círculos: un inicio, un fin, una espera), **tareas** (rectángulos redondeados), **compuertas** (*gateways*, rombos, donde el camino se divide o se junta) y flechas. Lo valioso de BPMN es que el dibujo es el programa: muchos motores ejecutan directamente el archivo del diagrama, de modo que lo que ve el analista es exactamente lo que corre.

### Práctica (en el navegador): Dibuja el alta de Carmen en BPMN

Abre [demo.bpmn.io](https://demo.bpmn.io/new), el editor de demostración de **bpmn-js**, una biblioteca de código abierto para dibujar BPMN. Funciona en el navegador, gratis y sin registro, y no guarda nada en ningún servidor.

1. Toca el evento de inicio (el círculo) y, en el menú que aparece a su lado, elige el rectángulo para agregar una tarea. Escribe «Activar en la OLT».
2. Agrega una **compuerta paralela** (el rombo con un `+`) y, desde ella, dos tareas: «Cuenta en el RADIUS» y «Perfil en el ACS». Junta las dos en otra compuerta paralela y termina con «Verificar el servicio» y un evento de fin.
3. Toca la tarea del RADIUS y, con la llave inglesa, cámbiala a **tarea de servicio** (*service task*), la que ejecuta un sistema. Haz lo mismo con las otras.
4. Desde el menú de la izquierda, descarga el diagrama como archivo BPMN (el ícono de descarga) y ábrelo con un editor de texto.

**Qué observar:** el archivo descargado es XML, texto con etiquetas, y tiene una etiqueta por cada pieza del dibujo: `bpmn:serviceTask`, `bpmn:parallelGateway`, `bpmn:sequenceFlow`. Un motor de flujo lee ese mismo archivo y lo ejecuta: el dibujo es el programa. Las compuertas paralelas son las «rondas» del capítulo 6: lo que hay entre ellas corre al mismo tiempo. Si el editor cambió de aspecto, busca los mismos elementos por su nombre en inglés.

## Orquestar o coreografiar

Hay dos maneras de coordinar varios sistemas, y la industria las nombra con palabras del baile.

**Orquestar** (*orchestration*): un director central conoce el plan completo y le dice a cada sistema qué hacer y cuándo. Los sistemas no se conocen entre sí; solo conocen al director. Es lo que hace el orquestador de este capítulo.

**Coreografiar** (*choreography*): no hay director. Cada sistema sabe qué hacer cuando ve ciertos **eventos** (*events*) y, al terminar, publica el suyo. El inventario publica «puerto confirmado»; la fuerza de campo, que lo escucha, agenda; cuando la visita termina publica «ONT instalada»; la activación, que lo escucha, activa. Nadie tiene el plan completo: el plan es la suma de las reacciones. Los eventos viajan por un **bus de eventos** (*event bus*), un sistema de mensajería donde unos publican y otros se suscriben.

*Diagrama: **Orquestar o coreografiar.** Dos dibujos del mismo alta. A la izquierda, orquestación: el orquestador en el centro, con flechas de ida y vuelta hacia el inventario, la fuerza de campo, la OLT, el RADIUS y el ACS; todas salen de él y vuelven a él. A la derecha, coreografía: los sistemas cuelgan de un bus de eventos; arriba, los que publican un evento al terminar su parte («puerto confirmado», «ONT instalada», «ONT activa») y reaccionan a los de otros; abajo, los que solo escuchan, como el BSS, finanzas y la gestión de servicio. Nadie tiene el plan completo.* ([ver el diagrama](https://aaramirez.github.io/oss/07-orquestacion.html#07-diagrama-2))

Cada estilo tiene lo que el otro no:

|  | Orquestar | Coreografiar |
|---|---|---|
| Dónde está el plan | En un solo lugar, el flujo | Repartido entre todos los sistemas |
| ¿En qué paso está la orden? | Se le pregunta al orquestador | Hay que reconstruirlo juntando eventos |
| Si un paso falla | El director decide: reintentar, compensar, mandar a la bandeja | Cada sistema tiene que saber reaccionar a la falla de otro |
| Agregar un paso nuevo | Se cambia el flujo | Se agrega un sistema que escucha un evento, sin tocar a los demás |
| Riesgo principal | El director se vuelve un cuello de botella y sabe demasiado | Nadie entiende el proceso completo |

En los procesos de un operador, donde importa saber en qué paso está cada cliente y deshacer bien lo que falla, la orquestación es la elección habitual para las órdenes. La coreografía aparece alrededor: el BSS se suscribe a los eventos de la orden para avisarle al cliente, el área de finanzas escucha «servicio activo» para empezar a cobrar y la gestión de servicio del capítulo 10 escucha «servicio activo» para empezar a vigilarlo. Ninguno de ellos necesita que el orquestador los conozca. Casi todos los operadores terminan con una mezcla: **orquestar adentro del proceso y coreografiar en sus bordes**.

## Compensación: deshacer lo hecho cuando un paso falla

En una base de datos, cuando una operación tiene varios cambios, se envuelven en una **transacción** (*transaction*): o se hacen todos o no se hace ninguno. En un alta eso no existe. La OLT, el ACS y el RADIUS son tres sistemas de fabricantes distintos, y ninguno sabe deshacer lo que hizo otro. Si el tercero falla, los dos primeros ya cambiaron, y no hay botón que los vuelva atrás a la vez.

La respuesta de la industria se llama **saga**, un nombre que viene de un artículo de 1987 sobre transacciones largas en bases de datos. Una saga es una secuencia de pasos en la que **cada paso tiene su paso inverso**, la **compensación** (*compensation*): «activar la ONT en la OLT» tiene «desactivar la ONT»; «crear el perfil en el ACS» tiene «borrar el perfil»; «crear la cuenta en el RADIUS» tiene «borrar la cuenta». Si un paso falla de manera definitiva, el orquestador ejecuta las compensaciones de los pasos que ya terminaron, **en orden inverso**, como quien desarma un mueble empezando por la última pieza.

En el alta de Fibra Ejemplo, el ACS y el RADIUS corren al mismo tiempo después de la OLT. Supón que el ACS termina primero y el RADIUS contesta con un error definitivo: el perfil `PLAN-500` no existe en su configuración, porque alguien lo escribió `PLAN_500` al cargar el catálogo. La saga queda así:

*Diagrama: **Un alta con falla y su compensación.** Cuatro participantes: el orquestador, la OLT, el ACS y el RADIUS; el tiempo corre hacia abajo. En la ida, ① el orquestador activa la ONT en la OLT y ② recibe «hecho». ③ Pide el perfil al ACS y la cuenta al RADIUS al mismo tiempo; ④ el ACS contesta «hecho»; ⑤ el RADIUS contesta «error: perfil PLAN-500 desconocido», un error definitivo. En la vuelta, con flechas punteadas, el orquestador compensa en orden inverso: ⑥ borra el perfil del ACS y ⑦ desactiva la ONT en la OLT, dejándola pre-registrada como estaba antes del paso ①. ⑧ La orden pasa a `held` y cae a la bandeja con el motivo. Abajo, el estado de cada sistema al final: todo como antes de empezar, con el puerto y el ONU-ID todavía reservados para el cliente.* ([ver el diagrama](https://aaramirez.github.io/oss/07-orquestacion.html#07-diagrama-3))

Tres detalles separan una compensación bien hecha de una que causa más problemas que los que resuelve.

**Se deshace hasta un punto seguro, no hasta el principio.** Si el problema es de configuración y el cliente sigue queriendo su servicio, no tiene sentido liberar su puerto y anular la visita que ya se hizo. El orquestador compensa hasta el último **punto seguro** (*safe point*), un estado estable desde donde se puede volver a empezar: en el ejemplo, la ONT pre-registrada y los recursos reservados. Una persona corrige el perfil en el catálogo y la orden retoma desde ahí. Solo si la orden se cancela, la compensación llega hasta el principio y libera todo.

**La compensación también puede fallar.** Borrar el perfil del ACS es un pedido más a un sistema que puede estar lento. Por eso las compensaciones se reintentan igual que los pasos de ida, y tienen que poder repetirse sin daño, como se verá en la sección siguiente. Si una compensación falla de manera definitiva, la orden va a la bandeja con una marca especial: hay algo en la red que no está como el inventario cree.

**No todo se puede deshacer.** Un mensaje de texto a Carmen con «¡ya tienes Internet!» no se puede borrar de su teléfono; solo se puede mandar otro que pida disculpas. Por eso los pasos que no tienen compensación, como avisar al cliente o empezar a cobrar, se dejan **para el final**, después del último paso que puede fallar. A ese límite se le llama, a veces, el **pivote** (*pivot*) de la saga: de ahí en adelante, la orden ya no se deshace; se completa.

> **Laboratorio interactivo: Alta con falla**
>
> Ejecuta el alta paso a paso: OLT, después ACS y RADIUS a la vez, verificación y aviso al BSS. Elige qué paso falla y si la falla es pasajera o definitiva, y si el orquestador compensa o no. Mira qué queda en cada sistema, qué dice el registro de la orden y qué ve Carmen. Prueba primero la falla definitiva del RADIUS con compensación, y después la misma sin compensación.
>
> Se usa en la página: https://aaramirez.github.io/oss/07-orquestacion.html#07-lab-1

## Reintentos e idempotencia: repetir un paso sin duplicar el servicio

La mayoría de las fallas no son definitivas: el RADIUS tardó más de lo normal, la red de gestión tuvo un microcorte, la OLT estaba ocupada con otra orden. Para esas, la respuesta es **reintentar** (*retry*), y hacerlo bien tiene tres reglas.

- **Esperar cada vez más.** Si el sistema está saturado, reintentar enseguida lo satura más. Se espera, por ejemplo, 1 segundo, después 2, 4, 8: la **espera exponencial** (*exponential backoff*).
- **Agregar un poco de azar.** Si mil órdenes fallaron juntas por el mismo microcorte, y todas esperan exactamente 1, 2 y 4 segundos, van a volver todas juntas. Sumarle a cada espera unos milisegundos al azar, el **jitter** (variación), las desordena.
- **Rendirse a tiempo.** Después de un número de intentos o de un tiempo máximo, el error pasajero se trata como definitivo: la orden va a la bandeja. Reintentar para siempre esconde los problemas.

### El problema de la respuesta perdida

Reintentar tiene una trampa. El orquestador le pide al RADIUS «crea la cuenta de la orden `OS-77120`». El RADIUS la crea y contesta «hecho», pero la respuesta se pierde en la red. Para el orquestador, eso es igual que un error: no recibió nada en el tiempo esperado, así que reintenta. Si el RADIUS crea otra cuenta, Carmen tiene dos. En el mejor caso es basura en una base de datos; en el peor, dos sesiones, dos direcciones o dos cobros.

La solución es que cada paso sea **idempotente** (*idempotent*): pedirlo dos veces deja todo igual que pedirlo una. Hay tres maneras de lograrlo, de la más simple a la más general:

1. **Pedir un estado, no una acción.** En lugar de «crea una cuenta», se pide «que exista la cuenta de Carmen con el perfil `PLAN-500`». Si ya existe, el sistema contesta «ya está» y no hace nada. En una API web es la diferencia entre `POST` (crear algo nuevo) y `PUT` (dejar esto en este estado): el `PUT` es idempotente por definición.
2. **Mirar antes de actuar.** Antes de crear, el trabajador pregunta si ya existe algo creado por esta orden. Funciona, pero deja un hueco: entre la pregunta y la creación, otra copia del mismo pedido puede colarse, como en la condición de carrera del capítulo 5.
3. **Una clave de idempotencia.** Cada pedido lleva un identificador único y estable, por ejemplo `OS-77120/paso-5/cuenta-radius`. El sistema que lo recibe guarda las claves que ya atendió con su resultado; si la misma clave vuelve, devuelve el resultado guardado en lugar de repetir la operación. Es el método que usan las pasarelas de pago para no cobrar dos veces, y la IETF trabaja en un estándar para pasarla en una cabecera HTTP llamada `Idempotency-Key`.

*Diagrama: **Reintento con una respuesta perdida, sin clave y con clave.** Dos franjas con los mismos dos participantes, el orquestador y el RADIUS. Arriba, sin clave: ① el orquestador pide «crea la cuenta»; ② el RADIUS la crea y contesta, pero la respuesta se pierde (una cruz en la flecha); ③ pasado el tiempo de espera, el orquestador reintenta; ④ el RADIUS crea una segunda cuenta y contesta. Resultado: dos cuentas para Carmen. Abajo, con clave: los mismos pasos, pero el pedido lleva la clave `OS-77120/paso-5`; en ④ el RADIUS reconoce la clave, no crea nada y devuelve el resultado guardado. Resultado: una sola cuenta.* ([ver el diagrama](https://aaramirez.github.io/oss/07-orquestacion.html#07-diagrama-4))

La idempotencia no es un lujo: es la condición para que todo lo demás funcione. Los reintentos solo son seguros si los pasos son idempotentes; la compensación también se reintenta, así que también tiene que serlo; y el motor de flujo, al volver de un reinicio, puede repetir el último paso porque no sabe si alcanzó a terminar. En un sistema que reintenta, todo paso se va a ejecutar alguna vez dos veces. La pregunta es solo si eso hace daño.

> **Laboratorio interactivo: Repetir sin duplicar**
>
> El orquestador pide crear la cuenta de Carmen en el RADIUS, y algunas respuestas se pierden en la red. Mueve la probabilidad de perder una respuesta y el número máximo de reintentos, y elige cómo pide el orquestador: una acción sin clave, una acción con clave de idempotencia o un estado deseado. Mira cada intento en la línea de tiempo y cuántas cuentas quedan en el RADIUS. Después simula mil altas y cuenta los duplicados.
>
> Solo se pierden respuestas, nunca pedidos: es el caso más traicionero, porque el RADIUS sí hizo el trabajo y el orquestador no lo sabe.
>
> Se usa en la página: https://aaramirez.github.io/oss/07-orquestacion.html#07-lab-2

## Intención: declarar el estado deseado y dejar que el sistema llegue

Hasta aquí, el orquestador trabaja con **pasos**: haz esto, después esto, y si falla, deshaz aquello. Hay otra forma de pensar el mismo problema, que gana terreno en las redes y en la nube: decirle al sistema **cómo tiene que quedar** y dejar que él encuentre los pasos. A esa forma se le llama **declarativa** (*declarative*), por oposición a la de pasos, que se llama **imperativa** (*imperative*), y a lo que se declara, **intención** (*intent*).

La intención del alta de Carmen se podría escribir así, sin un solo verbo:

```
servicio: internet-OS-77120
  acceso:   OLT-NORTE-1 0/5/3, ONT 5, serie EJMP0002D214, estado activo
  sesion:   linea OLT-NORTE-1 xpon 0/5/3:5, politica PLAN-500 (500/250 Mbps)
  equipo:   perfil hogar-500-voz en el ACS
  voz:      (02) 555-0148, registrada
```

Un sistema basado en intención trabaja en un lazo que no termina: **observa** cómo está la red, **compara** con lo declarado y, si hay diferencia, **actúa** para cerrarla. Después vuelve a observar. A ese lazo se le llama **reconciliación** (*reconciliation*). Es lo mismo que hace un termostato: no le dices «prende la calefacción veinte minutos», le dices «quiero 21 grados», y él prende y apaga según lo que mide.

*Diagrama: **El lazo de reconciliación.** En el centro, un círculo de tres flechas: observar la red, comparar con la intención y actuar sobre la diferencia. Arriba, la intención declarada del servicio de Carmen. Abajo, la red con sus tres sistemas. A la derecha, dos ejemplos de diferencia que el lazo detecta y corrige: la cuenta del RADIUS que todavía no existe (se crea) y un técnico que cambió a mano el perfil de la ONT en la OLT (se vuelve al perfil declarado). A la izquierda, en gris, el estilo de pasos para comparar: una lista con un principio y un fin.* ([ver el diagrama](https://aaramirez.github.io/oss/07-orquestacion.html#07-diagrama-5))

La intención tiene ventajas grandes. Es **idempotente por naturaleza**: declarar dos veces lo mismo no cambia nada. Se **cura sola**: si alguien cambia algo a mano o un equipo se reinicia y pierde una configuración, el lazo lo nota y lo corrige, sin que exista una orden para eso. Y no necesita compensación en el sentido de la saga: si la intención cambia, el sistema calcula qué sobra y qué falta. El ejemplo más conocido fuera de las telecomunicaciones es **Kubernetes**, el sistema de código abierto que administra aplicaciones en la nube: se le declara cuántas copias de un programa tienen que estar corriendo, y él las mantiene.

También tiene límites. No todo se puede observar: el RADIUS sabe si la cuenta existe, pero nadie puede «observar» si el técnico ya pasó por la casa. Los pasos que tienen orden de verdad (instalar antes de activar) siguen necesitando un flujo. Y si la intención está mal escrita, el sistema la cumple con la misma obstinación. Por eso, en la práctica, los operadores combinan los dos estilos: **flujos de pasos para el camino de la orden y lazos de intención para mantener el estado de la red**. El capítulo 12 vuelve sobre la intención cuando habla de redes que se corrigen solas.

## Trazabilidad: seguir una orden por todos los sistemas

Cuando Lucía recibe la llamada de un cliente que dice «me instalaron ayer y no navego», la primera pregunta es en qué paso quedó su orden, y la segunda, qué le dijo cada sistema. Para responderlas hace falta **trazabilidad** (*traceability*): poder seguir una orden por todos los sistemas que tocó, en orden, con lo que pidió y lo que recibió en cada uno.

La herramienta básica es un **identificador de correlación** (*correlation ID*): un número que viaja con cada pedido que el orquestador hace en nombre de una orden. Si cada pedido al RADIUS, a la OLT y al ACS lleva `OS-77120`, cualquiera puede buscar ese número en los registros de cada sistema y armar la historia completa. Sin él, hay que cruzar horas y direcciones a ojo.

Los sistemas modernos van un paso más allá con la **traza distribuida** (*distributed tracing*): cada pedido lleva un identificador de la traza completa y otro de la parte que lo originó, y cada sistema que lo recibe registra cuánto tardó y a quién llamó después. Juntando esos registros se dibuja la orden como una línea de tiempo con todas sus ramas. Para que funcione entre sistemas de distintos fabricantes, el W3C, el consorcio que publica las normas de la web, definió **Trace Context**: una cabecera HTTP llamada `traceparent` con un formato fijo.

La historia que reconstruye la trazabilidad para el alta de Carmen se ve así:

| Hora | Paso | Sistema | Resultado |
|---|---|---|---|
| 10:58:12 | Cierre de campo recibido: serie `EJMP0002D214`, −21,4 dBm | Fuerza de campo | Aceptado |
| 10:58:14 | Activar ONT 5 en `0/5/3` | `OLT-NORTE-1` | Ocupada: reintento en 2 s |
| 10:58:16 | Activar ONT 5 en `0/5/3` | `OLT-NORTE-1` | Hecho |
| 10:58:17 | Perfil `hogar-500-voz` | ACS | Hecho |
| 10:58:17 | Línea `OLT-NORTE-1 xpon 0/5/3:5`, política `PLAN-500` | RADIUS | Hecho |
| 11:03:40 | Verificar: ONT en línea, sesión en `BNG-NORTE-1`, equipo configurado | OLT, BNG, ACS | Hecho |
| 11:04:02 | Orden completa | Gestor de órdenes | Aviso al BSS |

### Práctica (en la terminal): Manda un pedido con su identificador de traza

El sitio público **httpbin.org** devuelve, en formato JSON, las cabeceras que recibió: sirve para ver qué viaja con un pedido sin molestar a nadie. Vas a mandarle un pedido con una cabecera `traceparent` de W3C Trace Context y otra con el número de orden, como haría un orquestador.

```
# Windows (PowerShell)
curl.exe -s https://httpbin.org/headers -H "traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01" -H "X-Orden: OS-77120"
curl.exe -s https://httpbin.org/headers -H "traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-b7ad6b7169203331-01" -H "X-Orden: OS-77120"

# macOS y Linux
curl -s https://httpbin.org/headers -H "traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01" -H "X-Orden: OS-77120"
curl -s https://httpbin.org/headers -H "traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-b7ad6b7169203331-01" -H "X-Orden: OS-77120"
```

1. En la respuesta del primer pedido, busca `Traceparent` y `X-Orden`: llegaron tal como las mandaste.
2. Separa el valor de `traceparent` por los guiones: son cuatro partes. La primera es la versión (`00`), la segunda el identificador de la traza (32 caracteres), la tercera el de este pedido en particular (16 caracteres) y la última unas banderas (`01`).
3. Compara los dos pedidos: la segunda parte es igual y la tercera cambia.

**Qué observar:** los dos pedidos pertenecen a la misma traza, la del alta de Carmen, pero son dos pasos distintos: uno podría ser el pedido a la OLT y otro el pedido al RADIUS. Cada sistema que recibe un pedido así registra los dos identificadores, y con eso una herramienta de trazas reconstruye el árbol completo de la orden. `httpbin.org` es un servicio de prueba que comparte mucha gente: úsalo solo para consultas como esta.

## Ejemplos del mercado: proyectos de código abierto y motores de flujo genéricos

Ningún operador escribe su orquestador desde cero. Elige entre tres familias, y muchas veces las combina. Estos son ejemplos públicos del mercado, no una recomendación.

**Proyectos de código abierto de la industria de telecomunicaciones.** **ONAP** (*Open Network Automation Platform*, plataforma abierta de automatización de redes), alojado por la Linux Foundation, es una plataforma completa de orquestación y automatización nacida de operadores grandes; su componente de orquestación de servicios recibe órdenes y las descompone en tareas de red. **OSM** (*Open Source MANO*), alojado por el ETSI, el organismo europeo de normas de telecomunicaciones, se concentra en orquestar funciones de red que corren como software, la llamada **virtualización de funciones de red** (*Network Functions Virtualisation*, NFV). Los dos son proyectos grandes, pensados para operadores con equipos de ingeniería propios.

**Motores de flujo genéricos.** Sirven para cualquier proceso, no solo de telecomunicaciones. **Camunda** ejecuta diagramas BPMN como los de la práctica; **Temporal** ejecuta flujos escritos como código, con ejecución durable; **Conductor**, nacido en Netflix, organiza tareas de microservicios. Un operador que elige este camino escribe sus propios flujos y adaptadores sobre el motor. **Apache Airflow**, muy conocido, es un caso aparte: está pensado para procesos por lotes y de datos, no para órdenes que esperan días a un técnico.

**Productos comerciales de OSS.** Los grandes proveedores de software para operadores venden suites con gestor de órdenes, catálogo, inventario y orquestador integrados, con adaptadores ya hechos para los equipos más comunes. Para operadores medianos y pequeños de fibra, en cambio, es frecuente que la orquestación viva dentro de una plataforma de gestión más amplia, o en el gestor de OLT, con flujos más simples.

La pregunta para elegir no es cuál es mejor, sino **cuánto del problema ya resuelve**: un motor genérico da la ejecución durable, los temporizadores y los reintentos, pero no sabe qué es una ONT; un producto de la industria trae el modelo de servicios y los adaptadores, pero hay que adaptarse a su forma de ver la red. El capítulo 12 vuelve sobre esta decisión de comprar o construir.

> **Un caso real.** Un operador FTTH de la región tenía el alta automatizada con un programa que llamaba a la OLT, al RADIUS y al ACS uno detrás de otro, sin guardar el estado entre pasos. Funcionaba casi siempre. Los problemas aparecían en los bordes: cuando el servidor se reiniciaba en medio de una tanda de altas, nadie sabía qué órdenes habían quedado a medias; cuando el RADIUS tardaba, el programa reintentaba y algunos clientes terminaban con dos cuentas; y cuando un paso fallaba, la ONT quedaba activa sin cuenta. La migración a un motor de flujo con ejecución durable resolvió lo primero; hacer idempotente cada paso, con el número de orden como clave, resolvió lo segundo; y escribir la compensación de cada paso, lo tercero. Lo que más valoró el equipo de atención fue otra cosa: poder ver, para cada orden, la lista de pasos con su resultado.

> **En la práctica.** Si trabajas en atención o en la bandeja, el número de orden es la llave de todo: con él se encuentra la historia en cada sistema. Si ves que un cliente tiene «dos de algo» (dos cuentas, dos perfiles, dos direcciones), sospecha de un reintento no idempotente y repórtalo con el número de orden. Si diseñas flujos, escribe la compensación de cada paso al mismo tiempo que el paso, y pon al final todo lo que no se puede deshacer. Y si operas la red, recuerda que un cambio a mano sobre un servicio gestionado por intención será deshecho por el lazo de reconciliación: el lugar para cambiarlo es la intención.

El alta de Carmen se ejecutó en una instancia de «Alta FTTH v7», con un reintento en la OLT, el ACS y el RADIUS en paralelo y una verificación antes del aviso al BSS. Si algo hubiera fallado, el orquestador habría vuelto la red al punto seguro. Lo que te llevas de este capítulo: **todo paso que se hace debe poder repetirse sin daño y deshacerse si el siguiente falla.**

### Pruébate

- **¿Qué tres cosas garantiza un motor de flujo que un programa común no?**
  Respuesta: Que recuerda dónde iba cada orden aunque el servidor se reinicie (ejecución durable), que sabe esperar eventos o plazos largos sin gastar recursos (temporizadores y esperas) y que separa el qué (el flujo) del quién (los trabajadores que hablan con cada sistema).
- **¿Qué diferencia hay entre orquestar y coreografiar?**
  Respuesta: Al orquestar, un director central conoce el plan y le dice a cada sistema qué hacer; al coreografiar, no hay director: cada sistema reacciona a eventos de otros y publica los suyos. Los operadores suelen orquestar el proceso de la orden y coreografiar en sus bordes.
- **En una saga, ¿en qué orden se ejecutan las compensaciones y hasta dónde llegan?**
  Respuesta: En orden inverso al de los pasos que terminaron, y hasta el último punto seguro desde donde se puede retomar; solo si la orden se cancela llegan hasta el principio y liberan todo.
- **¿Por qué los pasos que no se pueden deshacer, como avisar al cliente, van al final?**
  Respuesta: Porque no tienen compensación: si se hicieran antes de un paso que puede fallar, no habría forma de volver atrás. Al ponerlos después del último paso que puede fallar, la orden ya no necesita deshacerse.
- **Si se pierde la respuesta del RADIUS, ¿por qué el reintento puede crear una segunda cuenta y cómo lo evita una clave de idempotencia?**
  Respuesta: Porque el RADIUS sí creó la cuenta, pero el orquestador no lo sabe y la pide otra vez. Con una clave única y estable por paso, el RADIUS reconoce el pedido repetido y devuelve el resultado guardado sin crear nada.
- **¿Qué hace un lazo de reconciliación?**
  Respuesta: Observa el estado real de la red, lo compara con la intención declarada y actúa para cerrar la diferencia, una y otra vez, como un termostato.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué decía el artículo «Sagas» de Héctor García-Molina y Kenneth Salem de 1987, y para qué problema de las bases de datos se escribió?
   Pista: busca «Sagas Garcia-Molina Salem 1987».
2. ¿Qué es el teorema CAP y qué dice sobre los sistemas repartidos en varias máquinas cuando la red entre ellas falla?
   Pista: busca «teorema CAP Brewer».
3. ¿Qué es la entrega «al menos una vez» y la entrega «exactamente una vez» en un sistema de mensajería, y por qué la segunda es tan difícil?
   Pista: busca «at-least-once exactly-once delivery».
4. ¿Qué es un disyuntor (*circuit breaker*) en el software y qué problema de los reintentos resuelve?
   Pista: busca «circuit breaker pattern».
5. ¿Qué es OpenTelemetry y qué relación tiene con W3C Trace Context?
   Pista: busca «OpenTelemetry tracing».

### Para saber más

- [El orquestador: cómo una orden se vuelve configuración, capítulo 38 de Cómo funciona un telco](https://aaramirez.github.io/telco/38-el-orquestador.html) · lectura
- [Pattern: Saga (microservices.io, inglés)](https://microservices.io/patterns/data/saga.html) · lectura
- [Business Process Model and Notation (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Business_Process_Model_and_Notation) · lectura
- [Trace Context (W3C, inglés)](https://www.w3.org/TR/trace-context/) · norma
- [The Idempotency-Key HTTP Header Field (IETF, borrador, inglés)](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/) · norma
- [ONAP, Open Network Automation Platform (inglés)](https://www.onap.org/) · referencia
