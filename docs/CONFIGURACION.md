# Configuración de plexcapa

## Qué hace
- **index**: lista el remoto de rclone (`lsjson`) y guarda en SQLite cada fichero (raíz, ruta, tamaño, hash, fecha fija y última fecha vista).
- **mount**: monta por FUSE una capa sobre el montaje de rclone. Las raíces de `stable_roots` tienen fechas fijas y solo lectura, para que Plex no reanalice los ficheros. Las de `passthrough_roots` pasan tal cual, con fechas reales.
- **Freno del escáner** (0.3.7 a 0.3.10): limita las aperturas del escáner de Plex. Las reproducciones nunca se frenan.
- **respaldo / restaurar** (0.3.8): copia diaria del índice y vuelta atrás.
- **verify / rotacion**: comparan el índice con el montaje en una muestra.

## Ficheros
- `/etc/plexcapa/config.json`: configuración.
- `/etc/plexcapa/freno-modo`: modo del freno (`nocturno` o `24h`). Se lee cada 5 s, sin reiniciar.
- Índice: ruta de `db`. Copias: carpeta `backup_dir`.

## Parámetros de config.json

| Clave | Por defecto | Qué hace |
|---|---|---|
| `db` | (obligatorio) | Base SQLite del índice |
| `remote` | (obligatorio) | Remoto de rclone, p. ej. `storage:` |
| `rclone_mount` | (obligatorio) | Dónde está montado rclone |
| `mountpoint` | (obligatorio) | Dónde monta la capa (la ruta que ve Plex) |
| `stable_roots` | — | Carpetas raíz con fechas fijas y solo lectura |
| `passthrough_roots` | — | Carpetas raíz editables, con fechas reales |
| `rclone_rc` | `""` | URL del control remoto de rclone. Vacío = no usar |
| `rclone_bin` | `rclone` | Ejecutable de rclone |
| `rclone_config` | — | Fichero de configuración de rclone |
| `rclone_env` | — | Variables de entorno para rclone |
| `rclone_extra_args` | — | Opciones extra al listar, p. ej. `--disable ListR` |
| `use_hash` | `true` | Pedir hashes a rclone |
| `max_remove_pct` | `5` | Si desaparece más de este % de una carpeta, se aborta sin tocar nada |
| `reload_seconds` | `30` | Cada cuántos segundos la capa mira si el índice ha cambiado |
| `cache_seconds` | `60` | Segundos que el kernel cachea entradas y atributos |
| `scan_opens_por_min` | `6` | Aperturas por minuto del escáner (0 = sin freno) |
| `scan_burst` | `3` | Crédito acumulable para pequeñas ráfagas del escáner |
| `scan_programas` | (lista por defecto) | Nombres de hilo de Plex tratados como escáner |
| `freno_hora_desde` | `0` | Inicio de la franja del freno nocturno |
| `freno_hora_hasta` | `8` | Fin de la franja (no incluido) |
| `freno_no_frenar_hasta` | `2` | Con 1 o 2 usuarios reproduciendo no se frena |
| `freno_modo` | `nocturno` | `nocturno` o `24h` (el fichero `freno-modo` manda si existe) |
| `backup_dir` | `/srv/plexcapa/plexcapa/respaldos` | Carpeta de copias del índice |
| `backup_keep` | `7` | Número de copias que se conservan |

## Puesta en marcha
1. Tener montado rclone con el remoto (plexcapa no lo monta).
2. `plexcapa index -config /etc/plexcapa/config.json` para crear el índice.
3. `plexcapa stats -config ...` para comprobar el resumen.
4. `plexcapa mount -config ...` (o su servicio).
5. `plexcapa verify -config ...` para comparar el índice con el montaje.
6. Programar la copia diaria con `plexcapa respaldo` (temporizador cada 30 min; copia una vez al día y solo sin procesos en curso).

## Comandos
- `plexcapa frenos [-json]`: estado del freno.
- `plexcapa respaldo [-ahora]`: copia del índice.
- `plexcapa restaurar [N] [-y]`: lista las copias o vuelve a la de hace N días.
- `plexcapa version`: versión instalada.

## Avisos
- Si rclone no se ejecuta con `--rc`, deja `rclone_rc` vacío. Si no, la indexación intenta llamar a un servidor que no existe.
- El freno nocturno aplica solo dentro de su franja. Fuera de ella, el escáner va sin freno.
- Cambiar `freno-modo` no reinicia nada. Cambiar `config.json` sí necesita reiniciar el servicio para los parámetros de montaje.
