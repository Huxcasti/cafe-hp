# Café HP · Demo Huxcasti

Prototipo HTML/CSS/JS estático. No procesa cobros, no autentica usuarios ni comparte datos entre dispositivos. Usar exclusivamente datos ficticios. Las pestañas del mismo navegador y origen se sincronizan por localStorage; activar sonido en Cocina. Los roles de empleados y recompensas son ilustrativos. Los productos nuevos, precios, tiempos, espacios y reglas de puntos requieren confirmación del dueño. No incluye IVU. El manifiesto permite experimentar con instalación en navegadores compatibles (sin garantía de instalación/offline). Para mesas se puede usar `?mesa=1` y para cocina `?vista=cocina`.

Prueba: añadir producto, elegir servicio al auto, especificar vehículo, enviar orden de prueba; abrir la web en otra pestaña del mismo navegador, ir a Cocina, marcar en preparación y lista; volver a Mis pedidos, seleccionar estacionamiento, pulsar Ya llegué; confirmar entrega desde Cocina. Probar también recogido, mesa, eventos, inventario y recompensas.

Antes de producción: base de datos exclusiva, autenticación y autorización real por rol, aislamiento de órdenes por cliente, validación de precios y disponibilidad en servidor, transacciones de stock/parking, notificaciones entre dispositivos, procesador de pagos autorizado y webhooks verificados, impuestos y política de alcohol, pruebas y aprobación del comercio.

Catálogo v2: precios publicados según los menús facilitados por el negocio. Productos sin precio confirmado se muestran como pendientes y no pueden añadirse al carrito. Personalizaciones de café y desayuno según tarifas publicadas. Se actualiza el catálogo de prueba anterior sin borrar órdenes ni gastos locales; los productos ficticios se retiran. Los teléfonos son enlaces de llamada al negocio.
