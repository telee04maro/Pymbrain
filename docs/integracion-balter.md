# Conectar Pymbrain con BALTER

La demo usa un ERP local con datos sintéticos. Para consultar una instancia real necesitas autorización de su titular y la documentación de su API.

1. Configura `BALTER_URL` con la dirección HTTPS del servicio y `BALTER_TOKEN` con una clave de solo lectura en el archivo local `.env`.
2. Revisa el alcance de la consulta con `uv run python -m vigia.connectors.balter_probe --help`.
3. Solo si tienes autorización, ejecuta `uv run python -m vigia.connectors.balter_probe --autorizado`.

No incluyas respuestas del servicio, datos de clientes ni credenciales en incidencias o capturas.
