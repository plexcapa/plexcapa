# Cambios de plexcapa

## 0.3.10 (2026-12-25)
- Modo del freno del escáner: `nocturno` (por defecto) o `24h`. El modo se lee del fichero `/etc/plexcapa/freno-modo` cada 5 s, así que se cambia en caliente, sin reiniciar el montaje ni cortar reproducciones.
- Nueva clave de configuración `freno_modo`.

## 0.3.9 (2026-12-25)
- Freno del escáner con horario: solo de 00:00 a 08:00 (`freno_hora_desde`, `freno_hora_hasta`).
- Regla de usuarios: el freno se aplica con 0 usuarios reproduciendo o con más de 2; con 1 o 2 no se aplica (`freno_no_frenar_hasta`).
- Si no se puede consultar Plex dentro de la ventana, se aplica el freno. Plex parado cuenta como 0 usuarios.
- Consulta a la API local de Plex, con caché de 20 s.

## 0.3.8 (2026-12-24)
- Copia diaria del índice (`plexcapa respaldo`): copia en caliente, comprobada con `quick_check`, comprimida y con retención (`backup_keep`). Solo se hace sin procesos en curso ni escaneos de Plex.
- `plexcapa restaurar [N]`: lista las copias o vuelve a la de hace N días. Guarda antes el índice actual. No restaura con reproducciones activas salvo `-ahora`.

## 0.3.7 (2026-12-19)
- Freno del escáner de Plex: limita las aperturas de fichero del escáner con un cubo de fichas (`scan_opens_por_min`, por defecto 6/min; `scan_burst`, por defecto 3). Las reproducciones nunca se frenan; el escáner se reconoce por el nombre del hilo.
- `plexcapa frenos [-json]` muestra el estado del freno.

## 0.3.6 (2026-12-17)
- Con el fichero abierto usa `fstat` en vez de buscar la ruta en rclone, para no cortar reproducciones.
- Cola FUSE de 64 peticiones. Marca como no presente lo que rclone ya no tiene.

## 0.3.5 (2026-12-14)
- Permite borrar desde Plex; el borrado se hace en 1fichier. La opción de Plex «Permitir eliminar contenido» sigue siendo independiente.

Las versiones anteriores a la 0.3.5 no están detalladas aquí.
