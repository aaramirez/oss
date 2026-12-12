---
titulo: "La orden de servicio: del pedido comercial a las tareas técnicas"
curso: "OSS: los sistemas que operan la red"
posicion: "Capítulo 06 de 12"
url: https://aaramirez.github.io/oss/06-orden-de-servicio.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La orden de servicio: del pedido comercial a las tareas técnicas

*El pedido de Carmen entra al OSS como una línea: «Hogar 500 + Voz». Sale como una docena de tareas en cuatro sistemas, una cita y un técnico. Este capítulo muestra cómo se parte el pedido, en qué orden se ejecuta, qué ve el cliente mientras tanto y qué pasa con las órdenes que se traban.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/oss/06-orden-de-servicio.html.

El jueves a media mañana, Carmen llama al centro de atención de Fibra Ejemplo. Contrató la noche anterior y quiere saber si de verdad la visitan el viernes. La atiende Lucía, que escribe el número de cliente y ve en su pantalla una línea de tiempo: «Pedido recibido, miércoles 20:05 · Recursos reservados, miércoles 20:05 · Instalación agendada: viernes de 9 a 12 · Técnico asignado: pendiente». Lucía le contesta en diez segundos: «Sí, el viernes entre las 9 y las 12. Mañana temprano le llega un mensaje con el nombre del técnico».

Esa línea de tiempo no la escribió nadie a mano. La arma el **gestor de órdenes** (*service order management*), la pieza del OSS que recibe el pedido del BSS, lo parte en tareas, decide en qué orden se hacen, sigue cada una y avisa de cada paso. Cuando todo sale bien, nadie se acuerda de él. Cuando algo se traba, es el que sabe exactamente dónde y por qué.

Este capítulo abre ese trabajo. Toma el pedido de Carmen tal como sale del BSS y lo sigue hasta el último aviso, pasando por la descomposición, el plan de ejecución, los estados, las órdenes que caen y los cambios a mitad de camino. Lo que pasa dentro de cada paso técnico es tema de los capítulos 7, 8 y 9.

> **Imagínalo así.** Piensa en una organizadora de bodas. Los novios le piden una sola cosa: «una boda para cien personas el 12 de abril». Ella la parte en encargos: el salón, la comida, la música, las flores, las invitaciones. Sabe que hay un orden: no se encarga la comida sin saber en qué salón, ni se imprimen las invitaciones sin la dirección del salón. Les cuenta a los novios cada avance: «salón confirmado», «menú elegido». Cuando el florista cancela, no se entera la novia el día de la boda: la organizadora tiene una lista de problemas y los resuelve uno por uno. Y si a mitad de camino los novios dicen «mejor ciento veinte», sabe qué encargos cambian y cuáles ya no se pueden tocar.

## Recibir el pedido del BSS por una API de pedidos de servicio

En el BSS, lo que compró Carmen es un **pedido de producto** (*product order*), el `PC-48213`: un plan con precio, una promoción y una fecha de inicio de cobro. El BSS no sabe nada de puertos ni de equipos, y no debe saberlo. Lo que hace es traducir el producto en los **servicios** que lo componen, según el catálogo que se vio en el capítulo 2, y mandarle al OSS una **orden de servicio** (*service order*) por la API **TMF641** (*Service Ordering*, pedidos de servicio) del TM Forum. Una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) es la puerta por la que un programa le pide algo a otro, con reglas fijas sobre qué se pide y qué se contesta.

Resumida, la orden que llegó al OSS a las 20:05 del miércoles es esta:

```
POST /serviceOrdering/v4/serviceOrder
{
  "externalId": "PC-48213",
  "requestedCompletionDate": "2025-12-03T12:00:00-04:00",
  "relatedParty": [ { "role": "cliente", "id": "48214", "name": "Carmen Díaz" } ],
  "serviceOrderItem": [
    { "id": "1", "action": "add",
      "service": { "serviceSpecification": { "id": "CFS-INTERNET-RES", "version": "3" },
                   "serviceCharacteristic": [ { "name": "velocidadBajada", "value": "500 Mbps" },
                                              { "name": "velocidadSubida", "value": "250 Mbps" } ],
                   "place": [ { "role": "instalacion", "id": "DIR-ACA-14-214" } ] } },
    { "id": "2", "action": "add",
      "service": { "serviceSpecification": { "id": "CFS-VOZ-RES", "version": "2" } },
      "serviceOrderItemRelationship": [ { "relationshipType": "dependency",
                                          "orderItem": { "itemId": "1" } } ] }
  ]
}
```

Tres detalles valen la pena. El `externalId` es el número del pedido en el BSS: con él, cualquiera puede ir de un sistema al otro. Cada línea (*order item*) pide un servicio con una **acción** (*action*): `add` para agregar, `modify` para cambiar y `delete` para dar de baja. Y la línea de voz declara una **dependencia** (`dependency`) de la línea 1: no se empieza hasta que el Internet esté hecho, porque no hay teléfono sin acceso.

### Lo primero: validar y contestar rápido

Antes de hacer nada en la red, el gestor de órdenes **valida** (*validates*) lo que recibió. Las comprobaciones son de sentido común, pero se hacen todas, siempre, en milisegundos:

- **Forma**: que estén todos los campos obligatorios y con el tipo correcto.
- **Catálogo**: que `CFS-INTERNET-RES` versión 3 exista y esté vigente.
- **Lugar**: que `DIR-ACA-14-214` sea una dirección conocida y que tenga una reserva de factibilidad viva (capítulo 5).
- **Duplicados**: que no haya otra orden con el mismo `externalId`. Si el BSS mandó dos veces el mismo pedido porque se cortó la red a mitad de la respuesta, el OSS no crea dos órdenes: devuelve la que ya tenía.

Si todo está bien, el OSS contesta con un código **HTTP** `201` (*Created*, creada; HTTP es *Hypertext Transfer Protocol*, el protocolo de la web) y la orden con su número propio, `OS-77120`, en estado `acknowledged` (recibida). Si algo falla, contesta con un error y un motivo legible, y la orden queda `rejected` (rechazada) sin haber tocado nada. Lo importante es que **contesta enseguida**: el alta va a tardar días, pero el BSS no puede quedarse esperando con la conexión abierta. Desde ese momento, el OSS le irá contando las novedades por su cuenta.

*Diagrama: **La conversación entre el BSS y el gestor de órdenes.** Dos participantes y, al costado, el resto del OSS; el tiempo corre hacia abajo. ① El BSS manda la orden con un `POST` y ② recibe en milisegundos un `201` con la orden `OS-77120` en estado `acknowledged`. Después la conversación se da vuelta: es el OSS el que avisa, con eventos que el BSS escucha. ③ «La orden pasó a `inProgress`». ④ Hito: «instalación agendada». ⑤ Hito: «técnico en camino». ⑥ Hito: «servicio activo», y ⑦ «la orden pasó a `completed`». Cada evento recibe un «recibido» del BSS. A la izquierda, la hora de cada mensaje: milisegundos entre los primeros, un día y medio en el medio, minutos al final.* ([ver el diagrama](https://aaramirez.github.io/oss/06-orden-de-servicio.html#06-diagrama-1))

Esa forma de trabajar, contestar rápido y avisar después, se llama **asíncrona** (*asynchronous*): quien pide no se queda esperando el resultado, sino que lo recibe cuando está listo. Los avisos son **eventos** (*events*), mensajes cortos que dicen «esto cambió», y el BSS los recibe porque se **suscribió** (*subscribed*) a ellos: le dijo al OSS a qué dirección mandarlos. Con esos eventos el BSS actualiza la pantalla de Lucía, le manda un mensaje a Carmen y, al final, empieza a cobrar.

## Descomponer en órdenes de servicio y de recurso

La orden `OS-77120` dice qué quiere el cliente, no cómo se hace. El primer trabajo del gestor es **descomponerla** (*decompose*): partirla en piezas cada vez más técnicas, hasta llegar a tareas que un sistema concreto sabe ejecutar. Para eso usa el catálogo de servicios del capítulo 2, que tiene la receta de cada servicio.

La descomposición baja por los mismos pisos que ordenan todo el curso:

- **Servicios orientados al cliente** (**CFS**, *Customer Facing Services*): los dos que pidió el BSS, Internet de 500/250 y voz.
- **Servicios orientados al recurso** (**RFS**, *Resource Facing Services*): lo que la red tiene que montar para que existan. El Internet necesita un **acceso óptico** (la ONT conectada y registrada en su puerto PON), una **sesión de banda ancha** (la cuenta y el perfil de velocidad que el **BNG**, *Broadband Network Gateway*, puerta de enlace de banda ancha, aplica al tráfico de Carmen) y la **configuración del equipo** de la casa. La voz necesita un **servicio de voz** con su número y su registro en la plataforma de telefonía.
- **Órdenes de recurso** (*resource orders*), por la API **TMF652** (*Resource Ordering*): confirmar el puerto 6 de la `NAP-ACA-14` y el ONU-ID 5 del puerto `0/5/3`, que estaban reservados; asignar el perfil de 500/250 en la **OLT** (*Optical Line Terminal*, terminal de línea óptica); crear la cuenta en el **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios), que autoriza la conexión; preparar el perfil en el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración), que configura el equipo de la casa, y activar el número `(02) 555-0148`.
- **Orden de trabajo** (*work order*), por la API **TMF697** (*Work Order*), con su **cita** (*appointment*) por la **TMF646** (*Appointment*): la visita de un técnico para tender la acometida e instalar la ONT. Es la única tarea que hace una persona.

*Diagrama: **El pedido de Carmen, piso por piso.** Un árbol que crece hacia abajo. Arriba, en naranja, el pedido de producto `PC-48213` del BSS, «Hogar 500 + Voz». Debajo, en violeta, la orden de servicio `OS-77120` con sus dos servicios para el cliente: Internet 500/250 y voz. Más abajo, los servicios para la red: acceso óptico, sesión de banda ancha, configuración del equipo y servicio de voz. En el último piso, en azul, las órdenes de recurso, cada una con el sistema que la ejecuta (inventario, OLT, RADIUS, ACS, plataforma de voz), y en verde la orden de trabajo con su cita, la única que va a la calle. A la izquierda de cada piso, su nombre y la API del TM Forum que se usa para pedirlo.* ([ver el diagrama](https://aaramirez.github.io/oss/06-orden-de-servicio.html#06-diagrama-2))

Una línea del pedido se volvió diez tareas en cinco sistemas y una persona. Esa proporción es normal, y explica por qué el gestor de órdenes existe: nadie debería coordinar eso a mano, y el BSS no debería saber que existe. Si mañana Fibra Ejemplo cambia de marca de OLT, la receta del catálogo cambia, pero el pedido que manda el BSS queda igual.

La descomposición también decide **qué no hacer**. Si Carmen ya tuviera Internet y solo agregara la voz, la receta vería que el acceso óptico ya existe y generaría solo las tareas de voz. Para eso el gestor consulta el **inventario de servicios** (capítulo 4): compara lo que se pide con lo que el cliente ya tiene, y ordena solo la diferencia.

## Dependencias y plan de ejecución: qué va primero

Con las tareas sobre la mesa, falta el orden. Algunas tareas **dependen** (*depend*) de otras: no se puede activar la ONT en la OLT antes de que el técnico la conecte, y no tiene sentido avisarle al BSS que el servicio está activo antes de comprobarlo. Otras son **independientes** y pueden ir al mismo tiempo: la cuenta del RADIUS y el perfil del ACS no se necesitan entre sí.

El resultado se dibuja como un **grafo de dependencias** (*dependency graph*): cada tarea es un punto, y una flecha de A a B dice «B no puede empezar hasta que A termine». Como ninguna tarea puede depender, aunque sea dando la vuelta, de sí misma, el grafo no tiene ciclos; los matemáticos lo llaman **grafo acíclico dirigido** (*directed acyclic graph*, DAG). Del grafo sale el **plan de ejecución** (*execution plan*): una secuencia de rondas, donde cada ronda tiene las tareas que ya pueden correr.

Para el alta de Carmen, el plan queda así:

1. Confirmar los recursos reservados (puerto, ONU-ID y número).
2. Al mismo tiempo, agendar la visita y **pre-registrar** la ONT en la OLT: dejar el puerto `0/5/3` esperando un equipo, para que la OLT lo reconozca apenas se conecte.
3. Instalar en la casa (la visita del técnico).
4. Activar el servicio en la OLT con la serie real que trajo el técnico.
5. Al mismo tiempo, crear la cuenta en el RADIUS y el perfil en el ACS.
6. Verificar el servicio de punta a punta.
7. Avisar al BSS que la orden está completa.

*Diagrama: **El grafo del alta y su camino crítico.** Nueve tareas como cajas, de izquierda a derecha, unidas por flechas de dependencia. Las cajas apiladas en la misma columna pueden correr al mismo tiempo: la agenda y el pre-registro en la OLT; la cuenta del RADIUS y el perfil del ACS. Debajo de cada caja, cuánto tarda: segundos para las tareas de sistema, más de un día para esperar la cita y una hora para la instalación. La línea gruesa naranja marca el camino crítico, el que define cuánto dura toda la orden: pasa por la cita y la visita. Acelerar la cuenta del RADIUS no adelanta a Carmen ni un minuto.* ([ver el diagrama](https://aaramirez.github.io/oss/06-orden-de-servicio.html#06-diagrama-3))

En el grafo aparece una idea que ordena las prioridades: el **camino crítico** (*critical path*), la cadena de tareas dependientes que más tarda. Cuánto dura la orden lo decide ese camino y nada más. En un alta de fibra el camino crítico casi siempre pasa por la cita: las tareas de sistema suman segundos, la espera hasta la visita suma horas o días. Por eso los operadores que quieren instalar más rápido trabajan sobre la agenda y las cuadrillas (capítulo 9), no sobre la velocidad del RADIUS.

El plan no lo inventa el gestor cada vez: viene en la receta del catálogo, junto con la descomposición, y está **versionado** como ella. Lo que sí hace el gestor en cada orden es recortarlo: si una tarea no aplica, la saca, y si una nueva aparece, la encaja según sus dependencias. Mira qué pasa si alguien cambia el orden.

> **Laboratorio interactivo: Plan de ejecución**
>
> Mira el grafo de dependencias del alta de Carmen. Sube y baja las tareas en la lista para cambiar el orden en que se ejecutan y aprieta «Ejecutar»: cada tarea que corre antes que algo que necesita queda marcada, con lo que pasaría en la red. Mira también cuánto dura la orden si todo va en fila y cuánto si se aprovecha lo que puede ir en paralelo.
>
> El número sobre cada caja del grafo es su turno en la lista. Una flecha roja punteada es una dependencia rota: la tarea de la derecha corre antes que la de la izquierda.
>
> Se usa en la página: https://aaramirez.github.io/oss/06-orden-de-servicio.html#06-lab-1

### Práctica (en la terminal): Calcula un plan de ejecución con Python

**Python**, el lenguaje de programación, trae desde su versión 3.9 un módulo llamado `graphlib` que hace exactamente lo que hace el gestor de órdenes con un grafo: lo recorre en rondas y avisa si hay un ciclo. Guarda el programa como `plan.py`; no se conecta a nada.

```
from graphlib import TopologicalSorter, CycleError

# cada tarea, con las tareas que necesita terminadas antes
alta = {
    "reservar recursos": [],
    "agendar visita": ["reservar recursos"],
    "preparar ONT en la OLT": ["reservar recursos"],
    "instalar en la casa": ["agendar visita"],
    "activar en la OLT": ["preparar ONT en la OLT", "instalar en la casa"],
    "cuenta en el RADIUS": ["activar en la OLT"],
    "perfil en el ACS": ["activar en la OLT"],
    "verificar el servicio": ["cuenta en el RADIUS", "perfil en el ACS"],
    "avisar al BSS": ["verificar el servicio"],
}

plan = TopologicalSorter(alta)
plan.prepare()
ronda = 1
while plan.is_active():
    listas = plan.get_ready()
    print("Ronda", ronda, ":", " | ".join(listas))
    plan.done(*listas)
    ronda += 1

# un error de diseño: la reserva espera a la verificación
alta["reservar recursos"] = ["verificar el servicio"]
try:
    list(TopologicalSorter(alta).static_order())
except CycleError as e:
    print("Plan imposible, hay un ciclo:", " -> ".join(e.args[1]))
```

```
# Windows (PowerShell)
python plan.py

# macOS y Linux
python3 plan.py
```

1. Mira las siete rondas: en la segunda y en la quinta aparecen dos tareas juntas, separadas por `|`. Son las que pueden ir en paralelo.
2. Lee la última línea: el programa encontró un ciclo y lo muestra completo, de la reserva a la reserva.
3. Agrega una tarea nueva, por ejemplo `"activar el número de voz": ["reservar recursos"]`, y haz que `"verificar el servicio"` también la necesite. Vuelve a correrlo y mira en qué ronda queda.

**Qué observar:** con solo declarar qué necesita cada tarea, el orden sale solo; nadie tuvo que escribirlo. Así trabajan los gestores de órdenes y los motores de flujo del capítulo 7. Y un ciclo no es un plan lento: es un plan imposible, porque ninguna tarea del ciclo puede empezar nunca. Si la orden de tu versión de Python muestra las tareas de una ronda en otro orden, no importa: dentro de una ronda no hay orden.

## Estados e hitos que ve el BSS y el cliente

Mientras se ejecuta, la orden tiene un **estado** (*state*), y el BSS lo conoce siempre. La TMF641 fija la lista, para que todos los sistemas usen las mismas palabras:

| Estado | Qué quiere decir |
|---|---|
| `acknowledged` | Recibida y validada; todavía no empezó |
| `rejected` | Rechazada en la validación; no se tocó nada |
| `inProgress` | En ejecución |
| `pending` | Esperando algo de afuera, como que el cliente confirme una cita |
| `held` | Detenida por un problema que alguien tiene que resolver |
| `completed` | Terminada: el servicio funciona |
| `failed` | Terminó mal y no se pudo completar nada |
| `partial` | Terminó con algunas líneas hechas y otras no: por ejemplo, Internet sí y voz no |
| `assessingCancellation`, `pendingCancellation`, `cancelled` | Los tres pasos de una cancelación, de los que habla la penúltima sección |

*Diagrama: **Los estados de una orden de servicio.** Las cajas son los estados de la TMF641 y las flechas, los cambios posibles. El camino feliz va de izquierda a derecha por arriba: `acknowledged`, `inProgress`, `completed`. Desde `acknowledged` se puede ir a `rejected`. Desde `inProgress` se baja a `pending` cuando se espera al cliente y a `held` cuando hay un problema, y desde los dos se vuelve a `inProgress`. Al final, tres salidas: `completed` en verde, `partial` en naranja y `failed` en rojo. Abajo, la rama de la cancelación, que puede salir de casi cualquier estado anterior al final.* ([ver el diagrama](https://aaramirez.github.io/oss/06-orden-de-servicio.html#06-diagrama-4))

Los estados sirven para los sistemas, pero dicen poco a una persona: «`inProgress`» puede ser «esperando la cita del viernes» o «la OLT está respondiendo ahora mismo». Por eso, además de los estados, el gestor publica **hitos** (*milestones*): eventos con nombre de negocio que marcan un avance que le importa a alguien. Para un alta de Fibra Ejemplo son seis:

1. **Pedido recibido**: la orden se validó.
2. **Recursos asegurados**: el puerto, el ONU-ID y el número están reservados.
3. **Instalación agendada**: con fecha y franja horaria.
4. **Técnico en camino**: la cuadrilla salió hacia la casa.
5. **Instalado**: la ONT está conectada y con luz.
6. **Servicio activo**: la red confirmó que todo funciona.

Cada hito tiene un dueño que lo espera. El tercero dispara el mensaje de confirmación a Carmen; el cuarto, el aviso con el nombre de Jorge, el técnico, y la hora estimada; el sexto, el inicio del cobro en el BSS y la encuesta de satisfacción. Lucía, en atención, ve los seis en su pantalla, y por eso pudo contestar en diez segundos.

Hay un séptimo aviso que no es un hito, sino una alarma: **en riesgo** (*jeopardy*), que la TMF641 también define como evento propio. Lo emite el gestor cuando, con lo que sabe, la orden probablemente no llegue a la fecha comprometida: la cita se reagendó dos veces, la instalación lleva un día detenida o el camino crítico ya pasa la fecha. Llega antes del incumplimiento, no después, para que alguien actúe a tiempo.

## Fallout: la orden que cae a una bandeja manual

No todas las órdenes terminan solas. Algunas se traban en un paso que el sistema no sabe resolver: la OLT no encuentra la ONT, la dirección no aparece, el técnico encontró el puerto ocupado. A esas órdenes la industria las llama **fallout** (literalmente, «lo que se cae»): órdenes que salen del camino automático y caen a una **bandeja** (*queue*, cola) donde una persona las resuelve.

El fallout no es un fracaso del sistema: es su válvula de seguridad. Un gestor que no tuviera bandeja tendría dos malas opciones ante un problema que no entiende: seguir adelante y dejar el servicio a medias, o rendirse y dejar al cliente sin nada. La bandeja es la tercera opción: **detener, explicar y pedir ayuda**.

Para que una bandeja funcione, cada orden que cae tiene que llegar con tres cosas:

- **En qué paso cayó** y en qué estado quedaron los pasos anteriores: qué se hizo y qué no.
- **El motivo**, con un **código de causa** (*reason code*) de una lista fija, más el detalle técnico: «`OLT-NORTE-1` responde: ONT `EJMP0002E351` no detectada en `0/5/3`; detectada `EJMP0002E531`».
- **Las acciones posibles**: reintentar el paso, corregir un dato y seguir, devolver a campo, cancelar.

Las causas se repiten mucho más de lo que parece. En casi cualquier operador, la mayoría de las órdenes caídas se explican por un puñado de motivos: datos mal cargados en la venta, inventario que no coincide con la calle, datos del cierre de campo con errores, y sistemas que no contestaron a tiempo. Contar las causas convierte la bandeja de un lugar donde se apagan incendios en una lista de arreglos: si un tercio de las órdenes cae por direcciones mal escritas, lo que hay que mejorar es el formulario de venta, no contratar más gente para la bandeja.

El indicador que se mira es la **tasa de fallout** (*fallout rate*): de cada cien órdenes, cuántas necesitaron una mano humana. Su opuesto, el porcentaje que pasa sin que nadie la toque, se llama **flujo directo** (*flow-through*), y es el número que los operadores quieren subir año a año.

> **Laboratorio interactivo: Bandeja de fallout**
>
> Ocho órdenes de Las Acacias cayeron a la bandeja esta mañana. Lee el motivo de cada una y elige qué hacer. Después de cada decisión verás si era la acción correcta y a qué causa pertenece. Al final, mira el gráfico con las causas de todas las órdenes caídas del mes: ¿qué arreglarías primero?
>
> Se usa en la página: https://aaramirez.github.io/oss/06-orden-de-servicio.html#06-lab-2

> **Un caso real.** Un operador FTTH de la región tenía una bandeja de fallout que crecía cada mes, y la respuesta había sido sumar personas para vaciarla. Cuando empezaron a registrar el código de causa de cada orden resuelta, apareció un patrón: casi la mitad de las órdenes caídas venían de dos causas que no tenían nada de técnico. Una era la dirección cargada a mano por el vendedor, con abreviaturas que el sistema no reconocía. La otra era el número de serie de la ONT tecleado por el técnico al cerrar, con dígitos invertidos. La solución fue llevar las dos al origen: un buscador de direcciones en el formulario de venta, que solo deja elegir direcciones del catálogo, y la lectura del código de barras de la ONT con la cámara de la app del técnico. La bandeja se redujo a una fracción, y las personas que la atendían pasaron a ocuparse de las causas que de verdad necesitaban criterio.

## Cambios y cancelaciones a mitad de camino

El jueves por la tarde, después de hablar con Lucía, Carmen lo piensa mejor: su hijo juega en línea y prefiere el plan de 1.000 megas. Vuelve a llamar. La orden `OS-77120` todavía no se instaló. ¿Qué pasa?

Un cambio a mitad de camino se resuelve de una de dos maneras, y cada operador elige la suya:

- **Revisar la orden en curso.** El BSS manda un cambio sobre la misma orden y el gestor compara lo nuevo con lo viejo: la velocidad cambia, el puerto no, la voz no. Solo se rehacen las tareas afectadas: el perfil de la OLT, la cuenta del RADIUS y, antes que nada, una nueva consulta de factibilidad, porque 1.000 megas tienen una regla propia (capítulo 5). Es lo más fino, y lo más difícil de programar bien.
- **Cancelar y volver a pedir.** Se cancela la orden vieja, se liberan sus recursos y se crea una orden nueva con el plan de 1.000. Es más simple, pero tiene un riesgo: entre la liberación y la nueva reserva, el puerto de Carmen podría quedar libre y llevárselo otra venta.

En los dos casos hay un concepto que manda: el **punto de no retorno** (*point of no return*), el paso después del cual cancelar ya no es deshacer sino hacer algo nuevo. Antes de la visita, cancelar es barato: se liberan las reservas y se anula la cita. Después de la instalación, la ONT ya está en la pared y la acometida tendida; cancelar implica recuperar el equipo. Y después de la activación ya no hay nada que cancelar: el servicio existe, y lo que corresponde es una orden de baja, con su propio camino (capítulo 11).

La TMF641 trata la cancelación como una orden aparte, con su propia API (`cancelServiceOrder`), y le da tres estados. En `assessingCancellation` el gestor **evalúa** si todavía se puede cancelar: si la orden ya pasó el punto de no retorno, la cancelación se rechaza. En `pendingCancellation` deshace lo hecho: libera el puerto, el ONU-ID y el número, borra el pre-registro de la OLT y anula la orden de trabajo de campo. Y en `cancelled`, todo quedó limpio. Deshacer paso por paso, en orden inverso, es el trabajo de la **compensación**, que el capítulo 7 desarrolla a fondo.

Carmen tuvo suerte: el cambio llegó un día antes de la visita, la factibilidad confirmó que el puerto `0/5/3` aguantaba los 1.000 megas y el gestor revisó la orden sin perder el puerto ni la cita. En este curso, sin embargo, la seguimos con su plan original de 500 megas, que es el que tiene durante el primer año: la llamada sirvió para preguntar, y al final decidió esperar.

## Tiempos de instalación comprometidos y cómo se miden

Cuando Carmen contrató, la página le prometió algo: «instalamos en un máximo de 5 días hábiles». Esa promesa es el **tiempo comprometido** (*committed time*) de la instalación, y en algunos países el regulador fija un máximo y pide reportarlo. Medirlo bien parece simple, y no lo es.

La medida más usada es el tiempo **de la orden a la activación** (*order to activate*): desde que el pedido se acepta hasta que el servicio queda activo. Para que el número sea justo, hay que decidir tres cosas.

**Cuándo arranca el reloj.** ¿Cuando Carmen apretó «Contratar», cuando el OSS aceptó la orden o cuando el área de crédito aprobó la venta? Cada respuesta da números distintos, y lo importante es que sea siempre la misma.

**Cuándo se detiene.** Al servicio activo y verificado, no al «técnico se fue». Una instalación con la ONT en la pared y sin navegar no está terminada.

**Cuándo se pausa.** Si el cliente pidió la cita para dentro de una semana, o no estaba en casa a la hora acordada, esos días no son culpa del operador. El reloj se **detiene** (*clock stop*) mientras la orden espera al cliente, y vuelve a correr cuando el cliente responde. Por eso el estado `pending` importa tanto: es el que deja constancia de que se esperaba a alguien de afuera.

*Diagrama: **El reloj de la orden de Carmen.** Una línea de tiempo del miércoles a las 20:05 al viernes a las 11:05. Arriba, el reloj de calendario: corre de punta a punta, 39 horas. Abajo, el reloj comprometido, que solo cuenta el horario hábil y se detiene mientras se espera al cliente: no corre la noche del miércoles; corre el jueves de 8 a 14; se detiene de 14 a 18, porque había cupo esa tarde y Carmen prefirió el viernes; y corre el viernes de 8 hasta la activación. Suma unas 9 horas hábiles, muy lejos de los 5 días prometidos. Sobre la línea, los hitos en su momento. Al pie, qué habría pasado con una cita para el lunes siguiente.* ([ver el diagrama](https://aaramirez.github.io/oss/06-orden-de-servicio.html#06-diagrama-5))

Una vez medido cada caso, falta resumirlos. El **promedio** (*average*) engaña: diez instalaciones en dos días y una en treinta dan un promedio de cuatro días y medio, que no le pasó a nadie. Por eso los operadores miran también el **porcentaje que cumple** la promesa («el 92 % se instaló en 5 días hábiles o menos») y el **percentil 90** (*90th percentile*): el tiempo dentro del cual se instaló el 90 % de las órdenes. Y miran la cola larga, las órdenes más viejas que siguen abiertas, porque cada una es un cliente que ya está molesto.

> **En la práctica.** Si trabajas en atención, pide ver los hitos de la orden y no solo su estado, y fíjate si está marcada «en riesgo»: es la que va a generar la próxima llamada. Si trabajas en ventas, cada dirección bien elegida del catálogo es una orden que no cae a la bandeja. Si trabajas en la bandeja de fallout, registra siempre el código de causa, aunque la orden se resuelva en un minuto: ese registro es lo único que permite que mañana caigan menos. Y si diseñas el proceso, recuerda que la orden se mide desde que el cliente la vive, no desde que el sistema la ve.

La orden `OS-77120` quedó partida en diez tareas, con su plan en siete rondas, sus seis hitos y una promesa de cinco días hábiles. Lo que te llevas de este capítulo: **una orden bien descompuesta deja ver en qué paso está cada cliente y por qué se detuvo.**

### Pruébate

- **¿Qué diferencia hay entre el pedido de producto `PC-48213` y la orden de servicio `OS-77120`?**
  Respuesta: El pedido de producto es del BSS: lo que Carmen compró, con precio y condiciones. La orden de servicio es lo que el BSS le pide al OSS: los servicios que hay que entregar (Internet 500/250 y voz), sin precios ni equipos.
- **¿Por qué el OSS contesta con un `201` en milisegundos si el alta va a tardar días?**
  Respuesta: Porque la conversación es asíncrona: el OSS valida, acepta y devuelve el número de orden enseguida, y después avisa con eventos cada cambio de estado y cada hito. El BSS no se queda esperando con la conexión abierta.
- **¿Qué es el camino crítico de una orden y por dónde pasa en un alta de fibra?**
  Respuesta: Es la cadena de tareas dependientes que más tarda, y define la duración de toda la orden. En un alta de fibra pasa casi siempre por la espera de la cita y la visita del técnico.
- **¿Qué diferencia hay entre un estado y un hito?**
  Respuesta: El estado es la situación técnica de la orden en una lista fija de la TMF641 (`inProgress`, `held`, `completed`…). El hito es un evento con nombre de negocio que marca un avance que le importa a alguien, como «instalación agendada» o «servicio activo».
- **¿Qué tres cosas tiene que traer una orden que cae a la bandeja de fallout?**
  Respuesta: En qué paso cayó (y qué se hizo antes), el motivo con un código de causa y el detalle técnico, y las acciones posibles.
- **¿Por qué el reloj del tiempo comprometido se detiene en algunos momentos?**
  Respuesta: Porque hay esperas que dependen del cliente, como una cita pedida para más adelante o una visita en la que no estaba en casa. Esos tiempos no se cuentan en contra del operador, y quedan registrados con el estado `pending`.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo funciona el algoritmo de Kahn, que ordena las tareas de un grafo de dependencias, y cómo detecta un ciclo?
   Pista: busca «algoritmo de Kahn ordenamiento topológico».
2. ¿Qué es el método PERT y cómo estima la duración de un proyecto cuando cada tarea tiene una duración incierta?
   Pista: busca «PERT estimación de tres puntos».
3. ¿Qué dice el principio de Pareto y por qué se usa para ordenar las causas de un problema?
   Pista: busca «diagrama de Pareto calidad».
4. ¿Qué es una cola de mensajes como Apache Kafka y por qué muchos operadores la usan para repartir los eventos de las órdenes?
   Pista: busca «Apache Kafka publicar suscribir».
5. ¿Qué plazos de instalación fija el regulador de telecomunicaciones de tu país, y cómo se los informan los operadores?
   Pista: busca en el sitio del regulador «indicadores de calidad plazo de instalación».

### Para saber más

- [El orquestador: cómo una orden se vuelve configuración, capítulo 38 de Cómo funciona un telco](https://aaramirez.github.io/telco/38-el-orquestador.html) · lectura
- [TMF641 Service Ordering: especificación en GitHub (TM Forum, inglés)](https://github.com/tmforum-apis/TMF641_ServiceOrder) · norma
- [graphlib: ordenar un grafo de dependencias (documentación de Python, inglés)](https://docs.python.org/3/library/graphlib.html) · referencia
- [Topological sorting (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Topological_sorting) · lectura
