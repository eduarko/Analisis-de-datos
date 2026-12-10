# Sesión 5: cardinalidad, relaciones y propiedades del modelo

**Estado:** completada · **Fecha:** 9 de diciembre de 2026

Datos 100% **ficticios** (generados con ayuda de IA).

## Lo que hice
- [x] Relacioné `Stock`, `Ingresos` y `Metas` con `Almacenes`, `Productos` y `Calendario`.
- [x] Verifiqué el modelo con una matriz: suma de `CantidadPedida` = 943,092.
- [x] Probé el efecto de **Resumir por** en `Calendario[Año]`.
- [x] Ordenar `Calendario[Mes]` por `MesNum`.
- [x] Ocultar las claves de las tablas de hechos.
- [x] Renombrar las columnas `Region` como `RegionCliente` y `RegionAlmacen`.

## Lo que aprendí

### Cardinalidad
| Tipo | Cuándo |
|---|---|
| Uno a varios (1:\*) | Dimensión con hecho; es la normal |
| Uno a uno (1:1) | Misma clave única en ambas; poco común |
| Varios a varios (\*:\*) | Señal de duplicados o de una dimensión mal diseñada |

### Dirección del filtro
- **Única** por defecto: del lado uno hacia el lado varios.
- **Ambas** puede dar filtros inesperados, ambigüedad, peor rendimiento y riesgos con seguridad por filas.

### Propiedades de tablas y columnas
- **Ocultar** una clave la quita del panel de campos, pero sigue sirviendo para relaciones, DAX y seguridad. No es una medida de seguridad.
- **Resumir por** controla si una columna numérica se suma sola. Los campos para agrupar, como año o línea, van en **No resumir**; los porcentajes, en **Promedio**.
- Un identificador numérico (como un código postal) mejor como **texto** en Power Query.
- **Ordenar por columna** evita que los meses salgan alfabéticos.

### Decisión de región
Elegí la región del **cliente**: el gerente regional ve los clientes de su región.
Consecuencia: `Stock` e `Ingresos` no tienen `ClienteID`, así que no se filtrarían. Para cubrirlas, la seguridad también necesita un filtro por almacén.

## Error que me enseñó algo
Para el código postal elegí **No resumir**, pero un identificador debería ser texto desde Power Query, para que nadie lo sume y no pierda ceros a la izquierda.

## Pendiente
- [ ] Dimensiones con varios roles (fechas de `Pedidos`)
- [ ] Medidas DAX
- [ ] Reporte
- [ ] Seguridad por región (cliente y almacén)

## En mis palabras
_¿Por qué elegí la región del cliente y qué dejó fuera esa decisión?_
Porque pensaba que a un gerente regional le interesaría saber las ventas de su región, pero esta decisión dejaba fuera la visualización del stock de los almacenes de la región, lo cual también es importante para la gestión de los productos y, por ende, las ventas.

Para cubrirlo, la seguridad también necesitaría un filtro por almacén (`RegionAlmacen`), porque `Stock` e `Ingresos` no tienen cliente.