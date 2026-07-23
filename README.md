# INMAC · Planilla de fichajes v4

App Streamlit para procesar planillas base Hemoterapia/Cubiertas con fichajes del reloj.

## Archivos
- `app.py`: interfaz web Streamlit.
- `planilla_fichajes_inmac_v4.py`: motor principal.
- `requirements.txt`: dependencias.
- `logo_inmac.jpg`: logo.
- `.gitignore`: exclusiones.

## Cambios v4
- Mantiene la lógica existente de carga, fórmulas diarias, resumen y feriados.
- Agrega resaltado rojo suave para personas con muchas faltas automáticas.
- Agrega resaltado verde suave para posibles errores de fichada.
- Crea la hoja `ALERTAS` con el detalle de cada caso.

## Criterios de resaltado
- Rojo suave: 3 o más días con `AUSENTE` automático.
- Verde suave: día con una sola fichada o cantidad impar de marcas.

## Publicación
Subir todo el contenido de este repo a GitHub y desplegar en Streamlit usando `app.py`.
