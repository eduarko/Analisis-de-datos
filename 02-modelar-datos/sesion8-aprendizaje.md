# Sesión 8: CALCULATE y contexto de filtro

**Estado:** completada · **Fecha:** 13 de diciembre de 2026

Datos 100% **ficticios** (generados con ayuda de IA).

## Lo que hice
- [x] Creé medidas con `CALCULATE`: venta de Lima, venta del canal Mayorista, venta total sin filtros y porcentaje del total.
- [x] Diagnostiqué por qué el filtro de canal no llegaba a `Pedidos`: había rutas ambiguas por la tabla de seguridad.
- [x] Probé el efecto de un segmentador de año sobre el porcentaje.
- [ ] Crear las medidas de porcentaje que respetan el segmentador.

## Resultados
| Medida | Valor |
|---|---|
| Venta Lima | 27,046,482.18 |
| Venta Mayorista | 14,612,134.42 |
| Venta total (sin filtros) | 51,376,550.85 |
| % de venta, Lima | 52.64% |

## Lo que aprendí

### CALCULATE
> Evalúa una expresión en un contexto de filtro modificado.

```
CALCULATE ( <expresión>, <filtro 1>, <filtro 2>, ... )
```

- Un filtro de `CALCULATE` **reemplaza** el filtro existente sobre la misma columna. Por eso `Venta Lima` mostró 27,046,482.18 también en las filas de Norte y Sur.
- Con filtros de otras columnas, se combinan con los que ya trae el visual.

### ALL
| Expresión | Qué quita |
|---|---|
| `ALL ( Pedidos )` | Todos los filtros que llegan a la tabla, incluidos los de las dimensiones relacionadas (año, canal, región) |
| `ALL ( Almacenes[RegionAlmacen] )` | Solo el filtro de esa columna |

Con un segmentador de año en 2025, un porcentaje con `ALL(Pedidos)` dio 49.97% (venta de 2025 entre todo el histórico) y las regiones ya no sumaban 100%.

**Regla:** para un porcentaje del total, quita solo el filtro de la columna que está en las filas del visual.

```
% de venta (región) =
DIVIDE ( [Venta], CALCULATE ( [Venta], ALL ( Almacenes[RegionAlmacen] ) ) )
```

### Rutas ambiguas en el modelo
- Entre dos tablas solo puede haber **un camino activo**.
- La tabla de usuarios por región se había relacionado sola con dos dimensiones, y Power BI se negó a activar la relación `Clientes` → `Pedidos`.
- Síntoma: una medida con `CALCULATE` y un filtro de una dimensión devolvía el total sin filtrar.
- Solución: eliminar esas relaciones. Una tabla de seguridad no es una dimensión de análisis; la seguridad se aplica con roles.

## Error que me enseñó algo
Busqué el error en la fórmula, pero la fórmula estaba bien: el problema era una relación que no se podía activar. Cuando un filtro de una dimensión no afecta a los hechos, **revisa el modelo antes que el DAX**. Una matriz con la dimensión en filas y la medida base (`[Venta]`) en valores sirve para comprobarlo.

## Pendiente
- [ ] Inteligencia de tiempo
- [ ] Reporte
- [ ] Seguridad por región (cubriendo también stock e ingresos)

## En mis palabras
_¿Qué cálculo de porcentaje del total usarías en tu trabajo y qué filtro quitarías?_
Calcularía la participación de cada tipo de pedido en el total. En el denominador quitaría solo el filtro de tipo de pedido con ALL sobre esa columna, para que los porcentajes sumen 100% dentro del periodo o la región seleccionados.