# Nivel 2 (datos sucios): bitácora de aprendizaje

**Estado:** limpieza completada · **Última actualización:** 6 de diciembre de 2026

## Objetivo
Limpiar una versión con problemas del mismo caso logístico del nivel 1. Los datos son **ficticios** (generados con ayuda de IA). Si la limpieza está bien, se recuperan las cifras del nivel 1.

## Cifras de control
| Control | Antes | Después |
|---|---|---|
| Filas de pedidos | 15,372 | 15,132 |
| Pedidos distintos | | 6,000 |
| Unidades pedidas | | 943,092 |
| Suma de CostoFlete | | 766,452.23 |
| Líneas "Sin asignar" | | 302 |
| Productos | 126 | 120 |
| Categorías | 22 | 5 |
| Regiones de clientes | 11 | 3 |
| Filas de Metas | 5 | 115 |

## Problemas y cómo los resolví
| Tabla | Problema | Solución |
|---|---|---|
| Pedidos | `AlmacenID` con espacios y minúsculas | Recortar y MAYÚSCULAS |
| Pedidos | Filas de prueba (`TEST...`) | Filtro "No comienza con" |
| Pedidos | Líneas repetidas | Quitar duplicados por `PedidoID` + `Linea` |
| Pedidos | Fechas en dos formatos | Verifiqué el rango y que ningún despacho fuera anterior al pedido | 
| Pedidos | `PrecioUnitario` con "S/" y vacíos | Reemplazar, pasar a decimal y traer el precio de lista con merge | Este fue dificil porque previo a ello tuve que modificar el tipo de dato en cada origen ya que al llegar a la consulta de pedidos ya se encontraba transformado el dato lo cual impedia arreglar los errores
| Pedidos | `CantidadPedida` y `CostoFlete` como texto | Quitar " und", cambiar coma por punto (este punto es importante porque de acuerdo a la configuracion el sistema podria entender la coma como el separador de miles, alterando datos como 12,5 por 12500) |
| Pedidos | `TransportistaID` vacío | Valor `SIN` y fila en la dimensión (Introducir datos + anexar) |
| Productos | Llave repetida y categorías inconsistentes | Quitar duplicados, recortar, capitalizar |
| Clientes | Regiones inconsistentes | Recortar, capitalizar |
| Metas | Una columna por mes | Anular dinamización de otras columnas |

## Lo que aprendí
- **Orden de los pasos:** normalizar texto, quitar duplicados y recién después convertir tipos.
- **Un error se corrige donde nace:** el error de "S/" venía del paso `Tipo cambiado` de una consulta de origen, y cambiar la columna a texto más adelante no lo arreglaba.
- **Conversiones silenciosas:** `12,5` puede leerse como 125 según la configuración regional. Unifiqué el texto antes de tipar.
- **Merge con externa izquierda:** conserva todos los pedidos, aunque falte el producto. Con interna se perderían filas sin aviso. Antes del merge hay que quitar duplicados de la dimensión.
- **Filtros por patrón** funcionan con datos nuevos; una lista de valores marcados, no.
- **Perfil de columna:** conviene cambiarlo a "todo el conjunto de datos"; con las primeras 1000 filas vi 19 valores y eran 20.
- **Formato largo:** conviene para modelar; un mes nuevo es una fila, no una columna.

## Error que me enseñó algo
Creí que `AlmacenID` estaba limpia porque veía 5 valores, pero estaba mirando la tabla de dimensión, no la de pedidos.

## Pendiente
- [ ] Dejar cargadas solo las consultas finales
- [ ] Modelo estrella y tabla calendario
- [ ] Medidas DAX
- [ ] Reporte
- [ ] Seguridad por región

## En mis palabras
_¿Qué problema fue el más difícil de detectar?_

El problema mas difícil de detectar me fue el de tener que cambiar el tipo de dato de ambos origenes de precio unitario , ya que cambiarlo en la consulta final no arregla el problema , ya que al formarse el tipo de dato ya se carga mal.
