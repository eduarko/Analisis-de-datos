# Sesión 4: modelo estrella y tabla calendario

**Estado:** completada · **Fecha:** 8 de diciembre de 2026

Datos 100% **ficticios** (generados con ayuda de IA).

## Lo que hice
- [x] Cargué las consultas finales al modelo.
- [x] Creé una tabla `Calendario` con DAX y la marqué como tabla de fechas.
- [x] Relacioné `Productos`, `Almacenes`, `Clientes`, `Transportistas` y `Calendario` con `Pedidos` (todas 1:*).
- [x] Probé relaciones hacia las otras fechas de `Pedidos`: quedaron inactivas.
- [ ] Relacionar `Stock`, `Ingresos` y `Metas`.

## Lo que aprendí

### Hechos y dimensiones
| | Hechos | Dimensión |
|---|---|---|
| Qué guarda | Eventos (pedido, ingreso, stock) y claves | Cosas para filtrar y agrupar (producto, almacén) |
| Crece | Mucho | Poco |

En un modelo estrella, cada dimensión se une al hecho con una relación **uno a varios**, con el filtro de la dimensión hacia el hecho.

### Por qué una tabla calendario
- Las fechas de los hechos tienen **huecos**; la inteligencia de tiempo necesita fechas continuas.
- Es un eje **compartido** entre varios hechos.
- Aporta atributos: año, mes ordenado, trimestre, semana.
- Sirve a varias fechas del mismo hecho (una activa y el resto inactivas).

```
Calendario = ADDCOLUMNS(CALENDAR(DATE(2025,1,1), DATE(2026,12,31)),
    "Año", YEAR([Date]), "MesNum", MONTH([Date]),
    "Mes", FORMAT([Date], "mmm"), "InicioMes", DATE(YEAR([Date]), MONTH([Date]), 1))
```

### Relaciones
- La dimensión debe tener **claves únicas**; si no, el modelo se vuelve ambiguo.
- Solo una relación puede estar **activa** entre dos tablas; las otras permanecen inactivas , mostrándose en líneas  punteadas. Para "ventas por mes" uso `FechaPedido`.
- Dirección de filtro: **Única** por defecto. **Ambas** puede dar filtros inesperados, ambigüedad, peor rendimiento y riesgos con seguridad por filas.

## Error que me enseñó algo
Elegí `FechaPrometida` para ventas por mes, pero esa fecha responde si cumplimos lo prometido; las ventas se miden por la fecha del pedido. Pensé que el riesgo de la dirección bidireccional eran pedidos sin almacén, pero eso es un problema de integridad de datos.

## Pendiente
- [ ] Decidir la región que se usa: la del cliente o la del almacén
- [ ] Medidas DAX
- [ ] Reporte
- [ ] Seguridad por región

## En mis palabras
_¿Cómo le explicarías a un compañero por qué hace falta una tabla calendario?_
La tabla calendario es necesaria para poder mostrar de una forma completa y ordenada los datos según la fecha, por ejemplo si no tenemos movimientos realizados en algunas fechas en nuestra data, si usaramos esa data para el dashboard, el reporte se vería incompleto , además esto nos facilita realizar operaciones con las fechas