# Caja de feria

App web instalable para registrar ventas en ferias y eventos desde el celular, sin internet.

- Carga el catálogo desde la hoja **Productos** de la planilla de inventario (Simple o Pro).
- Registra ventas: producto, cantidad y medio de pago. Todo queda guardado en el teléfono.
- Al final del día baja un Excel con la hoja **Movimientos** (mismas columnas que la planilla) para pegar las salidas.

Es un solo `index.html` sin dependencias, más `sw.js` (funcionamiento sin conexión) y `manifest.webmanifest` (instalación).
