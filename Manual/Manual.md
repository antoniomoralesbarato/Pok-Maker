# Manual de instalación de Ollama

## 1. Web e instalador

Lo primero será entrar en la web de Ollama: <https://ollama.com/>

Una vez dentro, arriba a la derecha aparece el botón **Download**. Lo pulsamos.

![Botón Download](imagenes/01-download.png)

En la siguiente ventana pulsamos en **Download manually**, en mi caso para Windows.

![Download manually](imagenes/02-download-manually.png)

Se empezará a descargar el instalador. Cuando lo tengamos descargado, lo abrimos.


En la primera pantalla le damos a **Install**:


Y empezará la instalación.

## 2. Configuración

Comprobamos que está instalado escribiendo en la terminal:

```bash
ollama --version
```

![Versión de Ollama](imagenes/05-version.png)

Para descargar el modelo que buscamos:

```bash
ollama run qwen3:8b
```

Para cambiar el contexto, abrimos Ollama y vamos a **Settings**. Abajo hay un apartado llamado **Context length**: subimos el control deslizante, en mi caso hasta 32k.

![Context length](imagenes/06-context-length.png)

En mi caso, el modelo de Ollama ya apareció por defecto en OpenCode. Si no es así, solo hay que escribir `/models` y elegir **qwen3:8b** en el apartado de Ollama.

![Selección del modelo en OpenCode](imagenes/07-models.png)

## 3. Aplicación IA local

*Pendiente de completar.*
