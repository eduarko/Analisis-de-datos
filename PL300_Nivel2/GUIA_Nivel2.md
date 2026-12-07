# PL-300: Nivel 2 (datos sucios)
Datos ficticios. Es el mismo negocio del nivel 1, con problemas agregados a propósito.
Si limpias bien, vuelves a obtener las cifras correctas.

## Preparación
1. Extrae en una carpeta aparte (por ejemplo C:\proruyectos\PL300_Nivel2).
2. Guarda una COPIA de tu .pbix como PL300_Nivel2.pbix y cambia ahí el parámetro RutaDatos.
3. Es normal que algunos pasos antiguos fallen (tipos de dato, Metas cambió de forma). Corregirlos es parte del reto.

## Reglas del negocio
- Una línea de pedido es única por PedidoID + Linea.
- Los pedidos cuyo ID empieza con TEST son pruebas del sistema.
- Si falta PrecioUnitario, corresponde el PrecioLista del producto.
- Si falta el transportista, debe verse como "Sin asignar" (ID sugerido: SIN, también en la dimensión).
- Fechas con barra: día/mes/año. Decimales correctos: con punto.

## Retos
Antes de transformar, perfila sobre TODO el conjunto y anota cada problema que encuentres.
1. Pedidos: filas de más, códigos que no cruzan, números y fechas que no son lo que parecen, vacíos.
2. Productos: llave repetida y categorías inconsistentes.
3. Clientes: regiones inconsistentes.
4. Metas: dejarla con las columnas AlmacenID, Mes, MetaATiempo.

Trampa: una conversión puede no dar error y aun así dar un número equivocado. Revisa los totales.

## Cifras de control
| Control | Antes de limpiar | Después |
|---|---|---|
| Filas de pedidos | 15,372 | 15,132 |
| Pedidos distintos | | 6,000 |
| Unidades pedidas | | 943,092 |
| Unidades despachadas | | 923,954 |
| Venta (despachada x precio) | | 51,376,550.85 |
| Suma de CostoFlete | | 766,452.23 |
| Líneas "Sin asignar" | | 302 |
| Productos | 126 | 120 |
| Categorías distintas | 22 | 5 |
| Regiones de clientes | 11 | 3 |
| Filas de Metas | 5 | 115 |

(Las cifras "antes" de categorías y regiones distinguen mayúsculas y espacios, como Power Query.)
