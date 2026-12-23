# Mercado Flash — App de Tienda
© 2026 Force Studios. Todos los derechos reservados.

**URL HTTPS (GitHub Pages):** https://luiscasarubias-cmyk.github.io/mercado-flash-tienda/

## Funciones
- **Modo Cliente:** catálogo filtrable por marca y búsqueda, stepper `+ / -`, selector de forma de pago y envío de pedido formateado por WhatsApp (`wa.me`).
- **Modo Dueño:** KPIs del día, tabla de ventas agrupada por marca, alta/gestión de inventario, historial de tickets y configuración de tienda.
- **Escáner de código de barras:** cámara en vivo por HTTPS (`BarcodeDetector` + fallback `@zxing/library`) y soporte para lector físico USB/Bluetooth.
- **Excel real (`.xlsx`):** exportación de 3 hojas (`Ventas_Dia`, `Resumen_por_Marca`, `Inventario_Actual`), plantilla descargable e importación `.xlsx`/`.csv`.

## Nota de seguridad y privacidad
- Todo corre en local (`localStorage`: `mf_store_v1`). Cero secretos, cero servidores externos con llaves.
