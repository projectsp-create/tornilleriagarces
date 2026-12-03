# Tornillería POS

Programa de inventario, punto de venta y contabilidad para una tornillería. Versión 1 (diciembre de 2026).

## Qué trae

- **Punto de venta:** se busca por código o descripción. Calcula el cambio, admite varias formas de pago (efectivo, Nequi, Daviplata, transferencia, tarjeta y fiado), imprime el comprobante y permite anular ventas.
- **Productos e inventario:** viene con 539 productos cargados de los 4 proveedores. Cada uno tiene costo con IVA, precio de venta y margen, y el stock se actualiza solo. Muestra alertas de agotado o por pedir, permite ajustes por conteo físico y exportar a Excel.
- **Compras:** registro manual o **importación del Excel del proveedor**. Si el producto ya existe, solo suma la cantidad; si no, lo crea. El costo se recalcula como costo promedio. Las compras a crédito quedan como cuentas por pagar.
- **Gastos:** arriendo, recibos, fletes, etc. Se marca si se pagaron con la caja o con plata propia.
- **Caja diaria:** se abre con la base y al cerrar se escribe el conteo. El programa muestra cuánto debía haber y la diferencia.
- **Reportes:** estado de resultados por día, semana, mes, año o rango. Incluye ganancia bruta y neta, margen, meta, punto de equilibrio, productos que más ganancia dejan, ventas por categoría y forma de pago, y datos para el contador. Todo se exporta a Excel.
- **Kardex** por producto: entradas, salidas y saldo.
- **Configuración:** datos del negocio para el comprobante, IVA, margen sugerido, meta, base de caja, listas, proveedores, respaldo y restauración.

## Cómo instalarlo (gratis, en GitHub Pages)

1. Crear un repositorio en GitHub (por ejemplo `tornilleria-pos`) y subir `index.html`.
2. En el repositorio entrar a **Settings → Pages**, elegir la rama `main` y la carpeta `/ (root)`, y guardar.
3. En uno o dos minutos queda publicado en `https://SU-USUARIO.github.io/tornilleria-pos/`.
4. En el PC de la tienda, abrir ese link en Chrome y elegir **⋮ → Transmitir, guardar y compartir → Instalar página como app**. Así queda con su propio ícono.

También funciona abriendo `index.html` directamente desde el PC.

## Dónde se guardan los datos (versión 1)

En el navegador del equipo donde se usa. Por eso:

- Siempre hay que usar **el mismo equipo y el mismo navegador**.
- Conviene descargar un **respaldo** desde Configuración cada semana y guardarlo en el correo o en una memoria.
- Borrar los datos de navegación de Chrome borra la información.

## Fase 2 (nube y venta a más negocios)

La carpeta `supabase/schema.sql` trae la base de datos para Supabase. Está pensada para **varias tiendas en un solo proyecto**, de modo que cada cliente que compre el programa ve solo sus datos, con usuarios dueño, vendedor y contador. Con eso se puede:

- usar el programa desde el celular y el PC al mismo tiempo,
- dar usuarios a los empleados con permisos limitados,
- dejar que el contador entre a ver los reportes,
- cobrar una mensualidad por negocio.

Pendiente para fases siguientes: facturación electrónica DIAN a través de un proveedor tecnológico autorizado, impresora térmica de 80 mm y lector de código de barras (este último ya funciona: el lector "escribe" el código y Enter lo agrega).
