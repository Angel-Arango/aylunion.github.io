# Inventario sin conexión (app instalable, sin servidor)

Todo funciona dentro del dispositivo: no hay servidor ni internet. Cada dispositivo tiene su propio inventario
y al final del día exporta una hoja de Excel (.xlsx).

## Instalar (una sola vez, con internet)
Sube la carpeta completa a cualquier hosting estático con HTTPS (GitHub Pages, Netlify, Cloudflare Pages, tu propio sitio)
o sírvela en red local con HTTPS. Abre la dirección en el dispositivo y:
- Android (Chrome): ⋮ → Instalar app. iPhone/iPad (Safari): Compartir → Añadir a pantalla de inicio.
Después de la primera carga, la app (incluida la librería de Excel) queda guardada y abre sin conexión.
Para probar en una computadora: `npx serve .` o `python3 -m http.server` y abrir http://localhost:8000.

## Primer uso
Crea el administrador; desde Admin crea checadores y vendedores.

## Flujo de entradas y permisos
| | Vendedor | Checador | Administrador |
|---|---|---|---|
| Registrar salidas (descuentan al momento) | ✔ | | ✔ |
| Registrar entradas (quedan EN ESPERA) | | ✔ | ✔ |
| Verificar entradas (cantidad recibida) | | ✔ | ✔ |
| Verificar salidas (cantidad revisada) | | ✔ | ✔ |
| Dar de alta o rechazar entradas | | | ✔ |
| Productos, usuarios, editar/borrar movimientos | | | ✔ |
| Exportar a Excel | | ✔ | ✔ |
Una entrada NO suma al inventario hasta que el administrador la da de alta (puede ajustar la cantidad).

## Exportar
Pestaña Exportar → elige el día → Descargar Excel. Hojas: Existencias (con columna de conteo físico y diferencia
calculada), Movimientos (con estado, quién verificó y cantidades) y Entradas en espera.

## Número de viaje
Pestaña **Viajes**: registra un viaje (entrada o salida) con su número y varios productos a la vez; lista y busca los viajes ya registrados.
El campo «Viaje» también está en Movimiento, en la edición del administrador, en las tarjetas de Verificar y en el Historial.
El Excel exportado incluye la columna **Viaje** y una hoja **Viajes** con el resumen por viaje; la plantilla e Importar también la usan.

## Captura rápida
En Movimiento y en Viajes, el producto se elige escribiendo parte del nombre o del código: las coincidencias aparecen en vivo, Enter elige la primera y el cursor pasa solo a Cantidad. Con el campo vacío se muestran los productos usados más recientemente. El número de viaje ofrece como botones los viajes ya registrados y se filtran al escribir. En una **salida** se muestran, en este orden: los viajes donde llegó el producto elegido (con la cantidad recibida), los viajes de salida ya registrados y los viajes de entrada; en una entrada, los viajes de entrada. Todos los usuarios ven la lista de viajes. En Movimiento el viaje se conserva entre registros para capturar varios productos del mismo viaje.
La hoja **Productos** de la plantilla tiene la columna **Viaje** (opcional): se guarda en la entrada inicial de cada producto nuevo.

## Actualizar o borrar inventario (solo administrador)
Pestaña **Actualizar o borrar**:
- **Actualizar existencias (conteo físico):** escribes la cantidad real de cada producto; la app muestra la diferencia, pide confirmar y registra un ajuste (entrada o salida) por esa diferencia. El historial se conserva.
- **Actualizar desde Excel:** en Importar, activa «Actualizar existencias». Los productos que ya existen se ajustan a la «Existencia inicial» de la hoja, tomada como conteo real.
- **Borrar inventario anterior** (antes de borrar se descarga un respaldo .json y hay que escribir BORRAR):
  - *Cerrar un periodo:* borra los movimientos hasta una fecha y conserva las existencias actuales como saldo inicial. Lo pendiente de verificar o dar de alta se conserva.
  - *Reiniciar en cero:* borra todos los movimientos y deja los productos con existencia 0.
  - *Borrar todo:* borra productos y movimientos. Usuarios, apariencia y auditoría no se tocan.
Un respaldo se restaura en Admin.

## Plantilla e importación (solo administrador)
`plantilla_inventario.xlsx` trae tres hojas: **Instrucciones**, **Productos** (código, producto, unidad, stock mínimo, existencia inicial) y **Movimientos** (mismo formato que el Excel que exporta la app). Las filas con código EJEMPLO se ignoran.
- **Alta de productos:** llena la hoja Productos → pestaña Importar → elige el archivo → revisa el resumen → Confirmar. La existencia inicial se da de alta automáticamente solo la primera vez; si el producto ya existe no se suma nada.
- **Juntar dispositivos:** importa el Excel exportado por otro dispositivo. Cada movimiento trae un ID, así que importar dos veces el mismo archivo no duplica nada, y si una entrada avanzó de estado (por ejemplo, ya fue dada de alta) se actualiza.
- Para un dispositivo nuevo: primero importa la plantilla de productos (con existencias iniciales) y después los movimientos.
- Pon un nombre a cada dispositivo en Admin → Este dispositivo; aparece en los movimientos y en los Excel.

## Importante
- Los datos viven solo en este dispositivo: haz un respaldo (Admin → Respaldo) y exporta cada día.
  Borrar los datos del navegador o desinstalar la app los elimina.
- No hay recuperación de contraseña: si se pierde la del único administrador, solo se puede restaurar un respaldo.
- Las contraseñas están cifradas (hash), pero la seguridad local es limitada: quien tenga acceso al dispositivo
  desbloqueado puede manipular los datos del navegador.
- Con varios dispositivos, cada uno lleva su propio inventario; se consolidan con los Excel exportados.

## Salidas del checador y productos nuevos en viajes
- **Checador y salidas:** en Movimiento y en Viajes, el checador puede registrar entradas y salidas. Sus salidas quedan **verificadas al momento** y descuentan del inventario sin pasar por el administrador. Las salidas del vendedor siguen quedando por verificar.
- **Producto que no existe (pestaña Viajes, entradas):** botón «El producto no existe: registrarlo como nuevo» (nombre, código opcional, unidad y cantidad). Si lo registra un checador, el producto queda **pendiente de alta** (etiqueta 🆕 en Existencias y en Verificar) y la entrada queda en espera. El administrador lo verifica y, al dar de alta la entrada, el producto queda aprobado. Si la entrada se rechaza y no hay más movimientos, el producto nuevo se descarta. Si el producto ya existe (mismo nombre o código), se usa el existente.
