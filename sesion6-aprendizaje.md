# Sesión 6: dimensiones con varios roles

**Estado:** completada · **Fecha:** 9 de diciembre de 2026

Datos 100% **ficticios** (generados con ayuda de IA).

## Lo que hice
- [x] Mantuve las cuatro relaciones entre `Calendario` y las fechas de `Pedidos`, con una sola activa (`FechaPedido`).
- [x] Creé dos medidas de unidades despachadas: una por fecha de pedido y otra por fecha de despacho.
- [x] Comprobé que los totales coinciden (923,954) aunque cada año reparte distinto.
- [x] Completé los pendientes de la sesión 5: ordenar `Mes` por `MesNum`, ocultar claves y renombrar las dos regiones.

## Resultados
| Año | Por fecha de pedido | Por fecha de despacho |
|---|---|---|
| 2025 | 463,692 | 459,739 |
| 2026 | 460,262 | 464,215 |
| Total | 923,954 | 923,954 |

Diciembre de 2025: 58,325 por pedido y 56,129 por despacho, porque algunos pedidos de fin de año salen en enero.

## Lo que aprendí

### Dimensión con varios roles
Una misma dimensión que cumple varios papeles. `Calendario` sirve a cuatro fechas de `Pedidos`, y cada una responde una pregunta distinta: cuándo se vendió, cuándo se prometió, cuándo salió y cuándo llegó.

| Opción | Cómo | Ventaja | Costo |
|---|---|---|---|
| Relaciones inactivas + `USERELATIONSHIP` | Una sola tabla de fechas | Modelo simple | Una medida por rol |
| Calendarios duplicados | Una tabla por rol | Segmentadores independientes | Más tablas y relaciones |

### USERELATIONSHIP
```
Unidades despachadas (por despacho) =
CALCULATE (
    SUM ( Pedidos[CantidadDespachada] ),
    USERELATIONSHIP ( Calendario[Date], Pedidos[FechaDespacho] )
)
```
- Activa una relación **solo dentro de esa medida**.
- **No crea** relaciones: la relación debe existir en el modelo, aunque esté inactiva. Si no existe, da error.

### Por qué no cambiar la relación activa
Si activo `FechaDespacho` en el modelo, cambia el significado de todos los visuales, segmentadores y medidas existentes sin avisar. Es mejor dejar activa la fecha que define el negocio y activar las demás dentro de la medida.

## Error que me enseñó algo
Al anotar el resultado de 2025 por despacho, intercambié dos dígitos (459,379 en lugar de 459,739). Lo detecté porque el total no sumaba 923,954. **Conviene comprobar siempre el total.**

## Pendiente
- [ ] Medidas de DAX (agregaciones, `CALCULATE`, inteligencia de tiempo)
- [ ] Reporte
- [ ] Seguridad por región (cliente y almacén)

## En mis palabras
_¿Qué pregunta de tu trabajo necesitaría la fecha de entrega y no la de pedido?_
La contabilización de los pedidos , unidades entregadas para poder hacer el análisis del ontime.