# PL-300: Nivel 1 (happy path)
Datos 100% ficticios. Ventas en soles. Pedidos del 01/01/2025 al 15/11/2026.

## Archivos
| Archivo | Contenido | Clave / grano |
|---|---|---|
| Pedidos/Pedidos_2025.csv y 2026.csv | Hechos de pedidos | PedidoID + Linea |
| Stock_mensual.csv | Foto de stock a fin de mes (30/11/2026 = último corte) | mes, almacén, producto |
| Ingresos.csv | Ingresos de mercadería | IngresoID |
| Maestros.xlsx | Productos, Almacenes, Clientes, Transportistas, Metas, Usuarios_Region | ID de cada tabla |

CSV: UTF-8, separador coma, decimal punto, fechas AAAA-MM-DD.
Si los decimales salen mal, usa "Cambiar tipo con configuración regional" > Inglés (Estados Unidos).

## Sesión 1: conectar
1. Conecta Maestros.xlsx (elige las tablas t..., no las hojas).
2. Conecta la carpeta Pedidos y combina los dos CSV. Luego repite cargando cada CSV y usando Anexar.
3. Crea un parámetro RutaDatos y úsalo en todos los orígenes.

## Sesión 2: perfilar
Activa calidad, distribución y perfil de columnas sobre todo el conjunto. Revisa tipos.

## Sesión 3: transformar
1. Crea DiasEntrega = FechaEntrega - FechaPedido.
2. Agrupa pedidos por almacén y mes (usa una consulta de referencia).
3. Combina Pedidos con Productos y compara ese resultado con una relación en el modelo.

## Sesiones 4 a 6: modelo
1. Estrella: hechos Pedidos, Stock, Ingresos; dimensiones Productos, Almacenes, Clientes, Transportistas.
2. Crea tu tabla Calendario (no viene a propósito) y márcala como tabla de fechas.
3. Fechas con varios roles: Pedido (activa), Prometida, Despacho, Entrega.
4. Ojo: Clientes y Almacenes tienen Region. Decide cuál usarás para filtrar y para RLS.
5. Relaciona Metas (grano mensual) con Calendario y Almacenes.

## Sesiones 7 a 11: DAX
Medidas: Pedidos, Unidades pedidas, Unidades despachadas, Fill rate, Venta (despachada x precio),
% a tiempo (FechaEntrega <= FechaPrometida, contando pedidos), Venta YTD y año anterior,
Stock de cierre (semiaditiva), % a tiempo vs. meta.

## Cifras de control (sin filtros)
| Control | Valor esperado |
|---|---|
| Líneas de pedido | 15,132 (2025: 7,571; 2026: 7,561) |
| Pedidos distintos | 6,000 |
| Unidades pedidas / despachadas | 943,092 / 923,954 |
| Fill rate | 97.97% |
| Venta | 51,376,550.85 |
| Venta 2025 / 2026 (por fecha de pedido) | 25,672,341.36 / 25,704,209.49 |
| % de pedidos a tiempo | 75.87% |
| Stock de cierre al 30/11/2026 | 87,500 |
| Filas Stock / Ingresos / Metas | 13,800 / 8,828 / 115 |

Nota: 2026 llega solo hasta el 15 de noviembre; compara contra el mismo periodo de 2025.

## Sesiones 12 a 16
Usa el mismo modelo: reporte de 3 páginas (servicio, ventas, inventario), drillthrough por almacén y
RLS por región con Usuarios_Region.
