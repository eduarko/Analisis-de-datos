# Nivel 1 (happy path): bitácora de aprendizaje

**Estado:** en curso · **Inicio:** diciembre de 2026

## Objetivo
Practicar para el PL-300 con un caso logístico de datos limpios y **ficticios** (generados con ayuda de IA).

## Datos
| Archivo | Contenido | Filas |
|---|---|---|
| `Pedidos_2025.csv` | Líneas de pedido 2025 | 7,571 |
| `Pedidos_2026.csv` | Líneas de pedido 2026 (hasta el 15/11) | 7,561 |
| `Stock_mensual.csv` | Stock a fin de mes | 13,800 |
| `Ingresos.csv` | Ingresos de mercadería | 8,828 |
| `Maestros.xlsx` | Productos, almacenes, clientes, transportistas, metas y usuarios por región | varias hojas |

## Lo aprendido hasta ahora

### Anexar consultas
| Opción | Resultado |
|---|---|
| Anexar consultas | Agrega un paso a la consulta seleccionada |
| Anexar consultas como nuevas | Crea otra consulta y deja intactas las originales |

**Cuidado:** si la consulta anexada y una de sus partes se cargan al modelo, esos datos quedan duplicados.

### Conector Carpeta
Apila los archivos de una carpeta. Un archivo nuevo con la misma estructura entra al actualizar, sin editar la consulta.

### Habilitar carga
- Al desactivarla se evita que la consulta sea una tabla del modelo.
- Las consultas que dependen de ella **siguen recibiendo los datos nuevos**.
- Es distinto de **Incluir en la actualización del informe**: ahí la tabla está en el modelo, pero no se recarga.

## Mis comprobaciones
- [x] Total de líneas de pedido: 15,132
- [x] Fechas con tipo Fecha
- [x] Una sola consulta `Pedidos` cargada
- [ ] Conexión por carpeta
- [ ] Parámetro `RutaDatos`

## Error que me enseñó algo
Tomé las 15,132 filas como si fueran solo de 2025. Era el total de los dos años; 2025 tiene 7,571.

## Pendiente del nivel 1
- [ ] Perfilado de columnas
- [ ] Transformaciones (agrupar, combinar)
- [ ] Modelo estrella y tabla calendario
- [ ] Medidas DAX
- [ ] Reporte
- [ ] Seguridad por región

## En mis palabras
_(¿Dónde usarías esto en el trabajo?)_
Lo utilizaría para consolidar rápidamente los archivos de una carpeta , en lugar de abrir archivo por archivo y consolidarlos en un mismo excel de forma manual
