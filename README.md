# Formatos de Nexentia Gastro

Formatos de captura para clientes de Nexentia Gastro. Son páginas sin datos: lo que se anota se guarda solo en el teléfono de quien lo usa y sale únicamente cuando esa persona lo envía.

## Movimientos del día

`movimientos/` — ventas por forma de cobro, propinas, otros ingresos y gastos del día, en un solo reporte que se manda por WhatsApp o se descarga para Excel.

Se configura con el enlace, sin cambiar el archivo:

| Parámetro | Para qué | Ejemplo |
|---|---|---|
| `cliente` | Nombre del negocio | `El Hipopótamo Azul` |
| `personas` | Quién puede anotar | `Juan,Adrián,Ale` |
| `cobros` | Formas de cobro (por defecto: Efectivo, Tarjeta, Transferencia) | `Efectivo,Terminal Mercado Pago,Transferencia` |
| `cuentas` | Dónde entra o de dónde sale el dinero (por defecto: Caja, Banco) | `Caja,Mercado Pago` |
| `tel` | Número de WhatsApp al que llega el reporte (opcional) | `5217221234567` |

<!-- formatos-conectados:inicio -->
## Formatos conectados

Páginas genéricas que se llenan con los datos que llegan en el enlace (después de `#`, que nunca llega a este servidor). Se construyen y se publican desde el repositorio de la Herramienta Nexentia (`formatos/`, `npm run publicar-formatos`): no se editan aquí.

### Mi día

`mi-dia/` — Ventas por canal de cobro, propinas, otros ingresos, gastos y efectivo en caja del día. Las listas (canales, cuentas, categorías, proveedores y empleados) llegan en el enlace que manda la Herramienta Nexentia; lo llenado sale como archivo `.txt` para la bandeja de la herramienta y como resumen de texto. Convive con `movimientos/` («Mi día» v1), que sigue en uso.

### Requisición

`requisicion/` — Compras (P4.2). Dos papeles en la misma página: «Pido» (el personal pide por área, con lo que hay y lo que falta) y «Autorizo y compro» (autoriza, arma los pedidos por proveedor, los manda por WhatsApp o los compra en la tienda y pasa cada pedido a quien recibe). Las requisiciones y los pedidos pasan entre teléfonos como enlace o archivo; solo quien autoriza manda a la Herramienta Nexentia, en cadena.

### Recepción

`recepcion/` — Compras (P4.2), papel «Recibo». Quien recibe elige el pedido que le pasaron (o registra algo que llegó sin pedido) y anota cuánto llegó, cómo llegó, si vino otra cosa y si regresó algo. No ve precios. Sale como archivo `.txt` para la bandeja de la herramienta; la foto del ticket va aparte.

### Recetas

`recetas/` — Catálogos (P8.1), papel «Levanto recetas». Quien captura ve sus recetas por levantar, agrupadas por tanda; pesa los ingredientes de cada subreceta y de cada platillo (por porción), quita o agrega ingredientes (los que no están se escriben libres) y anota el rendimiento. Lo listo sale como archivo `.txt` para la bandeja de la herramienta, un registro por receta. No ve precios ni costos. En computadora se ve a lo ancho: la lista a la izquierda y la receta a la derecha.

<!-- formatos-conectados:fin -->
