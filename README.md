# fotoarca

Herramienta para escanear un disco, inventariar y organizar fotos, y reubicarlas entre particiones de forma segura antes de formatear, conservando la metadata original (EXIF, GPS y fechas del sistema de archivos).

## Objetivos

- Inventario completo en modo de solo lectura.
- Detección de duplicados exactos y de imágenes visualmente similares.
- Propuestas de organización por año, mes, lugar o tipo, con simulación (dry run).
- Movimientos con verificación de integridad, checkpoints, reanudación y deshacer.
- Dashboard web local para supervisar todo el proceso.

## Etapas

1. Escáner de solo lectura con inventario (SQLite).
2. Análisis, duplicados y propuestas de reorganización.
3. Movimientos con checkpoints, validación y recuperación.

> Estado: fase de diseño.
