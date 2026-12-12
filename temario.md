---
titulo: "Tabla de contenido"
curso: "OSS: los sistemas que operan la red"
url: https://aaramirez.github.io/oss/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
