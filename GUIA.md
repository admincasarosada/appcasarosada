# Casa Rosada POS — guía de uso

App del **Restaurante Casa Rosada Xuacha** para tomar pedidos, despachar en cocina, cobrar en caja, llevar domicilios, publicar el menú del día y controlar el dinero.

- **Dirección:** https://admincasarosada.github.io/appcasarosada/
- **Datos:** se guardan en Firebase, en tiempo real. Todos los equipos ven lo mismo.
- **Instalarla como app:**
  - En Android (Chrome): menú ⋮ → «Agregar a pantalla principal».
  - En iPhone (Safari): botón compartir → «Agregar a inicio».
- **Versión:** sale arriba al lado del logo. Cuando hay una nueva, basta con recargar.

## Usuarios y roles

| Rol | Qué hace |
|---|---|
| **Administrador** | Todo: menú, precios, usuarios, permisos, caja, cuentas, reportes, publicar menú. |
| **Caja** | Toma pedidos, cobra, resumen de domicilios, arqueo, Caja, publicar menú. |
| **Mesero** | Nuevo pedido, Mis pendientes y Editar pedidos. |
| **Cocina** | Pantalla de cocina, «Se acabó» e «Historial». |

**Usuarios y claves**
- Solo el administrador crea usuarios y cambia contraseñas, en Administración → Usuarios. Los meseros no pueden cambiar claves.
- El usuario no distingue mayúsculas; la contraseña sí.
- Los permisos de cada rol se ajustan en Administración → Permisos.

**Herramientas del administrador**
- **👁 Ver como:** muestra la app tal como la ve otro usuario. Sale una barra azul con «↩ Volver a mi usuario». Si la usas fuera de la simulación, lo que registres queda en los datos reales a nombre de ese usuario.
- **🧯 Simular operación real:** abre una copia de práctica que no toca los datos reales. Ahí se puede cargar una operación de ejemplo y recorrer todo el proceso. Se sale con «Terminar simulación».

## Pestañas

Caja y administración pueden ordenar las pestañas:
- Toca 🔓 para desbloquearlas.
- Arrastra cada pestaña a su lugar y agrega separadores con «＋ Separador».
- Con «☁ Todos mis equipos» el mismo orden se ve en el PC, el celular y la tablet.

En el PC todas las pestañas caben en una sola fila; en el celular la barra se desliza.

## Menú del día (Administración → Menú del día)

**Opciones (hasta 3)**
- Cada opción tiene su proteína, sus entradas, sus acompañamientos (con su ensalada) y sus bebidas del día.
- Con «＋ Proteína» una opción puede traer varias proteínas para que el cliente escoja una (ej. lomo de cerdo, carne de res o pechuga a la parrilla). Dos opciones pueden tener las mismas proteínas.
- Si un acompañamiento viene en dos versiones, se cargan como dos filas (ej. «Fetuchini napolitano» y «Fetuchini carbonara»).
- «⧉ Usar estas entradas / bebidas en todas las opciones» copia las de la opción 1 a las demás, para no escribirlas otra vez.
- Con «＋» se agregan filas y con «−» se quitan. «Quitar opción» y «＋ Agregar opción» manejan las opciones.
- Cada entrada y cada acompañamiento necesita su precio «$ adic.». Si falta alguno, el menú no se guarda: sale el aviso y la casilla queda marcada en rojo.

**Especiales a la plancha (hasta 3)**
- De cada especial solo se escribe la proteína.
- Los tres comparten las entradas, los acompañamientos (el cliente elige 2 más la ensalada) y las bebidas.

**Botones en cada fila**
- **$ adic.:** precio si el cliente pide una porción de más de esa entrada o de ese acompañamiento.
- **×2:** si ese acompañamiento se puede pedir doble (en lugar de otro). Se apaga en los que no, por ejemplo la torta: así solo se puede pedir como adicional.
- **📸:** cómo se ve ese plato. Solo se usa para generar la imagen con Gemini o ChatGPT; no sale en el menú.

**Precios**
- Un solo precio por cosa, sin importar el servicio.
- Almuerzo (cualquier opción). La proteína adicional ya no va en el menú del día: es un producto de la carta, en la categoría «Adicionales».
- Especial y especial adicional, que se suma por cada especial de más.
- La bebida del día va incluida y se puede repetir sin costo.

**Domicilio e icopor**
- «Cargo por almuerzo», por defecto $2.000. Se suma a cada almuerzo que va a domicilio o para llevar en icopor; el icopor ya va incluido.
- Si el pedido no lleva almuerzo, por ejemplo solo gaseosas, el cargo se cobra una sola vez por pedido.
- Para llevar en plato no tiene cargo.

## Tomar un pedido (Nuevo pedido)

**1. Elegir el servicio:** mesa, domicilio, para llevar en icopor, para llevar en plato o productos varios.

**2. Armar el almuerzo, en este orden:**
- Opción (o especial).
- Entrada: aparecen solo las de esa opción. Con «➕ Entrada adicional» se agregan más, con su precio.
- Acompañamientos:
  - Botones Agregar, Doble, Adicional y Sin.
  - Máximo 2 porciones más la ensalada. Lo que pase de ahí va como adicional, con su precio.
- Bebida.
- Las opciones salen una al lado de la otra (en el celular, dos arriba y la tercera debajo). Cada columna va en orden: 1. Entrada · 2. Proteína · 3. Acompañamientos · 4. Bebida. Se toca todo en la columna de la opción que pide el cliente; si se toca la otra, el plato se pasa a esa opción.
- Proteína: una sola por plato. Si el cliente quiere otra, se agrega desde la carta el producto «Proteína adicional» (Adicionales) con una nota que diga cuál.
- Acompañamientos: al elegir la opción, los que van quedan en verde con ✓ y «Agregar» marcado. «Agregar» lo vuelve a poner, «Sin» lo quita y «Cambio por» lo cambia por otro acompañamiento del día (nunca por huevo, proteína ni entrada). La porción adicional se agrega desde la carta (Adicionales).
- Si una opción trae acompañamientos que empiezan con la misma palabra (ej. «Fetuchini napolitano» y «Fetuchini carbonara»), el cliente elige uno: sale «Elija uno» y, al tocar «Agregar» en uno, el otro se quita. Sin elegir, no deja agregar el plato.
- Sin proteína elegida no deja agregar el plato.
- **⭐ Pedido especial** (solo caja y administración): para pedidos grandes por cantidades, por ejemplo «4 cremas, 11 frutas, 1 res con fetuchini napolitano, 10 res, 3 lomos y 1 pechuga de la opción 2, 1 cambio de jugo por agua». Se escribe cuántos de cada cosa y abajo sale el resumen con el total. Cada plato se cobra al precio del almuerzo del día y llega a cocina armado como un almuerzo normal, con la nota «⭐ Pedido especial · cliente». Los cambios de bebida no tienen costo. Reemplazó al «Cliente especial».
- Los especiales a la plancha (cuando hay) se abren con el botón «⭐ Especial a la plancha», debajo de las opciones.

**3. Domicilios:**
- Primero se carga el pedido.
- Al enviarlo se piden los datos en este orden: dirección (obligatoria), indicaciones especiales, nombre y «teléfono o usuario de WhatsApp» (si WhatsApp no muestra el número, se escribe el nombre que sale).
- Arriba está «🔎 Buscar cliente»: con 2 letras busca por nombre, teléfono, dirección o WhatsApp y muestra cuántos pedidos ha hecho y cuándo fue el último. Al tocarlo se llenan los datos.
- Si el cliente tiene varias direcciones salen como botones (la última que usó primero). «＋ Otra dirección» agrega una nueva, que queda guardada.
- Si pide a dos direcciones, son dos pedidos. Después de enviar el primero, en «Nuevo pedido» aparece «Mismo cliente, otra dirección» para abrir el segundo con el cliente ya puesto.
- Solo se guardan y aparecen en la búsqueda los clientes que autorizan guardar sus datos (Ley 1581).

**4. Editar pedidos:** cada mesero ve sus pedidos abiertos y los puede cambiar hasta que se envían a caja.

**5. Enviar a caja:** se toca «💵 Enviar a caja» y el pedido pasa de una vez, sin ventana. Si el cliente paga con crédito, eso se elige solo en caja al cobrar (los domiciliarios tampoco reportan crédito).

**6. Cobrar en la entrega (domiciliarios y platos para llevar):** al tocar «Entregado · cerrar» se elige cómo pagó el cliente. Con «📱 QR / llave» sale el QR de Casa Rosada Xuacha y la llave Bre-B **@1014203905**; si se toca el código, se abre en grande, en pantalla completa y con el valor a pagar, para que el cliente lo escanee fácil. Después se toma la foto del comprobante y «Entregado · enviar a caja». El QR funciona aunque haya poca señal. Si algún día cambia la cuenta, el admin sube el nuevo QR en Administración → Datos del negocio.

## Cocina

- Cada pedido sale en secciones: ENTRADAS · PROTEÍNAS con acompañamientos · BEBIDAS · POSTRES · ADICIONALES · PARA LLEVAR. Cada plato aparece exactamente como va armado.
- «Por sacar ahora» resume lo que falta despachar.
- El botón **DESPACHAR** cambia de color según el tiempo de espera. Al tocarlo se elige quién recibe el pedido.
- Lo que se pide después, en la misma mesa, sale en ADICIONALES con «Ya servido: …».
- Del domicilio, cocina solo ve el nombre y la dirección.
- **Historial:** lo que cocina despachó hoy y a quién se lo entregó (hora, ticket, pedido, lo que salió). Se reinicia cada día.
- **Se acabó:** cocina marca lo que se agotó y deja de ofrecerse al instante.

## Caja

- **Registrar Pago** (antes «Caja»): muestra cada pedido con su línea de tiempo según el servicio, quién lo tomó y lo que se sirvió en cada plato.
  - Se cobra sin salir de la pantalla.
  - **Sobrenombre:** caja y admin pueden ponerle un sobrenombre al pedido con «✏️ Sobrenombre» (ej. «Mesa 4 · Los del cumpleaños»). Se ve en Registrar Pago, en el cobro y en cocina, y queda guardado en el ticket para consultarlo en Reportes. Vacío lo quita.
  - Cada pedido sale en una tarjeta compacta: arriba una franja de color según el estado (mesa o cliente, quién tomó, tiempo, total y «Ver/Editar pedido»), luego la línea de tiempo y el resumen en columnas (entradas, proteínas con sus acompañamientos, bebidas, postres).
  - Caja y admin pueden actualizar cualquier paso de la línea de tiempo (por ejemplo, si el mesero está ocupado y el cliente ya va a pagar): se toca el paso («👆 Toque para actualizar estado») y se elige del personal a quién se entregó, quién lo sirvió o quién lo lleva. Los pasos anteriores que falten se marcan solos. Si un paso se marcó por error, al tocarlo se puede «↩ Devolver» (se devuelven también los que siguen). Todo queda en la trazabilidad.
  - **Corregir datos del ticket** (caja y admin): en el cobro rápido, dentro de «Ver historial de atención», está «✏️ Corregir datos del ticket»: quién tomó el pedido, el domiciliario (o quién lo recibió de cocina y quién lo sirvió) y cómo reportó el pago el domiciliario (ej. dijo «paga más tarde» y era efectivo; también con «✏️ Corregir lo reportado»). Las horas no cambian; cada corrección queda registrada con lo que había y lo que quedó.
  - «N por cobrar» filtra los listos para cobrar.
  - En los domicilios se ven dirección, indicaciones, nombre y teléfono para copiarlos.
  - El «Resumen del pedido» sale igual que en cocina (ENTRADAS · PROTEÍNAS · BEBIDAS · POSTRES · ADICIONALES · PARA LLEVAR), sin precios. «📋 Ver/Editar pedido» (azul) abre el ticket. Para cobrar se toca «En caja por cobrar» en la línea de tiempo.
  - **Cobro rápido:** el ticket sale en el mismo orden, con el precio de cada cosa; cada plato muestra hacia abajo, en letra pequeña, lo que lleva tal como lo ve cocina (entrada, acompañamientos, bebida, dobles y adicionales), sin las palabras «Entrada» ni «Bebida». Si pagan por separado, se toca lo que paga cada persona (cada unidad por aparte), se elige efectivo, Davivienda QR o crédito y «✂️ Cobrar lo marcado» (los dos botones, «Cobrar lo marcado» y «TOTALIZAR CUENTA», van lado a lado). Lo pagado queda tachado y se ve el saldo pendiente. El ticket se cierra solo cuando el saldo llega a $0. Si uno paga todo (o lo que falta): «✅ TOTALIZAR CUENTA». Con pagos por partes el ticket ya no se edita, y solo admin lo puede anular (se anulan también los pagos).
- **Resumen domicilios:** efectivo por domiciliario, con cada domicilio entregado y el botón «💵 Pago recibido». También muestra los pagos por QR y los que pagan más tarde. En cada domicilio se ven el nombre, la dirección, las indicaciones y el teléfono, para cuadrar con el domiciliario.
- **Arqueo:** conteo de monedas y billetes con − y +.
- **Mesas en tiempo real:** estado de cada mesa.

## Dinero

- **Caja** (admin y caja): todo el dinero del día en un solo lugar, con 4 secciones una debajo de la otra.
  - Arriba siempre se ve cuánto **debe haber** en la caja y en Davivienda, y el resultado del día.
  - **1. Apertura:** al abrir, contar el efectivo con el arqueo y escribir lo del banco. Si no coincide con lo que dejó el último cierre, la app avisa (por ejemplo, si se sacó algo de la base sin registrar).
  - **2. Salidas y entradas:** toda plata que salga (así sea poquita) va con «➖ Salida de dinero»: valor, de dónde sale (caja o banco), en qué se gastó (Compras de cocina, Gas y servicios, Transporte y domicilios, Aseo y desechables, Adelanto de turno, Otros), detalle y quién. Lo que entre y no sea venta va con «➕ Entrada de dinero» (aporte a la caja, evento, arriendo, otro). Las ventas y los abonos de créditos entran solos. «🔁 Pasar dinero entre caja y banco» para consignaciones o retiros (no es gasto ni ingreso). Cada registro se puede corregir con ✏️ el mismo día; solo admin anula (✕).
  - **3. Cuentas por pagar:** aquí va todo lo que se paga al final del día. Arriba sale el total por pagar (turnos + cuentas) y si **alcanza**, sin tocar la base mínima de $70.000 que siempre queda en efectivo (botón «💵 Base mínima», informativo); si no alcanza en efectivo, dice cuánto pagar por transferencia. **Turnos:** marcar quién trabajó hoy y «Pagar turnos» (descuenta los adelantos). **Cuentas por pagar:** cuando llega un papelito de cobro (ej. el fruver en la mañana) se registra con «＋ Cuenta por pagar» (a quién se le debe, valor, en qué se gastó, foto opcional); al final del día se paga con «✔ Pagar», eligiendo si sale de la caja o de Davivienda. Lo que no se pague pasa al día siguiente como vencido.
  - **4. Cierre:** contar caja y banco (sin ver la cifra esperada en la casilla). La app muestra si **cuadra** o cuánto falta o sobra, el resultado del día y la **base para mañana**.
  - **Resumen para Leidy:** texto listo para copiar o enviar por WhatsApp. Abajo, los últimos 7 días (ventas, salidas, resultado, cuadre y base).
- **Créditos** (solo admin): clientes que pagan después.
- **Reportes** (solo admin): ventas por servicio, medio de pago, quién tomó, atendió y cobró, platos más vendidos, anulados y trazabilidad. Además: dinero del período, **resultado día a día** (ventas, entradas, salidas, turnos, resultado, cuadre y base), en qué se gastó, **todos los movimientos** con filtros (tipo, cuenta, categoría, búsqueda) para corregir (✏️) o anular (✕) los de cualquier día, **Excel** de movimientos y de ventas, y saldos de las cuentas. (Antes estaba la pestaña «Ingresos y egresos»; se quitó.)

## Publicar menú (admin y caja)

- Genera la imagen del menú del día para WhatsApp e Instagram, con varios formatos. El principal es «Clásico con fotos».
- Lleva las opciones numeradas y el tablero «A domicilio» con «Cualquier opción» y los especiales por 1, 2 o 3 proteínas. Los precios ya incluyen el cargo de domicilio.
- Trae los botones «¡Ven hoy, te esperamos!» y «¡Pídelo ya!». Estos textos y la frase comercial se cambian en los datos de Publicar menú.
- Fotos de los platos:
  1. Se copia el prompt y se pega en Gemini o ChatGPT.
  2. La imagen que devuelven se sube con «Subir imagen terminada».
  3. La app toma solo la comida y la pega en su menú, con la letra y los precios correctos.
- «Margen para estados de WhatsApp» evita que el estado tape partes del menú.

## Importante

- Las instrucciones y tips de cada pantalla están detrás del ícono **«?»** en la esquina de cada tarjeta o ventana: en PC salen al pasar el cursor; en el celular, al tocarlo.

- Los tickets son control interno; **no son factura**. Para la DIAN las ventas se soportan con factura electrónica o documento equivalente POS.
- Los tickets no se borran: el administrador los anula con un motivo.
- Los reinicios de datos no se hacen desde la app. Se hacen con respaldo, desde el repositorio.
