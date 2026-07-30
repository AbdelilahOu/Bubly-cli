

# Bubly CLI

Una herramienta CLI para descargar videos, audio y transcripciones de YouTube.

<img width="800" src="./preview.gif" />

## Características

- Descargar videos de YouTube
- Descargar solo audio de videos de YouTube
- Descargar subtítulos de videos
- Selección de formato para descargas de audio y video
- Selección de idioma para subtítulos
- Paginación para listas largas
- Registro detallado en output.log para depuración
- Instalación automática de yt-dlp
- Interfaz de terminal limpia con limpieza automática al iniciar

## Primeros pasos

1. Clona el repositorio:
   ```bash
   git clone https://github.com/AbdelilahOu/Bubly-cli-app.git
   ```
2. Navega al directorio del proyecto:
   ```bash
   cd Bubly-cli-app
   ```
3. Ejecuta la aplicación:
   ```bash
   go run main.go
   ```
   
   O utiliza el Makefile:
   ```bash
   make run
   ```

## Solución de problemas

Si encuentras algún problema, revisa el archivo `output.log` para obtener información detallada sobre los errores de yt-dlp.

La aplicación solicitará automáticamente instalar yt-dlp si no se encuentra. También puedes instalarlos manualmente:

- yt-dlp: https://github.com/yt-dlp/yt-dlp
- ffmpeg: https://ffmpeg.org/download.html (Opcional - Algunas funciones pueden no funcionar sin él)
