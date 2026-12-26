# Protección de datos

Toda la información vive en un solo documento de Firestore: `gasolineras/datos`.
Firestore no guarda versiones anteriores por sí solo, así que la protección tiene tres capas.

## 1. En la aplicación (`index.html`)

- **Nunca guarda antes de cargar bien la nube.** Si no hay conexión, muestra la última copia del aparato para consultar, pero no guarda nada hasta que vuelve la conexión.
- **Si no encuentra la base de datos, no crea una vacía**; detiene el guardado y avisa.
- **Abrir la app no escribe nada.** Solo guarda cuando algo cambió de verdad.
- **Número de revisión (`rev`)**: cada guardado sube el número en 1 y solo se hace si nadie guardó antes (transacción). Si otra persona guardó primero, la app carga sus cambios y avisa, en vez de pisarlos.
- **Freno de seguridad**: si un guardado borraría más de un día de registro o más de una cisterna de una sola vez, se detiene y avisa.
- **Versión de la app (`schema`)**: una copia vieja de la app que encuentra una versión más nueva deja de guardar y pide recargar.
- **Sitios de prueba (Netlify deploy previews, localhost)**: solo lectura. Solo `pedidos-esa.netlify.app` y `lustrous-gnome-afff44.netlify.app` guardan.
- **Respaldo diario automático**: `gasolineras/datos/respaldos/AAAA-MM-DD` con los datos como estaban antes del primer guardado del día.
- **Importar** pide confirmación y descarga un respaldo antes de reemplazar.
- Las fechas usan la hora local (Honduras), no UTC.

## 2. Reglas de Firestore (`firestore.rules`)

Publicarlas **después** de que la versión con estas protecciones esté en vivo
(Firebase Console → Firestore → Reglas). Impiden borrar la base, exigen que cada guardado
suba la revisión en 1, y permiten agregar respaldos diarios sin poder cambiarlos ni borrarlos.

## 3. Recuperación en Google Cloud (requiere plan Blaze)

- **Point-in-time recovery (PITR)**: versiones por minuto de los últimos 7 días.
- **Respaldos programados**: diarios, guardados hasta 14 semanas.
- Poner una alerta de presupuesto (por ejemplo, US$5). Con ~9 KB de datos el costo es prácticamente cero.

No subir respaldos de datos a GitHub: el repositorio es público.
