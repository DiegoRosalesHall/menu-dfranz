# Menú digital D'Franz Café & +

Prototipo de menú digital para D'Franz Café (Paseo Verde, Mall Premier, Tegucigalpa), hecho como parte del Proyecto Final Integrador de Gestión de la Innovación en UNITEC. Precios de referencia hasta que D'Franz lo apruebe como oficial.

El cliente escanea el QR de la mesa, busca por categoría, escoge tamaño y extras, arma su pedido y lo envía por WhatsApp con todo escrito.

## Cómo editar el menú

Todo está en `index.html`, en el bloque "DATOS DEL MENÚ" al inicio del archivo:

- `MENU`: categorías y productos. Un precio (`precio: 42`) o dos para pequeño / grande (`precio: [45, 65]`).
- `agotado: true` lo muestra tachado y no deja pedirlo. `temporada: true` agrega la etiqueta "De temporada". `casa: true` lo pone en "Las de la casa".
- `PROMO`: la promoción de arriba. Con `const PROMO = null;` no se muestra.
- `NEGOCIO`: número de WhatsApp, dirección y redes.

Un solo archivo, sin frameworks ni build. Se publica con GitHub Pages desde la rama `main`.
