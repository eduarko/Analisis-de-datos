# Sesión 9: inteligencia de tiempo

**Estado:** completada · **Fecha:** 14 de diciembre de 2026

Datos 100% **ficticios** (generados con ayuda de IA).

## Lo que hice
- [x] Creé medidas de venta acumulada del año, del año anterior, variación porcentual y mes anterior.
- [x] Comprobé los resultados en una matriz por mes.
- [x] Crear la medida de venta de tres meses móviles.

## Resultados
| Mes | Venta | Venta YTD | Año anterior | Variación |
|---|---|---|---|---|
| Agosto de 2026 | 2,426,706.93 | 19,369,759.48 | 2,150,915.57 | 12.82% |
| Septiembre de 2026 | 2,543,985.19 | 21,913,744.67 | 1,999,304.14 | 27.24% |
| Octubre de 2026 | 2,738,076.62 | 24,651,821.29 | 1,705,530.29 | 60.54% |

El acumulado cuadra: agosto + septiembre + octubre = 24,651,821.29.

## Lo que aprendí

### Funciones
| Función | Qué hace |
|---|---|
| `TOTALYTD` / `DATESYTD` | Acumulado del año |
| `SAMEPERIODLASTYEAR` | El mismo periodo del año anterior |
| `DATEADD` | Desplaza el periodo completo (un mes atrás, por ejemplo) |
| `DATESINPERIOD` | Una ventana móvil de fechas |

```
Venta YTD = TOTALYTD ( [Venta], Calendario[Date] )

Venta año anterior =
CALCULATE ( [Venta], SAMEPERIODLASTYEAR ( Calendario[Date] ) )

Variación vs año anterior % =
DIVIDE ( [Venta] - [Venta año anterior], [Venta año anterior] )

Venta 3 meses móviles =
CALCULATE ( [Venta],
    DATESINPERIOD ( Calendario[Date], MAX ( Calendario[Date] ), -3, MONTH ) )
```

### Reglas a recordar
- Estas funciones se usan con la columna de fecha de `Calendario`, nunca con la del hecho. La fecha del hecho tiene huecos (solo los días con pedidos) y las funciones necesitan fechas continuas.
- La tabla debe estar marcada como tabla de fechas.
- La ventana de `DATESINPERIOD` incluye el mes actual: "este mes y los dos anteriores" son 3 meses.
- Un blanco no es un cero. Sin datos de 2024, la comparación de 2025 queda en blanco.
- Los datos llegan hasta el 15 de noviembre de 2026. Comparar ese mes parcial con noviembre de 2025 completo daría una caída falsa. Conviene avisarlo en el reporte con un cuadro de texto y una medida con la última fecha:

```
Última fecha con datos = MAX ( Pedidos[FechaPedido] )
```

## Error que me enseñó algo
Supuse que la ventana de dos meses era "un rango de 2 meses", pero incluye el mes actual y por en realidad son 3. Los argumentos de las funciones de tiempo deben de leerse con cuidado.

## Pendiente
- [ ] Medidas semiaditivas (stock de cierre)
- [ ] Funciones estadísticas y grupos de cálculo
- [ ] Reporte
- [ ] Seguridad por región

_¿Qué comparación en el tiempo harías en tu trabajo y cómo evitarías que un periodo incompleto confunda al lector?_

Para el seguimiento diario compararía el día actual con el mismo día de la semana del año anterior, y acompañaría la cifra con un breve análisis del motivo.

