# Sesión 3: agrupar, referencias y modos de almacenamiento

**Estado:** completada · **Fecha:** 8 de diciembre de 2026

Datos 100% **ficticios** (generados con ayuda de IA), los del nivel 2 ya limpios.

## Lo que hice
- [x] Creé `Pedidos_Resumen` como **referencia** de `Pedidos`.
- [x] Agregué `Mes` con **Inicio del mes** y agrupé por almacén y mes.
- [x] Resultado: **115 filas** (5 almacenes por 23 meses).
- [x] Dejar la carga de `Pedidos_Resumen` según su uso.

## Lo que aprendí

### Agrupar
- Para contar pedidos usé **Contar valores distintos** sobre `PedidoID`, ya que contar filas daría líneas.
- **Inicio del mes** reemplaza cada fecha por el primer día de su mes, lo que da un valor común para agrupar y sigue siendo una fecha. **Mes** (número) mezcla años.

### Referencia vs. duplicado
| | Referencia | Duplicado |
|---|---|---|
| Qué hace | Apunta al resultado de la consulta original | Copia todos los pasos |
| Si cambia la original | Se actualiza sola | No cambia |
| Rendimiento | Reutiliza el trabajo | Repite todos los pasos |

Con la referencia, quitar el filtro de pruebas en `Pedidos` cambió los valores del resumen, aunque las 115 filas seguían igual.

### Merge vs. relación
- **Merge:** une columnas en Power Query, antes de cargar.
- **Relación:** conecta tablas en el modelo. La dimensión debe tener claves únicas (lado uno) y la tabla de hechos el lado varios.
- Dimensiones: relación. Merge, solo para traer un dato que falta.

### Import, DirectQuery y DirectLake
| Modo | Datos | Característica |
|---|---|---|
| Import | Copiados en el modelo | Rápido, tan reciente como la última actualización |
| DirectQuery | En el origen, consulta en vivo | Datos al instante, más lento y con limitaciones |
| DirectLake | Tablas Delta en OneLake (Fabric) | Lee sin importar; requiere Fabric |

## Error que me enseñó algo
Vi que el resumen seguía con 115 filas al quitar el filtro de pruebas y concluí que no pasaba nada, pero cambiaban los valores. Hay que comparar totales, no solo filas.

## Pendiente
- [ ] Modelo estrella y tabla calendario
- [ ] Medidas DAX
- [ ] Reporte
- [ ] Seguridad por región

## En mis palabras
_(¿Cuándo usarías referencia y cuándo duplicado en tu trabajo?)_´
Usaría referencia cual el origen podría tener variaciones en su estructuración y duplicado cuando el origen será estático y no tendrá modificaciones.