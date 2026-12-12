# OSS: los sistemas que operan la red

> Cómo un operador convierte una venta en un servicio funcionando y lo mantiene vivo: producto, servicio y recurso, inventario físico y lógico, factibilidad y asignación de recursos, la orden de servicio, la orquestación, la activación, la fuerza de campo, la gestión de servicio y el camino hacia la red autónoma.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/oss/

---

# Tabla de contenido

*Los 12 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/oss/temario.html.

## Parte 1 · El mapa de la operación

Qué hace el OSS, cómo se reparte el trabajo con el BSS y el NMS, y las tres capas que ordenan todo.

### 01. Del pedido al servicio funcionando: qué es el OSS

Los sistemas que saben qué hay en la red, la configuran y mandan a las personas, y el recorrido de un alta por todos ellos.

- La analogía de la mudanza: saber qué camiones hay, asignar el equipo, programar el día y resolver lo que se rompa
- El mapa en una página: el resumen de «Cómo funciona un telco» y dónde encaja este curso
- BSS, OSS y NMS: el cliente y el dinero son del BSS (curso BSS), las alarmas y el rendimiento del NMS (curso NMS)
- Cumplimiento y aseguramiento: entregar el servicio y mantenerlo
- Las piezas: catálogo de servicios, inventario, gestor de órdenes, orquestador, activación y fuerza de campo
- TM Forum en una línea (el marco completo está en el curso BSS) y las APIs de servicio y de recurso que usa el OSS
- El operador ficticio y el pedido que recorren el curso

**Laboratorios**

- Sigue el pedido: avanza un alta sistema por sistema, desde que llega del BSS hasta que el cliente navega
- ¿OSS, BSS o NMS?: clasifica veinte tareas del operador según el sistema que las hace

**Lo que te llevas:** El OSS traduce lo que se vendió en lo que la red tiene que hacer, y guarda la memoria de cómo quedó.

### 02. Producto, servicio y recurso: las tres capas que ordenan todo

Lo que se vende, lo que se entrega y lo que se usa en la red: separarlos permite cambiar de equipos sin cambiar de planes.

- La analogía del restaurante: el plato del menú, la receta y los ingredientes de la despensa
- Producto: lo que se vende (es del catálogo del BSS)
- Servicio orientado al cliente (CFS) y servicio orientado al recurso (RFS)
- Recursos: puerto PON, ONT, VLAN, dirección IP, perfil de velocidad y número de teléfono
- El catálogo de servicios: las recetas técnicas, versionadas
- Descomponer un plan de 500 megas con telefonía en servicios y recursos
- Por qué separar: cambiar de fabricante o de tecnología sin tocar el producto

**Laboratorios**

- Descompón el plan: arrastra cada pieza de un plan convergente a su capa (producto, servicio o recurso)
- Cambia el fabricante: reemplaza la OLT de una marca por otra y mira qué capas cambian y cuáles quedan igual

**Lo que te llevas:** El producto no conoce a la red y la red no conoce al producto; el servicio es el puente entre los dos.

## Parte 2 · Saber qué hay

No se puede vender, instalar ni reparar lo que no está registrado: inventario físico, lógico y la asignación de recursos.

### 03. Inventario físico: cada equipo, tarjeta y puerto en su lugar

Sitios, racks, equipos, tarjetas, puertos y equipos de cliente, con su estado y su historia.

- Qué se registra: sitios, racks, equipos, tarjetas, puertos y ONT en bodega y en casa del cliente
- Jerarquías y nombres: una convención que todos entiendan
- El ciclo de vida del equipo: en bodega, instalado, en reparación y retirado
- La planta externa en el mapa: el GIS se presenta en «Cómo funciona un telco» y el diseño de la planta está en el curso GPON
- Descubrimiento automático frente a carga manual
- La deuda de inventario: cuando el sistema no coincide con la calle

**Laboratorios**

- Rack virtual: instala tarjetas en una OLT, ocupa puertos y mira la capacidad libre del sitio
- Inventario frente a realidad: compara lo descubierto en la red con lo registrado y concilia las diferencias

**Lo que te llevas:** Un inventario vale lo que vale su coincidencia con la red real.

### 04. Inventario lógico y de servicios: VLAN, IP y quién usa qué

Los recursos que no se tocan (VLAN, direcciones, perfiles) y la relación entre cada servicio y lo que usa en la red.

- Recursos lógicos: VLAN, direcciones IP y pools, perfiles de velocidad y números
- IPAM: administrar direcciones sin planillas (NetBox como ejemplo)
- Inventario de servicios: qué servicio de qué cliente usa qué recursos
- Trazar a un cliente: del contrato al puerto PON, la VLAN, el BNG y la IP
- Impacto: a quién afecta una tarjeta, un puerto o una caja
- Fuente de verdad y sincronización con la red

**Laboratorios**

- Traza al cliente: elige un contrato y sigue su camino hasta el puerto, la VLAN y la dirección IP
- ¿A quién afecta?: apaga una tarjeta de la OLT y mira los servicios y clientes que dependen de ella

**Prácticas**

- En la demostración pública de NetBox, registra un sitio, una OLT y un bloque de direcciones, asigna una IP y consúltala por su API REST con curl. Qué observar: cómo se relacionan el equipo, la interfaz y la dirección

**Lo que te llevas:** El inventario de servicios responde la pregunta que más importa en una falla: ¿a quién le afecta?

### 05. Factibilidad, reserva y asignación de recursos

Responder si se puede vender en una dirección, reservar el puerto y asignarlo sin que dos ventas choquen.

- Factibilidad: dirección, cobertura, caja con puerto libre y capacidad del puerto PON
- Reservar al vender, asignar al instalar y liberar si la venta se cae
- Reglas de asignación: el primer libre, el más cercano o el más balanceado
- Dos vendedores y el mismo puerto: la concurrencia
- Reservas vencidas y puertos fantasma
- Cuándo ampliar: las tendencias de uso salen del NMS y la decisión de ampliar se registra aquí

**Laboratorios**

- ¿Hay puerto?: elige una dirección en el mapa y mira la respuesta de factibilidad y por qué
- Dos ventas, un puerto: simula dos ventas al mismo tiempo con y sin bloqueo de reserva
- Reservas que vencen: mueve el plazo de las reservas y mira cuántos puertos quedan bloqueados sin cliente

**Lo que te llevas:** Reservar, asignar y liberar a tiempo: un puerto mal contado es una venta perdida o una instalación fallida.

## Parte 3 · Hacerlo funcionar

De la orden de servicio a la red configurada y la cuadrilla en la casa, en el orden correcto y con vuelta atrás.

### 06. La orden de servicio: del pedido comercial a las tareas técnicas

Recibir el pedido, partirlo en tareas con dependencias, avisar al BSS de cada hito y rescatar las órdenes que caen.

- Recibir el pedido del BSS por una API de pedidos de servicio
- Descomponer en órdenes de servicio y de recurso
- Dependencias y plan de ejecución: qué va primero
- Estados e hitos que ve el BSS y el cliente
- Fallout: la orden que cae a una bandeja manual
- Cambios y cancelaciones a mitad de camino
- Tiempos de instalación comprometidos y cómo se miden

**Laboratorios**

- Plan de ejecución: mira el grafo de dependencias de un alta, cambia el orden y mira qué se rompe
- Bandeja de fallout: resuelve órdenes caídas y mira cuáles son las causas más repetidas

**Lo que te llevas:** Una orden bien descompuesta deja ver en qué paso está cada cliente y por qué se detuvo.

### 07. Orquestación: el director que coordina los sistemas

Flujos, eventos, reintentos y compensación: lo que hace falta para que un alta no quede a medias.

- Del capítulo 38 de «Cómo funciona un telco» a fondo: flujos de trabajo y motores de flujo
- Orquestar o coreografiar: un director o sistemas que reaccionan a eventos
- Compensación: deshacer lo hecho cuando un paso falla
- Reintentos e idempotencia: repetir un paso sin duplicar el servicio
- Intención: declarar el estado deseado y dejar que el sistema llegue
- Trazabilidad: seguir una orden por todos los sistemas
- Ejemplos del mercado: proyectos de código abierto de la industria y motores de flujo genéricos

**Laboratorios**

- Alta con falla: ejecuta un alta paso a paso, haz que falle el RADIUS y mira la compensación deshacer la OLT y el ACS
- Repetir sin duplicar: reintenta un paso con y sin idempotencia y mira cuántos servicios quedan creados

**Lo que te llevas:** Todo paso que se hace debe poder repetirse sin daño y deshacerse si el siguiente falla.

### 08. Activación: hablarle a la OLT, al ACS y al RADIUS

Los adaptadores que traducen una orden en comandos de cada fabricante, y la verificación de que el cambio quedó.

- Aprovisionar y activar: preparar y encender
- Adaptadores por fabricante: una orden y muchas formas de ejecutarla
- Cómo se habla con los equipos: consola (CLI), NETCONF y YANG, APIs REST y protocolos viejos
- Los tres destinos de un alta FTTH: la OLT (curso OLT), el ACS (curso Gestión remota de equipos) y el RADIUS y el BNG (curso BNG)
- Verificar después de activar: leer lo que se escribió
- Activaciones masivas y migraciones de tecnología
- Credenciales, permisos y registro de cada comando

**Laboratorios**

- Un pedido, tres marcas: elige un alta y mira los comandos que genera el adaptador para tres OLT distintas
- Activa y verifica: activa un servicio, lee el estado de los equipos y decide si la orden se cierra

**Lo que te llevas:** Activar sin verificar es suponer; la orden se cierra cuando la red confirma.

### 09. La fuerza de trabajo en campo: la cuadrilla dentro de la orden

Agendar, despachar y cerrar en campo con los datos correctos, porque la instalación es parte del sistema.

- Cuándo la orden necesita a una persona
- Agendamiento y ventanas acordadas con el cliente
- Despacho y rutas: quién va a dónde y en qué orden
- La app del técnico: pasos, fotos, mediciones y número de serie
- Cerrar en campo y actualizar el inventario
- Materiales y bodega móvil
- Indicadores: instalación al primer intento, puntualidad y órdenes por cuadrilla

**Laboratorios**

- Despachador: asigna las órdenes del día a cuadrillas en un mapa y mira tiempos de traslado y citas cumplidas
- Cierre con datos malos: cierra una orden con el número de serie equivocado y mira qué falla después en la activación

**Lo que te llevas:** Lo que el técnico registra en campo es el inventario de mañana.

## Parte 4 · Mantenerlo vivo

Después del alta: ver la red con los ojos del cliente, acompañar los cambios del servicio y cerrar el lazo con automatización.

### 10. Gestión de servicio: ver la red con los ojos del cliente

De la alarma de un equipo al servicio afectado, la calidad comprometida y el acuerdo de nivel de servicio.

- De la alarma del equipo al servicio afectado (las alarmas a fondo están en el curso NMS)
- El modelo de servicio y el análisis de impacto
- Calidad del servicio y acuerdos de nivel de servicio (SLA) de los clientes empresa
- Reporte de cumplimiento y penalidades
- El estado del servicio en la pantalla de atención
- Pruebas de servicio de punta a punta

**Laboratorios**

- Impacto de servicio: haz fallar un equipo y mira qué servicios, clientes y acuerdos quedan comprometidos
- Calculadora de SLA: mueve los minutos de caída del mes y mira el cumplimiento y la penalidad de un cliente empresa

**Lo que te llevas:** La red se mide por sus equipos; el cliente, por su servicio. El OSS une las dos miradas.

### 11. El ciclo de vida del servicio: cambios, mudanzas, migraciones y bajas

Lo que pasa en la red cuando el cliente cambia de plan, se muda o se va, y cuando el operador cambia de tecnología.

- Cambio de plan: qué recursos cambian y cuáles se quedan
- Mudanza: liberar en una dirección y asignar en otra
- Baja: desactivar, liberar recursos y recuperar el equipo
- Migrar de tecnología: clientes de GPON a XGS-PON por lotes
- Gestión de cambios en la red: ventanas, aprobación y riesgo
- La automatización de cambios masivos se presenta en el capítulo 30 de «Cómo funciona un telco»

**Laboratorios**

- Mudanza: muda a un cliente y mira qué recursos se liberan, cuáles se asignan y qué queda pendiente si la orden se corta
- Migración por lotes: mueve clientes a XGS-PON en tandas y mira capacidad, riesgo y clientes afectados en cada ventana

**Lo que te llevas:** Liberar es tan importante como asignar: un recurso que no se libera es capacidad perdida.

### 12. Hacia la red autónoma: lazo cerrado, intención y arquitectura del OSS

Cómo se arma un OSS moderno y qué significa que la red se corrija sola, con sus límites.

- La arquitectura de un OSS moderno: componentes, APIs y eventos
- El lazo cerrado: detectar, decidir y actuar (la detección es del NMS)
- Los niveles de red autónoma de la industria, del 0 al 5
- Redes basadas en intención
- SDN y NFV en una línea: la red como software
- Comprar o construir el OSS, y por dónde empezar

**Laboratorios**

- Niveles de autonomía: mueve el nivel y mira qué hace la persona y qué hace la máquina en cada etapa
- Lazo cerrado: deja que un umbral dispare un cambio automático y mira cuántas veces acierta y cuántas se equivoca

**Lo que te llevas:** Se automatiza primero lo repetitivo y de bajo riesgo, y siempre con una persona que pueda frenar.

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

---

# Gestión de servicio: ver la red con los ojos del cliente

*El NMS dice que se cayó una tarjeta de la OLT; el cliente dice que no tiene Internet; el gerente de un colegio pregunta si le van a descontar la factura. Este capítulo muestra cómo el OSS traduce la alarma de un equipo en servicios, clientes y promesas comprometidas, y cómo se mide lo prometido.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/oss/10-gestion-de-servicio.html.

Un domingo a las 3:12 de la madrugada, la tarjeta 5 de la `OLT-NORTE-1` se reinicia y no vuelve. En la pantalla del **NOC** (*Network Operations Center*, centro de operaciones de red) aparece una alarma roja: «tarjeta 5, fuera de servicio». Un segundo después llegan doscientas alarmas más, una por cada ONT del barrio Las Acacias que perdió la luz.

Para la persona de turno en el NOC, el problema es uno: una tarjeta. Para el resto del operador, el problema tiene muchas caras. Atención al cliente necesita saber que unas 205 casas están sin servicio antes de que empiecen a llamar. El área de empresas necesita saber que en esa tarjeta cuelgan una farmacia y un colegio con un **acuerdo de nivel de servicio**, y que el reloj de esos acuerdos empezó a correr. Y cuando la clienta Carmen Díaz llame a las 7:50, la agente Lucía tiene que ver en su pantalla, en un segundo, que la falla es masiva, que ya hay una cuadrilla en camino y a qué hora se espera que vuelva.

Ese trabajo de traducción, de la alarma del equipo al servicio del cliente, es la **gestión de servicio** (*service management*). El [capítulo 1](https://aaramirez.github.io/oss/01-que-es-el-oss.html) la presentó como la pieza del OSS que trabaja después del alta. Este capítulo la abre: cómo se calcula el impacto, cómo se miden la calidad y lo prometido, y cómo llega todo eso a la pantalla de atención.

## De la alarma del equipo al servicio afectado

> **Imagínalo así.** Piensa en un hotel grande. Al electricista le avisa el tablero: «se disparó el interruptor 5 del segundo piso». Para él, ese es todo el problema. Pero la recepción necesita otra respuesta: qué habitaciones quedaron a oscuras, quién está alojado en ellas, si alguna es la suite del congreso que pagó con garantía de servicio y qué se le dice al huésped que baja a quejarse. El tablero no sabe nada de huéspedes; el sistema de reservas no sabe nada de interruptores. Alguien tiene que cruzar el plano eléctrico con la lista de habitaciones ocupadas.

En un operador, el tablero eléctrico es el **NMS** (*Network Management System*, sistema de gestión de red): recibe las **alarmas** (*alarms*) de los equipos, los avisos de que algo anda mal, las ordena por gravedad y las **correlaciona** (*correlation*), es decir, reconoce que doscientas alarmas de pérdida de señal de doscientas ONT son en realidad una sola causa: la tarjeta que se cayó. Cómo se reciben, se filtran y se correlacionan las alarmas es tema del curso [NMS: la gestión de red](https://aaramirez.github.io/nms/temario.html). Aquí empezamos donde el NMS termina: con una **alarma raíz** (*root-cause alarm*) ya identificada.

La lista de habitaciones ocupadas es el **inventario de servicios** (*service inventory*), que el capítulo 4 presentó: el registro que amarra cada servicio de cada cliente con los recursos de la red que usa. La gestión de servicio cruza las dos cosas y responde las preguntas que la alarma sola no responde:

- **¿Qué servicios dependen de lo que falló?** Internet, voz, televisión, enlaces de empresa.
- **¿De qué clientes son?** Residenciales, empresas, clientes con prioridad (un hospital, una estación de bomberos).
- **¿Qué se les prometió?** Si hay un acuerdo de nivel de servicio, con qué plazo y con qué penalidad.
- **¿Está caído o solo degradado?** Un servicio con respaldo puede seguir funcionando con menos capacidad.

El TM Forum, la asociación de la industria que publica las APIs abiertas que usa el OSS, define contratos para cada eslabón de esa cadena. La **TMF642** (*Alarm Management*, gestión de alarmas) es la forma estándar de pasar una alarma entre sistemas; la **TMF656** (*Service Problem Management*, gestión de problemas de servicio) describe el problema ya traducido a servicios; y la **TMF621** (*Trouble Ticket*, caso de atención) es el **ticket** que se abre para el cliente que llama.

*Diagrama: **De la alarma de la tarjeta al aviso en atención.** Seis participantes: la OLT, el NMS, la gestión de servicio, el inventario de servicios, atención al cliente y el BSS. En la detección (① y ②) la OLT avisa que la tarjeta 5 cayó y el NMS agrupa las doscientas alarmas de las ONT bajo esa causa. En el impacto (③ a ⑤) el NMS pasa la alarma raíz a la gestión de servicio, que pregunta al inventario qué servicios cuelgan de la tarjeta y recibe la lista: unos 205 clientes, dos con acuerdo de nivel de servicio. En los avisos (⑥ y ⑦) la gestión de servicio publica una falla masiva para atención y arranca el reloj de los acuerdos en el BSS. En el cierre (⑧ a ⑩) la alarma se despeja, la gestión de servicio comprueba que los servicios volvieron y avisa a los dos. A la derecha, cuánto tarda cada fase.* ([ver el diagrama](https://aaramirez.github.io/oss/10-gestion-de-servicio.html#10-diagrama-1))

Fíjate en el orden. La gestión de servicio no espera a que los clientes llamen: el aviso a atención (⑥) sale segundos después de la alarma. Esa es la diferencia entre un operador que se entera de sus fallas por el teléfono y uno que se adelanta. En el capítulo 45 de «Cómo funciona un telco», [Cuando se corta la fibra](https://aaramirez.github.io/telco/45-cuando-se-corta-la-fibra.html), está el mismo recorrido visto desde el NOC.

### Práctica (en la terminal): Mira qué trae una alarma estándar

La especificación de la API de alarmas del TM Forum, TMF642, es pública en GitHub. Vas a descargarla y mirar qué campos lleva una alarma: entre ellos, los que sirven para pasar de la alarma al servicio. Solo descargas un archivo a tu carpeta actual.

```
# Windows (PowerShell)
curl.exe -sL -o tmf642.json https://raw.githubusercontent.com/tmforum-apis/TMF642_AlarmManagement/main/TMF642-Alarm-v4.0.0.swagger.json
$d = Get-Content tmf642.json -Raw | ConvertFrom-Json
$d.definitions.Alarm.properties.PSObject.Properties.Name
$d.definitions.Alarm.properties.serviceAffecting
$d.definitions.Alarm.properties.isRootCause

# macOS y Linux
curl -sL -o tmf642.json https://raw.githubusercontent.com/tmforum-apis/TMF642_AlarmManagement/main/TMF642-Alarm-v4.0.0.swagger.json
python3 -c "import json; print(list(json.load(open('tmf642.json'))['definitions']['Alarm']['properties']))"
grep -A 3 '"serviceAffecting": {' tmf642.json
grep -A 3 '"isRootCause": {' tmf642.json
```

1. En la lista de campos, busca `alarmedObject` (el equipo o la pieza que falló), `perceivedSeverity` (la gravedad), `probableCause` (la causa probable) y `alarmRaisedTime` (cuándo empezó).
2. Busca los tres que miran hacia el servicio: `serviceAffecting` (si afecta al servicio), `affectedService` (qué servicios) e `isRootCause` (si es la causa raíz). Lee sus descripciones.
3. Busca también `correlatedAlarm` y `parentAlarm`: así una alarma de una ONT dice «yo soy consecuencia de aquella». Borra el archivo al terminar.

**Qué observar:** la alarma estándar ya tiene un lugar para decir a qué servicios afecta, pero alguien tiene que llenarlo, y el equipo no lo sabe: la OLT no conoce a sus clientes. Ese campo lo completa la gestión de servicio cruzando la alarma con el inventario. Fíjate también en que la gravedad se describe como compatible con la norma UIT-T X.733: las alarmas de telecomunicaciones usan las mismas palabras desde hace décadas.

## El modelo de servicio y el análisis de impacto

Para responder «¿a quién afecta?», la gestión de servicio necesita un **modelo de servicio** (*service model*): un mapa de **dependencias** (*dependencies*) que dice qué necesita cada servicio para funcionar. El servicio de Internet de Carmen necesita su ONT; la ONT necesita la caja `NAP-ACA-14`, que necesita el splitter del armario `ARM-ACA-01`, que necesita el puerto PON `0/5/3`, que necesita la tarjeta 5 de la `OLT-NORTE-1`. Y además necesita una sesión en el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha), el equipo que la conecta a Internet.

Ese mapa es un **grafo** (*graph*): puntos unidos por flechas que dicen «esto depende de aquello». El **análisis de impacto** (*impact analysis*) recorre el grafo hacia arriba desde lo que falló, y marca todo lo que queda sin su dependencia. Si falla la tarjeta 5, el recorrido sube por los 8 puertos PON, las 32 cajas de las manzanas, las ONT y los servicios, hasta llegar a los clientes.

*Diagrama: **El modelo de servicio de Las Acacias.** El grafo se lee de abajo hacia arriba. Abajo, la tarjeta 5 de la `OLT-NORTE-1` con sus 8 puertos PON; del puerto `0/5/3` sale un splitter del armario hacia cuatro cajas de manzana (de la 13 a la 16); de la `NAP-ACA-14` cuelgan las ONT de la manzana, entre ellas la de Carmen (`0/5/3/5`) y la de la farmacia. Encima de cada ONT, sus servicios (Internet y voz), y arriba de todo, los clientes. A la derecha, el par de BNG: `BNG-NORTE-1` y `BNG-NORTE-2`, unidos por una flecha punteada de respaldo. Las flechas llenas son dependencias estrictas (si falla lo de abajo, falla lo de arriba); la punteada es una dependencia con respaldo (si falla uno, el otro lo cubre). En naranja, lo que queda afectado si se cae la tarjeta.* ([ver el diagrama](https://aaramirez.github.io/oss/10-gestion-de-servicio.html#10-diagrama-2))

Hay dos tipos de dependencia, y la diferencia importa mucho. Una **dependencia estricta** dice: si falla lo de abajo, falla lo de arriba. La ONT de Carmen depende así de su puerto PON: no tiene otro camino. Una **dependencia con respaldo** (*redundancy*) dice: si falla uno, otro lo cubre. Las sesiones de Las Acacias dependen así de los BNG: si cae el `BNG-NORTE-1`, las sesiones se rearman en el `BNG-NORTE-2` en segundos o minutos. El servicio no queda **caído** (*down*), queda **degradado** (*degraded*): funciona, quizá con un corte breve o con menos margen, y sin respaldo hasta que el principal vuelva. El curso [BNG](https://aaramirez.github.io/bng/temario.html) explica cómo funciona esa redundancia por dentro.

El análisis de impacto también tiene que distinguir la **causa raíz** de los **síntomas**. Cuando cae la tarjeta, cada ONT manda su alarma de pérdida de señal, y cada sesión del BNG se cierra. Son cientos de eventos, pero un solo problema. La gestión de servicio abre **un** problema de servicio con la lista de afectados colgando de él, no doscientos tickets.

Por último, el impacto no se mide solo en clientes. Doscientos clientes residenciales y una farmacia con acuerdo de nivel de servicio no pesan lo mismo, y un hospital o una central de emergencias pesan más que todos. Por eso el modelo guarda, para cada servicio, su **prioridad** y lo que se le prometió.

> **Laboratorio interactivo: Impacto de servicio**
>
> Elige qué falla: la ONT de Carmen, la caja de su manzana, el puerto PON, la tarjeta 5 completa o el BNG principal. Mira cómo se pinta el grafo de dependencias, cuántos servicios y clientes quedan caídos o degradados, y qué acuerdos de nivel de servicio quedan comprometidos. Con el BNG, prueba con y sin el respaldo del `BNG-NORTE-2`.
>
> Números de ejemplo: unas 205 casas con servicio en Las Acacias, 26 en el puerto 0/5/3 y 7 en la manzana 14; unos 12.500 clientes en toda la central Norte. Cada cliente tiene, en promedio, dos servicios (Internet y voz).
>
> Se usa en la página: https://aaramirez.github.io/oss/10-gestion-de-servicio.html#10-lab-1

## Calidad del servicio y acuerdos de nivel de servicio

Que el servicio funcione no basta: tiene que funcionar **bien**. La calidad de un servicio de Internet se mide con unos pocos números: la **disponibilidad** (*availability*), el porcentaje del tiempo en que funciona; la **latencia** (*latency*), cuánto tarda un paquete en ir y volver; la **variación de la latencia** (*jitter*), que arruina las llamadas y los videos; la **pérdida de paquetes** (*packet loss*), y la **velocidad** que efectivamente llega. El capítulo 26 de «Cómo funciona un telco», [Calidad de servicio](https://aaramirez.github.io/telco/26-calidad-de-servicio.html), explica cómo la red reparte su capacidad para cuidar esos números.

Para un cliente residencial, esos números se miden como promedios del barrio. Para un **cliente empresa** (*business customer*), en cambio, se ponen por escrito. Un **acuerdo de nivel de servicio** (*Service Level Agreement*, **SLA**) es la parte del contrato que dice qué calidad promete el operador, cómo se mide y qué pasa si no la cumple. Un SLA típico de un enlace de empresa promete tres cosas:

- **Disponibilidad mensual**: por ejemplo, 99,9 %.
- **Tiempo de reparación** (*time to repair*): por ejemplo, el servicio vuelve en menos de 4 horas desde que se abre el reclamo.
- **Parámetros de calidad**: latencia máxima hasta un punto acordado, pérdida de paquetes máxima.

La industria separa tres palabras que se confunden. El **SLA** es el compromiso con el cliente, con consecuencias. El **SLO** (*Service Level Objective*, objetivo de nivel de servicio) es la meta interna, más exigente que el SLA, para tener margen. Y el **KPI** (*Key Performance Indicator*, indicador clave de desempeño) es lo que se mide: los minutos de caída, la latencia de cada hora. A los indicadores que miden la calidad como la siente el cliente (no como la ve el equipo) se les llama **KQI** (*Key Quality Indicator*, indicador clave de calidad).

Los porcentajes de disponibilidad engañan a la intuición: 99 % suena casi perfecto, pero en un mes de 30 días son más de 7 horas de caída. La cuenta es simple: un mes tiene 30 × 24 × 60 = 43.200 minutos, y lo que no está disponible es lo que se permite caer.

*Diagrama: **Cuánto se puede caer un servicio en un mes de 30 días.** Cinco barras horizontales, una por cada compromiso de disponibilidad: 99 % (432 minutos, 7,2 horas), 99,5 % (216 minutos, 3,6 horas), 99,9 % (43,2 minutos), 99,95 % (21,6 minutos) y 99,99 % (4,3 minutos). Cada «nueve» más divide el tiempo permitido por diez. A la derecha de cada barra, para qué tipo de servicio suele usarse: residencial sin compromiso escrito, pyme, empresa, empresa con enlace de respaldo y servicios críticos. La línea vertical marca la caída de la tarjeta 5 del ejemplo, de 5 horas y 40 minutos.* ([ver el diagrama](https://aaramirez.github.io/oss/10-gestion-de-servicio.html#10-diagrama-3))

En el ejemplo de este capítulo, la cuadrilla cambió la tarjeta y el servicio volvió a las 8:52: 340 minutos de caída. Para un cliente con un SLA de 99,9 % (43,2 minutos al mes), esa sola falla rompe el compromiso casi ocho veces. Para uno de 99,5 % (216 minutos), también lo rompe. Solo un compromiso de 99 % (432 minutos) la aguanta, y con poco margen para el resto del mes.

## Reporte de cumplimiento y penalidades

Al cierre de cada mes, la gestión de servicio calcula para cada cliente con SLA si cumplió. La cuenta parece sencilla, pero los contratos tienen letra chica que el sistema tiene que conocer.

**Qué cuenta como caída.** Lo normal es contar el tiempo desde que el servicio deja de funcionar hasta que vuelve. Pero ¿desde cuándo? Puede ser desde que el monitoreo lo detecta o desde que el cliente reclama, y el contrato lo tiene que decir. Un operador que mide con su propio monitoreo, y no con los reclamos, tiene números más honestos y discusiones más cortas.

**Qué se excluye.** Casi todos los contratos descuentan el **mantenimiento programado** (*planned maintenance*), avisado con anticipación y en una ventana acordada; las fallas causadas por el cliente (desenchufó el equipo, cortó la fibra al remodelar) y las de **fuerza mayor** (*force majeure*), como un terremoto. Por eso la alarma estándar tiene un campo para marcar que la caída era planificada (`plannedOutageIndicator`).

**Cuánto se paga.** La **penalidad** (*penalty*), que muchos contratos llaman **crédito de servicio** (*service credit*), suele ser un descuento en la factura siguiente, escalonado según cuánto faltó. Por ejemplo: si la disponibilidad queda hasta medio punto por debajo de lo prometido, 10 % de la mensualidad; hasta un punto, 25 %; más, 50 %. El descuento lo aplica el BSS, pero el número lo calcula el OSS.

El resultado es un **reporte de cumplimiento** (*SLA compliance report*) por cliente y por mes, con la disponibilidad medida, los incidentes que la bajaron, las exclusiones aplicadas y la penalidad. A los clientes grandes se les manda; a los de la gerencia, se les resume: cuántos acuerdos se cumplieron y cuánto se pagó en créditos.

> **Laboratorio interactivo: Calculadora de SLA**
>
> El Colegio Los Álamos tiene un enlace de empresa en Las Acacias con un SLA mensual y una mensualidad de 450. Mueve los minutos de caída del mes, los minutos de mantenimiento programado y avisado, y el compromiso de disponibilidad. Mira la disponibilidad que resulta, si cumple y cuánto descuento le toca, con la escala de penalidades del contrato.
>
> Mes de 30 días: 43.200 minutos. Escala de penalidades de ejemplo, sobre la mensualidad de 450: hasta medio punto por debajo del compromiso, 10 %; hasta un punto, 25 %; más de un punto, 50 %.
>
> Se usa en la página: https://aaramirez.github.io/oss/10-gestion-de-servicio.html#10-lab-2

> **Un caso real.** Un operador FTTH de la región calculaba la disponibilidad de sus clientes empresa a partir de los tickets: la caída empezaba cuando el cliente llamaba. Un cliente con monitoreo propio le mostró que sus caídas empezaban, en promedio, cuarenta minutos antes de la llamada, el tiempo que tardaba alguien en darse cuenta y llamar. La discusión duró meses. El operador cambió de fuente: pasó a contar la caída desde la alarma del equipo, cruzada con el inventario de servicios, y a mandar el reporte mensual con el detalle de cada incidente. Los números de disponibilidad bajaron un poco, pero los reclamos por el SLA casi desaparecieron, porque ya no había dos versiones de la misma caída.

## El estado del servicio en la pantalla de atención

Todo lo anterior sirve de poco si no llega a quien habla con el cliente. Cuando Carmen llama a las 7:50 del domingo, la agente Lucía no debería tener que abrir el NMS ni preguntarle al NOC: su pantalla del **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente) debería mostrarle el estado del servicio en una mirada.

*Diagrama: **El estado del servicio en la pantalla de Lucía.** Una maqueta de la ficha de Carmen en el CRM. Arriba, los datos de la clienta y su producto, «Hogar 500 + Voz». En el centro, un recuadro naranja con la falla masiva: «Falla en la zona: tarjeta 5 de la OLT-NORTE-1, desde las 3:12; cuadrilla trabajando; regreso estimado 9:00». Debajo, el estado de cada servicio (Internet y voz caídos), la última señal de la ONT y el número del problema de servicio al que se asocia la llamada. A la derecha, de dónde sale cada dato: el CRM pone la ficha, el inventario de servicios pone la relación con la red, la gestión de servicio pone la falla y el estado, y el NMS, la última señal.* ([ver el diagrama](https://aaramirez.github.io/oss/10-gestion-de-servicio.html#10-diagrama-4))

Con esa pantalla, la llamada dura un minuto: «Carmen, hay una falla en su zona que estamos reparando, esperamos que vuelva a las 9:00». Lucía no abre un ticket nuevo: **asocia** la llamada al problema de servicio que ya existe. Eso tiene dos ventajas. La primera, que cuando el problema se cierra, todos los tickets asociados se cierran con él y cada cliente puede recibir un aviso. La segunda, que la cantidad de llamadas asociadas mide el impacto real: si a un problema de 205 clientes se asocian 90 llamadas, la falla dolió.

Muchos operadores van un paso más allá y muestran la falla **antes** de que el cliente llame: un mensaje automático en la respuesta de voz interactiva («detectamos una falla en su zona»), una notificación en la app o un aviso en la página. Cómo se arman esos avisos y cómo se miden las llamadas evitadas se ve en el curso [Cómo funciona un call center](https://aaramirez.github.io/call-center/temario.html).

En la API, la pantalla de atención consulta el inventario de servicios con la **TMF638** (*Service Inventory*), que devuelve los servicios del cliente con su estado, y la gestión de servicio con la TMF656, que dice si hay un problema abierto que los afecta.

## Pruebas de servicio de punta a punta

Hasta aquí, la gestión de servicio esperó a que algo fallara. Pero hay fallas que no producen alarmas: un enlace que pierde el 2 % de los paquetes, una ruta que se volvió lenta, un servidor de nombres que contesta tarde. El equipo está «arriba» y el cliente se queja igual. Para verlas, hay que **probar el servicio como lo usa el cliente**, de punta a punta.

Esas pruebas se llaman **pruebas activas** o **monitoreo sintético** (*synthetic monitoring*): el operador genera tráfico de prueba y mide lo que le pasa. Hay varias formas, todas basadas en normas públicas:

- **Desde el equipo del cliente.** La norma **TR-143** del Broadband Forum define pruebas que la ONT puede hacer por orden del ACS: descargar y subir un archivo para medir la velocidad, o mandar paquetes de eco para medir la latencia. Así se mide la experiencia en la casa sin mandar a nadie. Cómo se ordenan esas pruebas está en el curso [Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html).
- **Entre puntos de la red.** El protocolo **TWAMP** (*Two-Way Active Measurement Protocol*, protocolo de medición activa de dos vías), de la [RFC 5357](https://www.rfc-editor.org/rfc/rfc5357), mide latencia, variación y pérdida entre dos equipos de la red, todo el tiempo.
- **En enlaces Ethernet de empresa.** La norma UIT-T **Y.1731** agrega mediciones parecidas dentro de la propia red Ethernet.

Las pruebas se usan de tres formas. **Al activar**: el capítulo 8 dijo que la orden se cierra cuando la red confirma; una prueba de velocidad al final del alta es la confirmación más fuerte. **Al atender un reclamo**: «me anda lento» se responde con una medición, no con una opinión. **Siempre**: pruebas periódicas en puntos elegidos detectan la degradación antes que los clientes.

### Práctica (en la terminal): Una prueba sintética desde tu computadora

Vas a hacer, en pequeño, lo que hace una sonda de monitoreo sintético: medir cuánto tarda cada etapa de una visita a una página web y cuánto varía la latencia. Solo haces unas pocas consultas a sitios públicos.

```
# Windows (PowerShell)
curl.exe -s -o NUL -w "dns %{time_namelookup} s | conexion %{time_connect} s | cifrado %{time_appconnect} s | primer byte %{time_starttransfer} s | total %{time_total} s\n" https://www.example.com
curl.exe -s -o NUL -w "dns %{time_namelookup} s | conexion %{time_connect} s | cifrado %{time_appconnect} s | primer byte %{time_starttransfer} s | total %{time_total} s\n" https://www.example.com
ping -n 20 1.1.1.1

# macOS y Linux
curl -s -o /dev/null -w "dns %{time_namelookup} s | conexion %{time_connect} s | cifrado %{time_appconnect} s | primer byte %{time_starttransfer} s | total %{time_total} s\n" https://www.example.com
curl -s -o /dev/null -w "dns %{time_namelookup} s | conexion %{time_connect} s | cifrado %{time_appconnect} s | primer byte %{time_starttransfer} s | total %{time_total} s\n" https://www.example.com
ping -c 20 1.1.1.1
```

1. Corre la línea de `curl` dos veces y compara: la primera suele tardar más en `dns`, porque la segunda encuentra el nombre ya guardado.
2. Mira el `ping`: anota el mínimo, el promedio y el máximo, y si se perdió algún paquete.
3. Si quieres comparar con una prueba de velocidad completa, abre `https://speed.cloudflare.com/` en el navegador y mira la latencia, la variación (*jitter*) y la pérdida que reporta.

**Qué observar:** cada número es un indicador que la gestión de servicio podría vigilar. Los tiempos son acumulados: cada etapa incluye las anteriores. La diferencia entre el mínimo y el máximo del `ping` es la variación de la latencia, que una llamada de voz sufre más que una descarga. Tus valores dependen de tu conexión, de tu operador y de la hora: una sonda de verdad repite la misma prueba cada pocos minutos desde el mismo lugar, y lo que mira es el cambio.

> **En la práctica.** Si trabajas en atención, antes de abrir un ticket mira si el cliente ya está dentro de un problema de servicio abierto: asociar la llamada ahorra trabajo y mide el impacto. Si trabajas con clientes empresa, conoce el SLA de cada uno, sobre todo la letra chica: desde cuándo cuenta la caída y qué se excluye. Si trabajas en el NOC, una alarma sin servicios asociados es una pregunta abierta: o no afecta a nadie, o el inventario de servicios está incompleto. Y si trabajas en finanzas, los créditos por SLA son un costo que se puede medir y bajar.

Lo que te llevas de este capítulo cabe en una frase: **la red se mide por sus equipos; el cliente, por su servicio. El OSS une las dos miradas.**

### Pruébate

- **¿Qué le aporta la gestión de servicio a una alarma que ya correlacionó el NMS?**
  Respuesta: La traduce a servicios, clientes y compromisos: cruza la alarma raíz con el inventario de servicios para saber qué servicios dependen del equipo, de qué clientes son y qué se les prometió.
- **¿Qué diferencia hay entre una dependencia estricta y una con respaldo?**
  Respuesta: En la estricta, si falla lo de abajo, falla lo de arriba (la ONT y su puerto PON). En la de respaldo, otro elemento cubre al que falló y el servicio queda degradado en lugar de caído (los dos BNG).
- **¿Cuántos minutos puede caerse al mes un servicio con un SLA de 99,9 %, en un mes de 30 días?**
  Respuesta: 43,2 minutos: el 0,1 % de 43.200 minutos.
- **¿Qué diferencia hay entre un SLA, un SLO y un KPI?**
  Respuesta: El SLA es el compromiso con el cliente, con penalidades; el SLO es la meta interna, más exigente; el KPI es lo que se mide.
- **¿Por qué Lucía debe asociar la llamada de Carmen al problema de servicio en lugar de abrir un ticket nuevo?**
  Respuesta: Porque así, al cerrar el problema, se cierran todos los tickets asociados y se puede avisar a cada cliente, y porque la cantidad de llamadas asociadas mide el impacto real de la falla.
- **¿Para qué sirven las pruebas activas si el NMS ya recibe las alarmas?**
  Respuesta: Para ver las fallas que no producen alarmas, como la pérdida de paquetes o la lentitud, midiendo el servicio como lo usa el cliente.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué define la recomendación UIT-T X.733 y qué niveles de gravedad tiene una alarma?
   Pista: busca «ITU-T X.733 perceived severity».
2. ¿Qué es el MTTR y en qué se diferencia del MTBF?
   Pista: busca «MTTR MTBF disponibilidad fórmula».
3. ¿Cómo se calcula la disponibilidad de dos equipos en paralelo, cuando basta con que funcione uno?
   Pista: busca «disponibilidad en serie y en paralelo».
4. ¿Qué es un percentil 95 y por qué se usa para medir la latencia en lugar del promedio?
   Pista: busca «percentile latency p95 p99».
5. ¿Qué es el NPS y cómo se relaciona con la calidad que percibe el cliente?
   Pista: busca «Net Promoter Score telecomunicaciones».

### Para saber más

- [NMS: la gestión de red, el curso de las alarmas y el monitoreo](https://aaramirez.github.io/nms/temario.html) · curso
- [Cuando se corta la fibra: alarmas y monitoreo proactivo, capítulo 45 de Cómo funciona un telco](https://aaramirez.github.io/telco/45-cuando-se-corta-la-fibra.html) · lectura
- [TMF642 Alarm Management: especificación en GitHub (TM Forum, inglés)](https://github.com/tmforum-apis/TMF642_AlarmManagement) · norma
- [RFC 5357: Two-Way Active Measurement Protocol (inglés)](https://www.rfc-editor.org/rfc/rfc5357) · norma
- [Service-level agreement (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Service-level_agreement) · lectura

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

---

# Hacia la red autónoma: lazo cerrado, intención y arquitectura del OSS

*Una red que se corrige sola suena a ciencia ficción, pero ya hay partes de la operación que funcionan así. Este capítulo muestra cómo se arma un OSS moderno, qué significa cerrar el lazo entre detectar y actuar, cómo mide la industria la autonomía y por dónde conviene empezar sin perder el control.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/oss/12-hacia-la-red-autonoma.html.

Un martes a las 4:00 de la madrugada, la luz que llega a la ONT de Carmen Díaz baja de −21,4 a −23,1 dBm. Nadie lo nota: Carmen duerme, su Internet funciona y la ONT está lejos del límite. Al día siguiente baja a −24,0, y a la semana, a −25,2. Si sigue así, en unos días cruzará los −27 dBm, el límite de una ONT GPON de clase B+, y Carmen llamará diciendo que su Internet se corta a ratos.

En un operador tradicional, esa historia termina con una llamada, un ticket y una visita. En uno que avanzó hacia la **red autónoma**, termina distinto: un sistema ve la tendencia, la compara con otras ONT de la misma caja, concluye que el problema es un conector sucio en la casa y agenda una visita preventiva en una franja que Carmen acepta con un mensaje. Jorge limpia el conector un jueves, la luz vuelve a −21,5 y Carmen nunca tuvo un corte.

Lo que cambió no es un sistema mágico, sino que las piezas de los capítulos anteriores (el inventario, la gestión de servicio, la orden, la fuerza de campo, la activación) se conectaron en un **lazo cerrado** (*closed loop*): detectar, decidir y actuar sin esperar a que alguien llame. Este último capítulo muestra cómo se arma un OSS que lo permite, cómo mide la industria cuánta autonomía tiene una red y dónde están los límites.

## La arquitectura de un OSS moderno: componentes, APIs y eventos

> **Imagínalo así.** Piensa en la cocina de un restaurante grande. En una cocina vieja, el jefe le grita a cada cocinero lo que tiene que hacer y cada uno le grita al siguiente cuando termina. Funciona con cinco platos, no con quinientos. En una cocina moderna, cada estación tiene un trabajo preciso (fríos, parrilla, postres) y una forma fija de recibir pedidos: una comanda con un formato que todos entienden. Y hay una pantalla común donde cada estación anuncia «plato listo» para que el que lo necesite lo tome. Nadie tiene que conocer los detalles de las otras estaciones; solo la comanda y la pantalla.

Un OSS moderno se arma igual. En lugar de un solo programa enorme, que en la industria se llama **monolito** (*monolith*), se arma con **componentes** (*components*), cada uno con un trabajo preciso: el catálogo de servicios, el inventario, el gestor de órdenes, el orquestador, la activación, la fuerza de campo y la gestión de servicio, las piezas que este curso recorrió una por una. Cada componente se puede cambiar o crecer sin tocar a los demás, siempre que respete dos contratos.

**El primer contrato son las APIs** (*Application Programming Interfaces*, interfaces de programación de aplicaciones), la comanda de la analogía: la forma fija en que un componente le pide algo a otro. Las del TM Forum que aparecieron en el curso (la TMF641 de órdenes de servicio, la TMF638 del inventario de servicios, la TMF642 de alarmas, la TMF646 de citas) son exactamente eso. Delante de ellas suele haber una **puerta de enlace de APIs** (*API gateway*), un punto único de entrada que controla quién puede llamar a qué.

**El segundo contrato son los eventos** (*events*), la pantalla común: avisos cortos de que algo pasó («la orden `OS-77120` está completa», «la tarjeta 5 cayó», «la ONT de Carmen bajó de −24 dBm»), publicados en un **bus de eventos** (*event bus*), un sistema que reparte cada aviso a todos los que se suscribieron a él. Apache Kafka es un ejemplo de código abierto muy usado para esto. Con eventos, el componente que avisa no necesita saber quién escucha: la gestión de servicio publica una falla masiva y atención, el BSS y el tablero del NOC la reciben, cada uno por su cuenta.

El TM Forum ordena esta idea en su **ODA** (*Open Digital Architecture*, arquitectura digital abierta), que describe los componentes de un operador y las APIs que cada uno debe exponer y consumir. El mapa completo de todos los sistemas del operador, del BSS a la red, con sus buses y sus contratos, es tema del curso [Arquitectura de sistemas de un telco](https://aaramirez.github.io/arquitectura-de-sistemas-telco/temario.html).

*Diagrama: **La arquitectura de un OSS moderno.** Tres pisos. Arriba, los que piden: el BSS, la app del cliente, atención y el NOC, que entran por una puerta de enlace de APIs. En el medio, los componentes del OSS en violeta, cada uno en su caja: catálogo de servicios, inventario, gestor de órdenes, orquestador, fuerza de campo, gestión de servicio y, nuevo, el motor de lazo cerrado. Debajo de ellos corre el bus de eventos, una banda horizontal donde todos publican y escuchan. Abajo, la red: la activación habla con la OLT, el RADIUS y el ACS, y el NMS sube las alarmas y las mediciones al bus. Las flechas llenas son llamadas a APIs (pedido y respuesta); las punteadas, eventos (aviso sin respuesta).* ([ver el diagrama](https://aaramirez.github.io/oss/12-hacia-la-red-autonoma.html#12-diagrama-1))

Esta arquitectura es la condición para todo lo que sigue. Un lazo cerrado necesita enterarse de lo que pasa (eventos), consultar el contexto (APIs del inventario y del servicio) y actuar (APIs de órdenes y de activación). Si alguno de esos pasos exige que una persona copie datos de una pantalla a otra, el lazo no cierra.

## El lazo cerrado: detectar, decidir y actuar

Un **lazo cerrado** es un ciclo que se repite: **observar** la red, **analizar** lo observado, **decidir** qué hacer, **actuar** y volver a observar para **verificar** que funcionó. Se llama cerrado porque el resultado de la acción vuelve a entrar como observación, como el termostato de una casa: mide la temperatura, prende la calefacción, vuelve a medir y la apaga cuando llega.

La idea viene de la computación autonómica, que la describió con la sigla **MAPE-K** (*Monitor, Analyze, Plan, Execute, Knowledge*: vigilar, analizar, planificar, ejecutar, sobre una base de conocimiento). La organización europea de normas de telecomunicaciones, **ETSI**, la lleva a las redes en su marco **ZSM** (*Zero-touch network and Service Management*, gestión de red y de servicios sin intervención).

En un operador, cada etapa tiene su dueño. **Detectar** es del NMS: recibir alarmas y mediciones, y avisar cuando algo cruza un umbral. El curso [NMS: la gestión de red](https://aaramirez.github.io/nms/temario.html) explica cómo se recogen y se filtran. **Analizar** y **decidir** es donde entra el OSS, porque necesitan contexto: qué servicio está en juego (inventario de servicios), qué cliente es (capítulo 10) y qué se puede hacer (catálogo). **Actuar** también es del OSS: una orden de servicio, una orden de trabajo de campo o un cambio en la red, por los mismos caminos de los capítulos 6 a 9. Y **verificar** vuelve al NMS.

*Diagrama: **El lazo cerrado de la luz de Carmen.** Seis participantes: la ONT, el NMS, el motor de lazo cerrado, el inventario de servicios, la fuerza de campo y Carmen. En la detección (① y ②) la ONT informa su potencia cada quince minutos y el NMS avisa que bajó de −24 dBm tres veces seguidas. En el análisis (③ y ④) el motor pregunta al inventario quién más cuelga de la caja `NAP-ACA-14` y recibe que las otras ONT están bien: el problema está en la casa. En la decisión (⑤) aplica una regla: degradación en una sola casa, cliente sin falla todavía, crear una visita preventiva. En la acción (⑥ a ⑧) pide la visita, la fuerza de campo ofrece franjas y Carmen elige una. En la verificación (⑨ y ⑩), después de la visita, la ONT vuelve a informar −21,5 dBm y el motor cierra el caso. A la derecha, cuánto tarda cada fase: la detección y el análisis, minutos; la acción, días.* ([ver el diagrama](https://aaramirez.github.io/oss/12-hacia-la-red-autonoma.html#12-diagrama-2))

El ejemplo muestra lo más importante de un lazo cerrado: **la decisión es una regla escrita**, no una intuición. «Si la potencia baja de −24 dBm tres mediciones seguidas en una sola casa de la caja, y el cliente no tiene un ticket abierto, crear una visita preventiva.» Una regla así se puede revisar, probar y corregir. Y tiene números que alguien tiene que elegir: el umbral y la cantidad de mediciones. Si el umbral es muy sensible, el lazo manda técnicos a casas que estaban bien; si es muy laxo, llega tarde. Pruébalo.

> **Laboratorio interactivo: Lazo cerrado**
>
> Treinta días de la potencia que reciben doce ONT de Las Acacias. Algunas se degradan de verdad (un conector sucio, una fibra doblada) y otras tienen bajones pasajeros. Mueve el umbral y cuántas mediciones seguidas tiene que cruzarlo para disparar una visita preventiva. Mira cuántas degradaciones atrapa a tiempo, cuántas visitas manda sin necesidad y cuántas se le escapan. Después decide si la visita sale sola o con la aprobación de una persona.
>
> Datos simulados: una medición por día (el promedio del día) de doce ONT de Las Acacias. Cuatro se degradan de verdad; tres tienen bajones pasajeros (una lluvia que moja una caja mal sellada, un equipo reiniciado). Una degradación se atrapa «a tiempo» si la visita sale antes de que la luz cruce −27 dBm.
>
> Se usa en la página: https://aaramirez.github.io/oss/12-hacia-la-red-autonoma.html#12-lab-2

## Los niveles de red autónoma, del 0 al 5

«Red autónoma» no es un interruptor que se prende: es una escala. El TM Forum, junto con otros organismos de la industria, propone medirla en **seis niveles de red autónoma** (*autonomous network levels*), parecidos a los niveles de conducción autónoma de los autos. Cada nivel dice qué parte del trabajo hace la persona y qué parte el sistema, en cada etapa del lazo:

| Nivel | Nombre | Qué cambia |
|---|---|---|
| 0 | Operación manual | Las personas hacen todo; los sistemas solo muestran datos |
| 1 | Asistida | El sistema ejecuta tareas repetitivas que una persona prepara, como un script |
| 2 | Parcial | El sistema ejecuta solo, y vigila y analiza con ayuda de personas en escenarios elegidos |
| 3 | Condicional | El sistema vigila solo y propone decisiones; la persona las aprueba |
| 4 | Alta | El sistema analiza y decide solo en escenarios elegidos; la persona fija los objetivos |
| 5 | Completa | El sistema hace todo, en todos los escenarios, a partir de la intención |

*Diagrama: **Quién hace qué en cada nivel de autonomía.** Una tabla con seis filas, del nivel 0 al 5, y cinco columnas, las etapas del trabajo: ejecutar, vigilar, analizar, decidir y fijar la intención. Cada celda está pintada según quién la hace: naranja, la persona; violeta, el sistema; y mitad y mitad, los dos. Al bajar por la tabla, el violeta avanza de izquierda a derecha: lo primero que se automatiza es ejecutar, y lo último, decidir y fijar la intención. Una línea marca dónde están hoy la mayoría de los operadores: entre los niveles 2 y 3. La tabla simplifica el marco del TM Forum, que también distingue en cuántos escenarios aplica cada nivel.* ([ver el diagrama](https://aaramirez.github.io/oss/12-hacia-la-red-autonoma.html#12-diagrama-3))

Dos detalles de la escala importan más que el número. El primero: **el nivel se mide por escenario**, no por operador. Fibra Ejemplo puede estar en nivel 4 para el cambio de plan (que el cliente pide en la app y se activa solo, con verificación y vuelta atrás) y en nivel 1 para la migración a XGS-PON (que un equipo planifica y un script ejecuta por lotes). El segundo: subir de nivel no es reemplazar personas, sino **mover a las personas hacia arriba en el lazo**, de ejecutar comandos a revisar decisiones, y de revisar decisiones a fijar objetivos.

> **Laboratorio interactivo: Niveles de autonomía**
>
> Mueve el nivel del 0 al 5 y sigue un mismo caso, la luz que se degrada en una casa de Las Acacias. En cada etapa (vigilar, analizar, decidir, ejecutar y fijar el objetivo) mira quién hace el trabajo, cuánto tarda el caso de punta a punta y qué puede hacer una persona para frenarlo.
>
> El caso: la luz que llega a una ONT de Las Acacias baja día a día por un conector sucio. Tiempos de ejemplo; la tabla simplifica el marco del TM Forum.
>
> Se usa en la página: https://aaramirez.github.io/oss/12-hacia-la-red-autonoma.html#12-lab-1

## Redes basadas en intención

El nivel 5 de la escala habla de **intención** (*intent*). La idea es cambiar la forma de pedirle cosas a la red: en lugar de dar instrucciones («configura este perfil en este puerto»), declarar un objetivo («ningún puerto PON de Las Acacias debe pasar del 70 % de uso en la hora pico») y dejar que el sistema decida cómo cumplirlo y lo vigile en el tiempo.

La [RFC 9315](https://www.rfc-editor.org/rfc/rfc9315), publicada en 2022 por el grupo de investigación en gestión de redes del **IRTF** (*Internet Research Task Force*, el brazo de investigación del IETF, *Internet Engineering Task Force*, que escribe las normas de Internet), define la intención como un conjunto de objetivos operativos y resultados que la red debe cumplir, expresados de forma **declarativa** (*declarative*): qué se quiere, sin decir cómo lograrlo. A una red que funciona así se le llama **red basada en intención** (*Intent-Based Networking*, **IBN**). El TM Forum tiene una API para eso, la **TMF921** (*Intent Management*, gestión de intenciones), con la que un sistema le entrega una intención a otro y recibe informes de si se está cumpliendo.

La diferencia con una orden es fina pero importante. Una orden se cumple y se cierra: «cambiar `PLAN-200` por `PLAN-500` en la sesión de Elena» termina cuando el BNG contesta. Una intención no se cierra: «Elena tiene 500 megas» se sigue vigilando todos los días, y si un cambio en la red la rompe, el sistema la vuelve a cumplir. El capítulo 7 mostró la misma idea en la orquestación: declarar el estado deseado y dejar que el sistema llegue.

*Diagrama: **De la intención a las acciones.** Arriba, la intención en lenguaje de negocio: «ningún puerto PON de Las Acacias por encima del 70 % de uso en la hora pico». Debajo, el sistema la traduce en tres partes: qué vigilar (el uso de cada puerto en la hora pico, del NMS), cómo decidir (si un puerto se acerca al 70 %, mover clientes de 1.000 megas a XGS-PON o dividir el puerto) y qué acciones puede usar (órdenes de migración, órdenes de campo, cambios de perfil). Abajo, la red con sus ocho puertos, uno de ellos en ámbar al 68 %. Una flecha de vuelta, del estado de la red a la intención, cierra el lazo: el sistema informa cada día si la intención se cumple.* ([ver el diagrama](https://aaramirez.github.io/oss/12-hacia-la-red-autonoma.html#12-diagrama-4))

### Práctica (en la terminal): Lee cómo define la industria la intención

La [RFC 9315](https://www.rfc-editor.org/rfc/rfc9315) es un documento público y gratuito. Vas a descargarla y leer sus definiciones de intención, de política y de servicio, que el texto de este capítulo resume. Solo descargas un archivo de texto.

```
# Windows (PowerShell)
curl.exe -sL -o rfc9315.txt https://www.rfc-editor.org/rfc/rfc9315.txt
Select-String -Path rfc9315.txt -Pattern "^   Intent:" -Context 0,4
Select-String -Path rfc9315.txt -Pattern "^   Policy:" -Context 0,2
(Select-String -Path rfc9315.txt -Pattern "intent").Count

# macOS y Linux
curl -sL -o rfc9315.txt https://www.rfc-editor.org/rfc/rfc9315.txt
grep -A 4 "^   Intent:" rfc9315.txt
grep -A 2 "^   Policy:" rfc9315.txt
grep -ci "intent" rfc9315.txt
```

1. Lee la definición de *Intent* y subraya las dos palabras que la distinguen de una orden: *goals* (objetivos) y *declarative* (declarativa).
2. Compárala con la de *Policy* (política): «un conjunto de reglas que gobierna las elecciones del sistema». Piensa en cuál de las dos es la regla del lazo cerrado de la luz de Carmen.
3. Mira cuántas líneas mencionan *intent*: son más de doscientas, en un documento que trata solo de eso. Borra el archivo cuando termines.

**Qué observar:** la regla «si baja de −24 dBm tres veces, visita preventiva» es una política: dice cómo elegir. La intención estaría un piso más arriba: «que ningún cliente residencial tenga más de un corte al mes». Una red basada en intención es la que, con esa sola frase, elige por su cuenta qué políticas aplicar. Esa distancia entre las dos definiciones es la que separa el nivel 3 del 5.

## SDN y NFV en una línea: la red como software

Dos ideas de la última década hacen posible buena parte de esto, y se presentan en el capítulo 49 de «Cómo funciona un telco», [Hacia dónde va](https://aaramirez.github.io/telco/49-hacia-donde-va.html). **SDN** (*Software-Defined Networking*, redes definidas por software) separa la parte que decide por dónde va el tráfico de los equipos que lo mueven, y la pone en un programa central que se maneja por APIs. **NFV** (*Network Functions Virtualization*, virtualización de funciones de red) convierte funciones que antes eran equipos dedicados, como un BNG o un cortafuegos, en programas que corren en servidores comunes. Para el OSS, las dos significan lo mismo: más partes de la red que se pueden crear, cambiar y verificar por software, y por lo tanto más lugares donde un lazo cerrado puede actuar.

## Comprar o construir el OSS, y por dónde empezar

Llegado aquí, cualquier operador se pregunta qué hacer con su propio OSS. Hay tres caminos, y casi todos terminan combinándolos.

**Comprar una suite.** Los grandes proveedores del mercado (Netcracker, Amdocs, Ericsson y Nokia son ejemplos públicos) venden suites completas que cubren catálogo, inventario, órdenes y orquestación. Traen modelos probados y APIs del TM Forum, a cambio de un costo alto, proyectos largos y la dependencia de un proveedor. Para operadores pequeños hay plataformas más simples que juntan BSS, inventario y activación en una sola herramienta.

**Usar código abierto.** Hay proyectos maduros para varias piezas: NetBox para el inventario y las direcciones IP (capítulo 4), **ONAP** (*Open Network Automation Platform*, plataforma abierta de automatización de red) de la Linux Foundation y OSM de ETSI para orquestación, y motores de flujo genéricos como Camunda o Temporal (capítulo 7). Son gratis de usar, pero no de operar: necesitan un equipo que los integre y los mantenga.

**Construir.** Tiene sentido para lo que es propio del operador y no existe en el mercado: los adaptadores hacia sus equipos, las reglas de su negocio, la app de sus técnicos. Construir todo desde cero, en cambio, casi nunca conviene.

Más importante que el camino es **el orden**. La experiencia de la industria, y la de este curso, sugiere empezar por lo que hace posible todo lo demás:

1. **Un inventario que coincida con la red** (capítulos 3 y 4). Sin él, cualquier automatización actúa sobre datos falsos.
2. **Órdenes con estados visibles** (capítulo 6), para saber dónde se traba cada cliente.
3. **La activación automática de los tres destinos de un alta** (capítulo 8), con verificación.
4. **Los datos de campo bien capturados** (capítulo 9), porque son el inventario de mañana.
5. **Recién entonces, los primeros lazos cerrados**: tareas repetitivas, de bajo riesgo y fáciles de deshacer, como reiniciar a distancia un equipo que dejó de responder o reintentar una activación caída por un problema pasajero. Las decisiones de alto impacto, como migrar un puerto entero, quedan con una persona que aprueba.

Y en todos los niveles, una regla que no se negocia: **toda automatización tiene un freno**. Un botón para detenerla, un límite de cuántas acciones puede tomar por hora y un registro de cada decisión con su motivo. El capítulo 30 de «Cómo funciona un telco», [Automatización de red](https://aaramirez.github.io/telco/30-automatizacion-de-red.html), cuenta por qué: un error automatizado se multiplica a la velocidad de la máquina.

> **Un caso real.** Un operador FTTH de la región quiso empezar su automatización por el final: un sistema que, ante cualquier alarma de pérdida de señal, reiniciaba la ONT a distancia y, si no volvía, mandaba una cuadrilla. En la primera semana, un corte de fibra troncal produjo cientos de alarmas a la vez y el sistema creó cientos de órdenes de campo para casas que no tenían ningún problema propio. El lazo no sabía correlacionar ni consultaba el inventario para ver que todas colgaban del mismo cable. Lo apagaron, ordenaron primero el inventario y la correlación, y volvieron a encenderlo con dos frenos: no actuar cuando más de cinco ONT de la misma caja fallan juntas y no crear más de un número fijo de órdenes por hora sin aprobación.

> **En la práctica.** Si trabajas en el NOC o en la red, anota las tareas que repites todas las semanas con el mismo procedimiento: son las candidatas al primer lazo cerrado. Si trabajas en sistemas, antes de automatizar una decisión, escríbela como una regla con sus umbrales y pruébala contra datos del pasado: cuántas veces habría acertado y cuántas se habría equivocado. Si trabajas en atención o en ventas, pide que los lazos cerrados avisen al cliente lo que hacen: una visita preventiva que llega sin explicación parece un error. Y si te toca decidir, pregunta siempre dónde está el freno.

Lo que te llevas de este capítulo, y del curso, cabe en una frase: **se automatiza primero lo repetitivo y de bajo riesgo, y siempre con una persona que pueda frenar.**

### Pruébate

- **¿Cuáles son los dos contratos que permiten armar un OSS con componentes separados?**
  Respuesta: Las APIs, la forma fija en que un componente le pide algo a otro, y los eventos, los avisos que cada componente publica en un bus para que otros los reciban sin conocerse.
- **¿Qué etapas tiene un lazo cerrado y cuál es del NMS?**
  Respuesta: Observar o detectar, analizar, decidir, actuar y verificar. Detectar (y verificar) son del NMS; analizar, decidir y actuar necesitan el contexto del OSS.
- **¿Por qué la regla del lazo cerrado de la luz de Carmen pide tres mediciones seguidas y no una?**
  Respuesta: Para no confundir un bajón pasajero con una degradación real: una sola medición mala dispararía visitas innecesarias.
- **¿Qué distingue al nivel 3 de autonomía del nivel 4?**
  Respuesta: En el nivel 3 el sistema vigila y propone decisiones que una persona aprueba; en el 4, el sistema analiza y decide solo en los escenarios elegidos, y la persona fija los objetivos.
- **¿Qué diferencia hay entre una orden y una intención?**
  Respuesta: La orden dice qué hacer y se cierra cuando se cumple; la intención declara un objetivo y se sigue vigilando: si algo la rompe, el sistema vuelve a cumplirla.
- **¿Por qué conviene ordenar el inventario antes de automatizar decisiones?**
  Respuesta: Porque el lazo cerrado decide con los datos del inventario: si el inventario no coincide con la red, la automatización actúa sobre datos falsos y multiplica el error.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los niveles de conducción autónoma de la SAE y en qué se parecen a los de red autónoma?
   Pista: busca «SAE J3016 niveles de automatización».
2. ¿Cómo funciona Apache Kafka por dentro: qué son los temas, las particiones y los grupos de consumidores?
   Pista: busca «Kafka topics partitions consumer groups».
3. ¿Qué es la detección de anomalías con aprendizaje automático y por qué puede reemplazar a un umbral fijo?
   Pista: busca «anomaly detection time series network telemetry».
4. ¿Qué es un «gemelo digital» de la red (*network digital twin*) y para qué sirve antes de un cambio?
   Pista: busca «network digital twin IRTF».
5. ¿Qué son los microservicios y qué problemas nuevos traen frente a un monolito?
   Pista: busca «microservices vs monolith trade-offs».

### Para saber más

- [Hacia dónde va: redes programables, nuevas fibras, datos e IA, capítulo 49 de Cómo funciona un telco](https://aaramirez.github.io/telco/49-hacia-donde-va.html) · lectura
- [RFC 9315: Intent-Based Networking, conceptos y definiciones (inglés)](https://www.rfc-editor.org/rfc/rfc9315) · norma
- [ETSI ZSM: Zero-touch network and Service Management (inglés)](https://www.etsi.org/technologies/zero-touch-network-service-management) · norma
- [Autonomic computing y el lazo MAPE-K (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Autonomic_computing) · lectura
- [Documentación de ONAP (inglés)](https://docs.onap.org/) · referencia
