# fotoarca — Documento de diseño

Fecha: 2026-12-02 · Estado: borrador para aprobación

## 1. Intención

El usuario va a formatear **una partición** de un disco que tiene varias. Antes de hacerlo quiere poner a salvo sus fotos (y, en general, sus archivos personales) moviéndolos a las otras particiones del mismo disco. Tiene **poco espacio libre**, así que la herramienta debe aprovecharlo bien y evitar guardar duplicados.

Lo más importante es **no perder nada**: ni archivos ni metadata. Eso incluye el EXIF (fecha de captura, cámara, GPS) y las fechas del sistema de archivos (creación y modificación). El proceso debe poder pausarse y retomarse, y el usuario debe poder supervisarlo con facilidad desde un dashboard web.

## 2. Objetivos, no-objetivos y anti-objetivos

**Objetivos**
- Inventariar todo el contenido de las particiones elegidas en modo de solo lectura.
- Identificar imágenes y videos por extensión, formato real, tamaño, fechas, resolución y metadata.
- Detectar duplicados exactos y proponer qué copia conservar.
- Proponer una reorganización (por año/mes, por lugar o conservando la estructura) y simularla sin tocar nada (dry run).
- Calcular el espacio libre por partición y cuánto se liberaría o consumiría con el plan.
- Ejecutar los movimientos con verificación de integridad, checkpoints, reanudación y deshacer.
- Mostrar todo en un dashboard web local con el progreso en vivo.

**No-objetivos (por ahora)**
- Reconocimiento de caras, edición de fotos o sincronización con la nube.
- Borrar automáticamente imágenes "parecidas". Solo se sugieren, y decide el usuario.
- Formatear la partición. La herramienta solo la deja vacía de archivos personales.
- Mover programas o archivos del sistema.

**Anti-objetivos (aunque "funcione", sería un fracaso si…)**
- Se pierde un archivo, o una foto pierde su EXIF o su fecha de creación.
- El usuario tiene que confiar a ciegas: no puede ver qué se va a hacer antes de hacerlo.
- Una interrupción (corte de luz, cierre) deja archivos a medias o en un estado desconocido.
- El escaneo dispara la descarga de archivos de OneDrive que solo están en la nube.

## 3. Restricciones

- **Plataforma:** Windows 10/11 con particiones NTFS. *(Decisión mía.)*
- **Mismo disco físico:** mover entre particiones no libera espacio en total, solo lo traslada. El ahorro real viene de eliminar duplicados y de no copiar lo que no hace falta.
- **Poco espacio:** un movimiento entre particiones es copiar → verificar → borrar el origen, y la copia necesita espacio libre en el destino *antes* de liberar el origen. Hay que planificar por lotes que quepan.
- **Fechas en Windows:** `shutil.copy2` no conserva la fecha de creación. Hay que restaurarla de forma explícita (por ejemplo, con `SetFileTime` vía `pywin32` o `ctypes`).
- **Rutas largas:** se necesita soporte para rutas de más de 260 caracteres (prefijo `\\?\`).
- **Sin permisos de administrador** para el uso normal.
- **Sin internet:** la geolocalización a nombre de lugar se hace localmente (`reverse_geocoder`).

## 4. Enfoques considerados

| Enfoque | Descripción | Ventajas | Costos |
|---|---|---|---|
| **A. Motor Python + servidor local + dashboard web** ✅ | Un proceso en Python escanea, analiza y mueve, y guarda el estado en SQLite. Sirve un dashboard HTML en `localhost` con el progreso en vivo y botones para pausar, reanudar, aprobar y deshacer. | Es exactamente lo que se pidió; supervisión en vivo; el motor también se puede usar desde la consola. | Algo más de trabajo que B. |
| B. Línea de comandos + reportes HTML estáticos | Cada comando genera un reporte que se abre en el navegador. | Más simple. | Sin progreso en vivo ni botones; supervisar es incómodo. |
| C. App de escritorio (estilo LocalLens: Tauri + React + Python) | Programa instalable. | Experiencia de "programa". | Mucho más trabajo y sin beneficio real para una herramienta que se usa pocas veces. |

**Elegido: A** (lo aprobó el usuario). B se descartó porque no permite supervisar en vivo, y C porque su complejidad no aporta nada al objetivo.

Del repo LocalLens se toman **solo ideas, no código** (su licencia es ambigua: AGPL-3.0 o MIT): un backend FastAPI local, `Pillow-HEIF` y `rawpy` para los formatos, `reverse_geocoder` sin conexión, el patrón "rápido primero, preciso después" y el principio de no modificar nunca el original.

## 5. Arquitectura

```
┌─────────────── Navegador (localhost) ───────────────┐
│  Dashboard HTML + JS (sin build): vistas y acciones │
└───────────────▲─────────────────────┬───────────────┘
                │ JSON / SSE          │ acciones
┌───────────────┴─────────────────────▼───────────────┐
│ Servidor FastAPI (uvicorn, solo 127.0.0.1 + token)  │
├──────────────────────────────────────────────────────┤
│ Motor: Escáner → Metadata → Hashes/Duplicados →     │
│        Planificador → Ejecutor → Deshacer/Reportes  │
│ Control de tareas: un trabajo a la vez, pausa/cancela│
├──────────────────────────────────────────────────────┤
│ SQLite (modo WAL): inventario, plan, diario, eventos│
└──────────────────────────────────────────────────────┘
```

La base de datos vive **fuera de la partición que se va a formatear**: la elige el usuario al crear la "sesión de trabajo", en una de las particiones que se conservan.

### 5.1 Configuración
Un archivo `fotoarca.yaml` por sesión de trabajo:
- particiones/raíces a escanear y cuál es la **partición a evacuar**;
- particiones de destino, con un **margen mínimo de espacio libre** (por ejemplo, 5 % o X GB);
- exclusiones (patrones glob y carpetas). Por defecto: `Windows`, `Program Files*`, `ProgramData`, `$Recycle.Bin`, `System Volume Information`, temporales, cachés de navegadores y `node_modules`. `AppData` queda excluido por defecto, salvo las carpetas de medios conocidas (WhatsApp Desktop, Telegram);
- plantilla de organización (ver 5.6);
- tipos de archivo considerados "medios" (imágenes, RAW, videos) y si se incluyen otros archivos personales.

### 5.2 Escáner (solo lectura)
- Recorre con `os.scandir`, de forma iterativa, con una **cola de carpetas persistida** en SQLite (`pendiente / hecha / error`). Ese es su checkpoint: al reanudar, sigue con las carpetas pendientes.
- Registra por archivo: ruta, tamaño, fechas de creación, modificación y acceso, atributos y extensión.
- **No sigue** puntos de reanálisis (*reparse points*, uniones o enlaces simbólicos) y **no abre** archivos que solo están en la nube (atributos `RECALL_ON_DATA_ACCESS`, `RECALL_ON_OPEN` u `OFFLINE`): los marca como "solo en la nube".
- Detecta el **tipo real** por la firma del archivo (magic bytes), no solo por la extensión.
- Escribe por lotes en transacciones (por ejemplo, cada 500 archivos o cada 2 s) para ser rápido y poder retomar.
- Es reescaneable: un archivo con el mismo tamaño y la misma fecha de modificación no se vuelve a procesar.

### 5.3 Extracción de metadata
- Usa **ExifTool** (incluido junto a la herramienta y llamado en modo por lotes con `-json`) como lector principal: cubre JPG, HEIC, RAW y videos. `Pillow` y `pillow-heif` se usan para dimensiones y miniaturas. *(Decisión mía.)*
- Guarda: fecha de captura (`DateTimeOriginal` → `CreateDate` → fecha del nombre de archivo, por ejemplo `IMG-20190704-WA0001` → fecha del sistema de archivos, en ese orden y registrando **de dónde salió**), cámara, dimensiones, GPS y duración (en videos).
- Es de **solo lectura**: nunca escribe metadata en los originales.

### 5.4 Grupos de archivos
Los archivos que van juntos se tratan como una unidad y se mueven juntos: RAW+JPG con el mismo nombre, Live Photos (HEIC/JPG + MOV), sidecars (`.xmp`, `.aae`, `.thm`) y JSON de Google Takeout.

### 5.5 Duplicados
- **Exactos**, en tres pasos de menor a mayor costo: mismo tamaño → hash parcial (primeros y últimos 64 KB) → hash completo (BLAKE3). Solo se calcula el hash completo de los candidatos.
- **Qué copia conservar:** la que tenga más metadata (EXIF/GPS) y la fecha de captura más antigua. Si empatan, se prefiere la que está en la partición que se conserva y la ruta más "humana" (no `Downloads`, no `temp`). El usuario puede cambiar la elección.
- **Parecidos** (etapa opcional): hash perceptual (`imagehash`, pHash/dHash), solo como sugerencia en el dashboard y nunca con acción automática.

### 5.6 Planificador y simulación (dry run)
- Genera un **plan**: una lista de operaciones `{grupo, origen, destino, acción, motivo, bytes}`.
  - Acciones: `mover`, `cuarentena` (duplicado), `conservar` (ya está bien), `omitir` (excluido, en uso o solo en la nube).
- Ofrece varias **plantillas de destino**:
  - `{año}/{año}-{mes}` (por defecto para fotos);
  - `{año}/{año}-{mes} {lugar}` (lugar obtenido del GPS con `reverse_geocoder`);
  - `conservar estructura` (replica la ruta original bajo una carpeta raíz);
  - `por tipo` (`Fotos/`, `Videos/`, `RAW/`).
- **Colisiones de nombre:** nunca sobrescribe. Si el contenido es idéntico, se trata como duplicado; si es distinto, agrega el sufijo `_1`, `_2`…
- **Simulación de espacio:** aplica el plan en orden sobre un modelo del espacio libre de cada partición y **divide el plan en lotes** que siempre respetan el margen mínimo. Si el plan no cabe, lo dice claramente y propone qué dejar fuera.
- El plan se **congela** (se guarda con un ID) y el usuario lo **aprueba** antes de ejecutar. Ejecutar un plan no aprobado no es posible.

### 5.7 Ejecutor (con checkpoints)
Cada operación sigue una máquina de estados registrada en el **diario** (SQLite) *antes* de cada paso:

```
PENDIENTE → COPIANDO → COPIADO → VERIFICADO → ORIGEN_ELIMINADO → HECHO
                 ↘ ERROR (con motivo; no bloquea el resto)
```

- **Misma partición:** se usa un `rename` atómico; no hace falta copiar.
- **Entre particiones:**
  1. comprobar que hay espacio y que se respeta el margen;
  2. copiar a un nombre temporal `*.fotoarca-tmp` en el destino;
  3. `fsync`;
  4. verificar el hash del destino contra el hash del origen;
  5. restaurar las fechas de creación, modificación y acceso y los atributos;
  6. renombrar al nombre final (sin sobrescribir);
  7. eliminar el origen.
- **Recuperación al reiniciar:** cada estado intermedio tiene una regla de reconciliación. Por ejemplo: si existe un `*.fotoarca-tmp` a medias, se borra y se repite; si el destino final existe con el hash correcto y el origen también, se borra el origen; si el origen ya no existe, se verifica el destino y se marca como `HECHO`.
- **Pausa y cancelación:** se revisan entre archivos y nunca a mitad de una copia, salvo cancelación forzada (y en ese caso aplica la regla del temporal).
- **Archivos en uso o sin permiso:** se omiten, se registran y quedan para reintentar.
- **Checkpoints con nombre:** al terminar cada lote se guarda un punto de control (posición en el diario + estadísticas) visible en el dashboard. Retomar = continuar desde las operaciones no terminadas.

### 5.8 Cuarentena y eliminación definitiva
- Los duplicados no se borran: se mueven (con `rename`) a `\_fotoarca_cuarentena\` **en su misma partición**, conservando su ruta relativa.
- Mover a cuarentena **no libera espacio** por sí solo. Para liberarlo, la **purga** se hace de forma explícita desde el dashboard, con confirmación y con el resumen de lo que se eliminará.
- Los duplicados que estén en la partición que se va a formatear no necesitan cuarentena: basta con no copiarlos, y desaparecen con el formateo. El manifiesto deja constancia de ellos.

### 5.9 Deshacer
- Desde el diario se puede revertir una operación, un lote o todo hasta un checkpoint. La reversión ejecuta el movimiento inverso con el mismo ciclo de copiar → verificar → borrar.
- Lo único que no se puede deshacer es una purga ya confirmada, y el dashboard lo advierte.

### 5.10 Reportes y manifiesto
- Al terminar, se exporta un **manifiesto** (CSV + JSON) a una partición que se conserva: cada archivo con su ruta original, su ruta final, el hash y la acción realizada.
- **Verificación posterior al formateo:** el comando `fotoarca verificar` recorre el manifiesto y confirma que cada archivo existe en su destino con el hash correcto.

### 5.11 Servidor y dashboard
- FastAPI + uvicorn escuchando **solo en `127.0.0.1`**, con un token aleatorio en la URL que se abre al arrancar.
- HTML + JS sin paso de compilación (por ejemplo, un archivo `app.js` con fetch y SSE). Los gráficos se hacen con una librería ligera incluida localmente.
- **Vistas:**
  1. **Resumen:** particiones con el espacio usado, el espacio libre y el proyectado tras el plan; total de fotos y videos; duplicados; tarea en curso.
  2. **Explorador:** árbol de carpetas con tamaño y cantidad de medios; filtros por tipo, fecha y partición.
  3. **Distribución:** fotos por año y mes, por tipo, por partición y por cámara; mapa de calor de las carpetas más pesadas.
  4. **Duplicados:** grupos con miniaturas, la copia elegida para conservar y la opción de cambiarla.
  5. **Plan:** tabla de origen → destino con su motivo; espacio liberado o consumido por partición; lotes; botón "Aprobar plan".
  6. **Ejecución:** progreso general y por lote, velocidad, tiempo estimado, operaciones pendientes, hechas y con error; botones pausar, reanudar y cancelar.
  7. **Historial y checkpoints:** lista de checkpoints, deshacer por lote, eventos y errores.
- Línea de comandos equivalente: `fotoarca escanear | analizar | planear | ejecutar | deshacer | verificar | servir`.

## 6. Modelo de datos (orientativo)

`sesion`, `particion`, `carpeta_cola`, `archivo` (ruta, tamaño, fechas, atributos, tipo, estado de la nube), `media` (metadata EXIF y origen de la fecha), `hash` (parcial y completo), `grupo` / `grupo_miembro`, `duplicado_grupo`, `plan`, `plan_op`, `diario_op` (estado, intentos, error, marcas de tiempo), `checkpoint`, `evento`.

## 7. Etapas de entrega

1. **Inventario de solo lectura:** configuración, escáner con cola reanudable, SQLite, metadata básica y un dashboard de solo lectura (Resumen, Explorador, Distribución). *No escribe nada fuera de su propia base de datos.*
2. **Análisis y propuestas:** metadata completa, grupos, hashes, duplicados exactos, planificador con plantillas, simulación de espacio, y las vistas de Duplicados y Plan. *Sigue sin tocar archivos.*
3. **Movimientos seguros:** ejecutor con diario, verificación, restauración de fechas, reconciliación tras interrupciones, cuarentena, purga, deshacer, checkpoints, manifiesto y `verificar`.
4. **Extras opcionales:** imágenes parecidas, nombres de lugar en las carpetas, mejoras visuales.

## 8. Pruebas

- Pruebas unitarias sobre carpetas temporales con archivos de ejemplo (JPG con GPS, HEIC, RAW+JPG, Live Photo, nombres repetidos, rutas largas).
- **Pruebas de interrupción:** matar el proceso en cada estado de la máquina de estados y comprobar que, al reanudar, no se pierde ni se duplica nada.
- **Prueba de conservación de la metadata:** comparar EXIF y fechas de creación y modificación antes y después de cada movimiento.
- Una prueba manual guiada en Windows con una partición pequeña (o un VHD) antes de usarla con los datos reales.

## 9. Decisiones que tomé yo (revisables)

- Windows 10/11 y NTFS como plataforma única.
- ExifTool como lector principal de metadata (más completo que Pillow para HEIC, RAW y videos).
- BLAKE3 para los hashes y el hashing en tres pasos.
- La base de datos y el manifiesto se guardan fuera de la partición a evacuar.
- Duplicados a cuarentena, nunca borrado directo; la purga es explícita.
- Videos incluidos como "medios", junto con las fotos.
- AppData excluido por defecto, salvo las carpetas de medios conocidas.

## 10. Lo que queda a criterio de quien implemente

Las librerías concretas de UI y gráficos, el esquema exacto de SQLite, el tamaño de los lotes de escritura, el aspecto visual del dashboard y la estructura interna de los módulos de Python.
