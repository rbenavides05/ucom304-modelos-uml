# Modelos UML – Ingeniería de Software I (UCOM304), Semana 6

Archivos fuente (PlantUML) y exportaciones PNG de los diagramas de la Semana 6 | Modelado del sistema.
Universidad Espíritu Santo · Paralelo 1 · Estudiante: Rony David Benavides Quirola (Equipo 7).

## Contenido

| Carpeta | Actividad | Diagramas |
|---|---|---|
| `actividad1-tutorias/` | Actividad 1 – Del requisito al diagrama de clases (caso: Sistema de Gestión de Tutorías Académicas) | `clases_tutorias.puml` (v1) |
| `actividad2-tutorias/` | Actividad 2 – Del caso de uso al diagrama de secuencia (CU03 Reservar tutoría) | `secuencia_CU03_reservar_tutoria.puml`, `clases_tutorias_v2.puml` (v2, tras la revisión de consistencia) |
| `ae5-facturacion/` | Ae5 – Paquete de modelos UML del proyecto integrador (Sistema de Facturación, Incremento 1) | `clases_facturacion.puml`, `SEQ01_emitir_factura.puml`, `SEQ02_aplicar_descuento.puml` |
| `comun/` | Estilo compartido de los diagramas | `estilo.iuml` |

## Trazabilidad resumida (Ae5)

| Necesidad | Requisito | Caso de uso | Clases | Secuencia | Criterio |
|---|---|---|---|---|---|
| N01 Localizar clientes | RF01 | CU01 | Cliente | SEQ01 | HU03-C1 |
| N02 Productos con precio | RF03 | CU01 | Producto, TarifaIVA, LineaFactura | SEQ01 | HU01-C1, C3 |
| N03 Cálculo automático | RF04 | CU01 | Factura, LineaFactura, TarifaIVA | SEQ01, SEQ02 | HU02-C1..C3 |
| N08 Cuadre por forma de pago | RF05 | CU01 | Factura, Pago | SEQ01 | Prueba de pagos = total |
| N04 Controlar descuentos | RF06 | CU02 | Usuario, Rol, LineaFactura | SEQ02 | HU04-C1, C2 |
| N05 Rastrear descuentos | RF07 | CU02 | RegistroBitacora | SEQ02 | HU04-C3 |
| N07 Cumplimiento tributario | RF08 | CU01 | ComprobanteElectronico, Factura | SEQ01 | HU05-C1..C3 |

## Cómo regenerar las imágenes

Requiere Java y PlantUML (`plantuml.jar`). Los diagramas de clases usan el motor de diseño integrado (`!pragma layout smetana`), así que no hace falta Graphviz.

```bash
java -jar plantuml.jar -tpng */*.puml
```

## Historial de versiones de los modelos

- **v1** – Diagrama de clases de Tutorías (Actividad 1).
- **v2** – Se agrega `Estudiante.tieneReservaActivaEn(fecha, hora)` porque la secuencia de CU03 necesitaba verificar choques de horario (inconsistencia detectada en la Actividad 2).
- **Ae5** – Paquete del Sistema de Facturación: 1 diagrama de clases y 2 diagramas de secuencia.

> Uso de IA: los borradores de los diagramas se prepararon con apoyo de un asistente de IA (Claude, de Anthropic) y fueron revisados por el estudiante; el detalle está en la declaración de IA de cada documento entregado.
