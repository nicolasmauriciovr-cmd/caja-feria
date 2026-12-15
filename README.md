# Caja de feria

App web instalable para registrar ventas en ferias y eventos desde el celular, sin internet.

- Carga el catálogo desde la hoja **Productos** de la planilla de inventario (Pyme v2, Simple o Pro).
- Registra ventas: producto, cantidad y medio de pago. Todo queda guardado en el teléfono.
- Al final del día baja un Excel con la hoja **Movimientos** (mismas columnas que la planilla) para pegar las salidas.

Es un solo `index.html` sin dependencias, más `sw.js` (funcionamiento sin conexión) y `manifest.webmanifest` (instalación).

## Versión 2: cuentas y puestos compartidos

- Inicio de sesión con correo o Google (Firebase Authentication).
- Un **puesto** es un negocio; el dueño invita a otros teléfonos con un código de 6 letras (válido 7 días).
- Catálogo, stock, ventas y cuadres viven en Cloud Firestore con caché local: se puede vender sin señal y todo se sube solo al volver.
- `firestore.rules` contiene las reglas de seguridad; hay que publicarlas en la consola de Firebase (Firestore → Reglas) cada vez que cambien.
- `fb.js` es el SDK de Firebase empaquetado (app, auth, firestore) para que la app no dependa de otros dominios.
- Para probar en local con el emulador: `firebase emulators:start --only firestore,auth --project demo-caja` y abrir `http://localhost:8124/index.html?emu`.
