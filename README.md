# PlexCapa

**PlexCapa** es una capa de rutas estables para Plex sobre rclone y 1fichier (o cualquier remoto de rclone). Plex ve una biblioteca normal; por debajo, PlexCapa mantiene un índice de los ficheros, conserva las fechas que Plex necesita y limita el escáner para que una actualización de biblioteca no sature los enlaces de descarga.

## Qué hace

- **Índice de ficheros.** `plexcapa index` lista el remoto con rclone y guarda en SQLite cada fichero: carpeta raíz, ruta, tamaño, hash y fechas.
- **Fechas estables.** Las carpetas de `stable_roots` (por ejemplo, Películas y Series) muestran una fecha fija y son de solo lectura. Así Plex no vuelve a analizar un fichero porque el remoto haya cambiado su fecha.
- **Carpetas editables.** Las carpetas de `passthrough_roots` pasan tal cual, con fechas reales y editables.
- **Freno del escáner.** Limita las aperturas de fichero que hace el escáner de Plex. Las reproducciones nunca se frenan.
- **Freno nocturno.** El freno puede aplicarse solo de noche y según los usuarios que reproducen (por ejemplo, con 1 o 2 usuarios no frena). También puede aplicarse las 24 horas. El modo se cambia en caliente.
- **Copia diaria del índice.** `plexcapa respaldo` hace una copia en caliente, la comprueba y la comprime. Se conservan las últimas copias.
- **Restauración.** `plexcapa restaurar` lista las copias o vuelve a una de hace N días.
- **Verificación.** `plexcapa verify` compara el índice con el montaje de rclone en una muestra.

## Requisitos

- Linux con FUSE.
- rclone con el remoto configurado y montado en una carpeta.
- Plex, si se usa el freno con su API local.

## Instalación y actualización

Comprobar si hay una versión nueva y descargarla sin instalarla:

```
plexcapa-actualizar
```

Descargar e instalar la última versión disponible:

```
plexcapa-actualizar -y
```

Si ya está instalada la última versión, el actualizador lo indica. Cada binario se verifica con su `sha256` antes de instalarse.

## Configuración

La configuración está en `/etc/plexcapa/config.json`. Hay un ejemplo en [`config.example.json`](config.example.json) y la descripción de cada parámetro en [`docs/CONFIGURACION.md`](docs/CONFIGURACION.md).

## Comandos principales

```
plexcapa index    -config /etc/plexcapa/config.json   # actualiza el índice
plexcapa mount    -config /etc/plexcapa/config.json   # monta la capa estable
plexcapa verify   -config /etc/plexcapa/config.json   # compara índice y montaje
plexcapa stats    -config /etc/plexcapa/config.json   # resumen del índice
plexcapa frenos   [-json]                              # estado del freno del escáner
plexcapa respaldo [-ahora]                             # copia diaria del índice
plexcapa restaurar [N] [-y]                            # lista o restaura una copia
plexcapa version                                       # versión instalada
```

Cada comando tiene su ayuda con `plexcapa --help`.

## Versiones

Las novedades de cada versión están en [CHANGELOG.md](CHANGELOG.md). Los binarios se publican en la sección **Releases**.

## Publicación de versiones (mantenimiento)

Comando reservado al administrador de la máquina de compilación y publicación:

```
plexcapa-publicar X.Y.Z
```
