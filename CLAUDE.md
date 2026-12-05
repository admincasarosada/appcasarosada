# Casa Rosada POS — guía para Claude

App de pedidos, cocina, caja y cuentas del **Restaurante Casa Rosada Xuacha**. Quien pide los cambios es Juan Sebastián (admin del restaurante): se le habla **de tú**, en español, sin tecnicismos.

## Dónde vive todo

- **Código:** un solo archivo `index.html` (JavaScript sin frameworks, estado global `S`). Repo `admincasarosada/appcasarosada`.
- **Publicación:** GitHub Pages → https://admincasarosada.github.io/appcasarosada/ (se publica solo al hacer push a `main`).
- **Datos y usuarios:** Firebase (Firestore + Authentication). Reglas en `firestore.rules`; se publican solas con la Action «Publicar reglas de Firebase» (secreto `FIREBASE_SERVICE_ACCOUNT`).
- **Avisos push:** Cloudflare Worker en `push/` (Action «Servidor de notificaciones»; secretos `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`).
- `GUIA.md` es la guía de uso para el equipo (reescrita el 02/12/2026, v1.114). Si cambia cómo se usa algo, actualizarla también.

## Reglas de seguridad (no negociables)

- Nunca poner contraseñas, llaves ni tokens en el código ni pegarlos en el chat: solo en secretos de GitHub.
- Los meseros no pueden cambiar contraseñas; solo el administrador.
- El reseteo de datos se hace solo desde aquí (con respaldo), **nunca** como función de la app, ni siquiera para admin.
- No leer datos de producción con workflows ni rodear bloqueos de permisos. Los logs de las Actions son públicos: nunca imprimir datos personales.
- Cada colección nueva necesita su regla en `firestore.rules` (ej. `cuentas` solo admin; `prefs/{uid}` solo el propio usuario).
- Reinicio de datos (solo si él lo pide y confirma qué se borra): flujo único de GitHub Actions que respalda en `respaldos/<fecha>` y luego borra; se activa subiendo `scripts/reinicio-autorizado.txt` junto con el flujo y el script, y después se quitan los tres en un mismo commit dejando la constancia en `scripts/reinicio-resultado.json` (ver historial: reinicios del 22/11, 23/11 y 02/12/2026). El último dejó en blanco operación, menús, Mis cuentas (módulo ya eliminado), clientes, créditos y carta; conservó usuarios, mesas, datos del negocio, pestañas y fotos de platos.

## Cómo se hace cada cambio

1. Editar `index.html`.
2. Probar en local con Playwright: copiar `index.html` a una carpeta de pruebas cambiando `const FIREBASE_CONFIG = {…}` por `const FIREBASE_CONFIG = null;` (usa el almacenamiento local de demostración), servir con `python3 -m http.server` y entrar con usuario `admin` / clave `admin123` (solo existe en la demostración). Revisar errores de consola (`pageerror`) y tomar capturas en PC (1300 px) y celular (390 px).
3. Subir la versión en los tres lugares: `APP_VERSION` / `APP_FECHA` en `index.html`, `version.json` y `CACHE` en `sw.js` (casarosada-pos-vNNN).
4. Commit «vX.Y.Z: qué cambió» y push a `main`.
5. Revisar que el despliegue de Pages terminó bien (`gh run list`). Si falla con error 500 de GitHub, re-ejecutarlo (`gh run rerun <id>`).
6. Enviarle capturas y un resumen corto en español.

## Convenciones del código

- Acciones en `accion` vía `Object.assign(accion,{…})`. Esos bloques deben ir **después** de la definición de `accion` (se ubican antes de `/* ===================== PUBLICAR MENÚ`), o la app no carga.
- `render()`, `modal()`, `confirmar()`, `toast()`. Los textos explicativos llevan la clase `expl`: se ocultan detrás del ícono «?» de su tarjeta o ventana (`montarAyudas`): en PC salen al pasar el cursor, en celular al tocar. Todo tip nuevo va con `expl`, nunca visible.
- Dos almacenes con la misma interfaz: `DemoStore` (local) y `FireStore`. «Simular operación real» usa colecciones de ensayo (`ENSAYO_COLS`) y se activa en `config/negocio.ensayo`.
- «👁 Ver como» (solo admin) muestra la app como otro usuario; dentro de la simulación no toca datos reales.
- Los botones nunca deben moverse de su lugar (si un texto es largo, se ajusta el texto).

## Decisiones de negocio vigentes

**Menú del día (desde v1.111, «por opciones»)**
- Hasta 3 opciones; cada una con su proteína, entradas, acompañamientos (con su ensalada) y bebidas del día. Se pueden agregar o quitar filas y opciones.
- Hasta 3 especiales a la plancha que comparten entradas, acompañamientos (el cliente elige 2 + ensalada) y bebidas.
- Proteína a elección (v1.123): cada opción puede traer varias proteínas con «＋ Proteína» (`proteinas[g].elige`, nombre generado con `nombreElige`, ej. «Lomo de cerdo, carne de res o pechuga de pollo a la parrilla»). Si dos opciones tienen el mismo nombre, el segundo lleva una marca invisible (\u200b) para no confundirlas en el menú publicado. El plato guarda la proteína elegida en `proteinas` y la opción en `opc`.
- Una sola proteína por plato en el almuerzo ejecutivo (`MAX_PROT=1`, sin «Doble»). La adicional es un producto de la carta (categoría Adicionales) con nota de cuál. Los especiales a la plancha siguen igual (1, 2 o 3).
- Toma del almuerzo en columnas (v1.124, `modalAlmCols`, `accion.acSel`): una columna por opción (Entrada · Proteína · Acompañamientos · Bebida); en celular 2 arriba y la 3.ª debajo; PC hasta 3 (modal ancho). Tocar otra columna cambia la opción y limpia. Acompañamientos con «Agregar» (verde = va; v1.124.1), «Sin» y «Cambio por» otro acompañamiento del día (`a.sinK`, `a.cambio {k:j}`, `acompSync` calcula `a.acomp`; un cambio a algo que ya va = doble). Sin «Doble»/«Adicional» (la porción adicional es producto de la carta). Especiales: botón «⭐ Especial a la plancha» debajo, que abre el modal anterior sin cambios.
- Pedido especial (v1.125, reemplaza «Cliente especial»; caja y admin): modal por cantidades (`modalPedEsp`, `pespListas`, `accion.pespAgregar`): entradas, platos por opción × proteína × variante excluyente, cambios de bebida sin costo (Agua + otras bebidas del día) y «Sin bebida». Genera almuerzos normales (`almAgregar` con `S.alm.silencio`), agrupados por plato/entrada/bebida, precio del menú, nota «⭐ Pedido especial · cliente» y marca `pesp`. Los ítems viejos `cesp-` se siguen leyendo.
- Variantes de un acompañamiento = filas separadas que empiezan con la misma palabra (ej. «Fetuchini napolitano» / «Fetuchini carbonara»): son excluyentes dentro de la opción (v1.124.2, `gruposUno`, `a.conK`): ninguna viene marcada, se elige una y es obligatorio elegir (o «Sin» en todas). La proteína es obligatoria y se valida primero. «⧉ Usar estas entradas/bebidas en todas las opciones» (`accion.mdCopiarSec`).
- Acompañamientos: máximo 2 porciones + 1 ensalada. Cuenta como ensalada la fila 🥗 o cualquier acompañamiento que empiece por «Ensalada» (`esEns`, v1.124.3). Botones Agregar / Doble / Adicional / Sin. «×2» en la carga del menú define si se puede pedir doble (ej. la torta no); si no, va como adicional y se cobra aparte.
- 📸 en cada fila: detalle de cómo se ve el plato, solo para el prompt de imagen (no sale en el menú).
- Datos: `sopaDe`, `acompDe`, `bebIncDe` marcan la opción (0, 1, 2) o `ESPG` (8) = especiales. Menús anteriores sin esos campos se leen como comunes.

**Precios**
- Un solo precio por cosa (el de mesa). Almuerzo base (la proteína adicional ya no se carga en el menú desde v1.123: va como producto de la carta); especial + especial adicional (por cada uno de más); precio adicional propio de cada entrada y de cada acompañamiento. La bebida del día no tiene costo y se puede repetir.
- Domicilio e icopor: cargo por almuerzo (campo «Cargo por almuerzo» del menú, $2.000). La sección vieja «Recargos por almuerzo» de Datos del negocio se retiró (v1.114); `recargos()` solo queda para leer menús antiguos. Si el pedido no lleva almuerzo, se cobra una sola vez por pedido (línea automática). Para llevar en plato: sin cargo. El icopor ya va incluido en el cargo.

**Pedidos y servicio**
- Domicilio: primero se carga el pedido; al enviarlo se piden dirección, indicaciones especiales, nombre y teléfono (en ese orden).
- Cocina ve del domicilio solo nombre y dirección. Caja ve los 4 datos junto a la línea de tiempo.
- Cocina: secciones ENTRADAS · PROTEÍNAS con acompañamientos · BEBIDAS · POSTRES · ADICIONALES · PARA LLEVAR; cada plato exactamente como va armado; botón DESPACHAR con color por tiempo; las rondas posteriores van en ADICIONALES con «Ya servido».
- «Registrar Pago» (vista `solicitudes`; antes «Caja» y «Estado de solicitudes») cobra sin salir del módulo (desde la línea de tiempo; ya no hay botón «Cobrar aquí»). Tarjetas compactas (v1.120): franja de título a todo lo ancho con el color de la etapa (servicio/mesa, quién tomó, n.º, tiempo, total y botón azul «Ver/Editar pedido»), línea de tiempo y resumen en columnas lado a lado (`resumenColumnas`: ENTRADAS · PROTEÍNAS · BEBIDAS · POSTRES/ADICIONALES, acompañamientos en una línea, sin precios); «Ver detalle y trazabilidad» como enlace pequeño. Si no le gusta, volver al diseño anterior = revertir el commit de v1.120.0 (el anterior es 110ae73, v1.119.0).
- Sobrenombre temporal del pedido (v1.121, `vales.apodo`, `accion.apodo`): caja y admin lo ponen con «✏️ Sobrenombre» en la franja de Registrar Pago; se ve mientras el pedido está abierto (Registrar Pago, cobro, cocina) y queda en el ticket: `etiquetaVale` lo agrega, así sale en Reportes, Excel de ventas, historial y trazabilidad.
- Cobro rápido por partes (v1.116): cada unidad se marca y se paga aparte (`vales.parciales`: {n, keys "ix.k", valor, medio, credito?}); movimiento `vale-<id>-p<n>`; el ticket pasa a pagado («Dividido», `porPartes`) solo cuando el saldo es $0. «TOTALIZAR CUENTA» paga todo o lo que falta. Con parciales no se edita el ticket y solo admin anula (anula también sus movimientos y cargos de crédito). El modal viejo «Dividir cuenta» ya no se ofrece.
- Clientes de domicilio: búsqueda por nombre/teléfono/dirección/WhatsApp; varias direcciones (`clientes.dirs`, la última primero), `pedidos` y `ultimoPedido`. Id del cliente = teléfono, o `wa-<usuario>` si no hay número, o `n-<nombre>`. El campo `tel` guarda el número o el usuario de WhatsApp. Dos direcciones = dos pedidos, con «Mismo cliente, otra dirección» en Nuevo pedido. Resumen domicilios muestra nombre, dirección, indicaciones y teléfono en cada domicilio. «Resumen domicilios» lleva el efectivo por domiciliario con «💵 Pago recibido».
- «Editar pedidos»: se editan hasta que se envían a caja.
- QR de pago en la entrega (v1.122): `qr-pago.png` en el repo (regenerado limpio desde el letrero, contenido idéntico y verificado) + llave `@1014203905` (`QR_FIJO`). Se usan si `negocio.qrImg`/`negocio.llave` están vacíos (`qrDe`, `llaveDe`). Al tocarlo se ve en pantalla completa (`accion.qrGrande`). Va en la caché de `sw.js` para que salga sin señal.
- Domicilio en curso (v1.125.2, `estadoCurso`): «En camino» si `salidaEn` es posterior al último despacho; si el ticket se editó y volvió a cocina, hay que «Aceptar y salir» otra vez. Ya no depende de `servidoEn` (un ticket editado tras marcarse servido quedaba trabado). «Entregado · cerrar» también sale si quedó marcado servido sin enviar a caja.
- «Enviar a caja» va directo, sin ventana (v1.117). El crédito se elige solo en caja al cobrar; los domiciliarios ya no reportan «Crédito» (`PAGOS_DOMI`).
- Línea de tiempo editable por caja y admin (v1.117, `accion.ltPaso`): cada paso marca (eligiendo persona con `elegirPersona`, y completando los anteriores) o se devuelve (devuelve también los siguientes). Se registra en `vales.cambiosEstado` y sale en la trazabilidad.
- Corregir datos del ticket (v1.119, `corrDatosHTML` + `accion.corrDato`): caja (ticket abierto) y admin (siempre) corrigen quién tomó (`meseroUid/meseroNombre`), domiciliario (último despacho, `salidaPor`, `pagoReportado.por`), quién recibió de cocina, quién sirvió y el medio reportado (`pagoReportado.medio`). Horas siempre reales. Se registra en `cambiosEstado` con `accion:"corregido"`, antes y después.
- En el cobro rápido cada plato se describe como en cocina (`descIt` usa `armadoPlato`): lista compacta hacia abajo, sin «Entrada:»/«Bebida:».
- Cocina tiene la pestaña «Historial» (vista `histcocina`): lo despachado hoy y a quién se entregó, solo el día en curso.
- Cobro rápido: «Cobrar lo marcado» y «TOTALIZAR CUENTA» lado a lado (`.cb-btns`); el primero siempre visible, apagado si no hay nada marcado.

**Otros módulos**
- **Caja** (vista `cierre`; v1.115 «Caja del día», antes «Apertura y cierre»; renombrada en v1.118): 4 secciones hacia abajo (`.cd-pila`): 1 Apertura · 2 Salidas y entradas · 3 Cuentas por pagar (turnos + cuentas por pagar `ejec:"por_ejecutar"` con `categoria`, creadas con `cxpNueva` y pagadas con `movEjecutar` eligiendo cuenta; aviso de si alcanza sin tocar la base mínima `baseCaja()` = `negocio.baseCaja` o $70.000, mostrada como botón informativo) · 4 Cierre. Además: apertura con arqueo (avisa si no coincide con el último cierre), botones «➖ Salida / ➕ Entrada de dinero» con categorías fijas (`categoria` en `movimientos`: cocina, servicios, transporte, aseo, adelanto, otros / base, evento, arriendo, otro), «🔁 Pasar entre caja y banco» (`traslado:true`, par de movimientos, no es gasto ni ingreso), turnos con «quién trabajó hoy» (`cierres/{fecha}.trabajan`) y aviso de si alcanza, cierre contado sin cifra prellenada con diferencia, resultado y base para mañana, resumen para Leidy (copiar / WhatsApp) y últimos 7 días. Resultado del día = ventas + otras entradas (sin aportes a la caja) − todas las salidas (incluye turnos y adelantos). Los adelantos cuentan como nómina y se descuentan al pagar turnos.
- «Mis cuentas» se eliminó de la app (v1.115.1): todo el control de dinero va en «Caja». La colección `cuentas` y su regla quedan sin uso (los datos viejos no se borraron).
- «Ingresos y egresos» se quitó de las pestañas (v1.118). Lo de reportes pasó a «Reportes» (solo admin): dinero del período, resultado día a día, en qué se gastó, todos los movimientos con filtros, corregir/anular de cualquier día, Excel de movimientos y de ventas (`descargarCSV`) y saldos. Las provisiones «por recibir» se eliminaron: si llega una plata así, se registra en Caja como entrada. «↻ Revisar ventas sumadas» (`movTraerVentas`) quedó en Caja, sección 2.
- Pestañas: orden y separadores por usuario (colección `prefs`), sincronizados entre equipos; en PC todas en una sola fila.
- Publicar menú: formato «Clásico con fotos» con letra grande, tarjetas en blanco pastel, opciones numeradas («Opción 1: …»), tablero «A domicilio» con «Cualquier opción» y especiales por 1/2/3 proteínas, y botones «¡Ven hoy, te esperamos!» / «¡Pídelo ya!» (editables).
