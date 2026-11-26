# uNex · Agente de Matrículas para un Centro de Idiomas

## Introducción

**uNex** es un agente de inteligencia artificial que ayuda a gestionar un centro de idiomas conversando en lenguaje natural. En lugar de abrir hojas de cálculo o escribir consultas, el personal le pregunta al agente por chat (o por voz) y él busca la información en los datos del centro, registra nuevos alumnos, docentes y cursos, y genera gráficos.

El agente está construido con **Google ADK** y usa el modelo **Gemini** para entender las preguntas y decidir qué herramienta usar. Los datos se guardan en archivos CSV y la aplicación web se sirve con **FastAPI**.

## ¿Qué puede hacer?

**Consultas**
- Total de matrículas registradas.
- Buscar a un alumno por su nombre y ver su edad, cursos, horarios y docentes.
- Listar los profesores que enseñan un idioma.
- Listar los alumnos que estudian un idioma.
- Calcular lo recaudado en un periodo (por ejemplo, de enero a marzo de 2026).
- Ver los métodos de pago más usados (Yape, Plin, Tarjeta, Transferencia y Efectivo).

**Gráficos**
- Gráficos de barras, líneas o torta, por ejemplo lo recaudado por mes.

**Registros**
- Registrar alumnos (nombre, género y edad).
- Registrar docentes (nombre, idioma, género y años de experiencia).
- Registrar cursos (docente, nivel, precio y duración en semanas).
- Antes de guardar, el agente repite los datos y pide confirmación.

**Voz**
- El botón *Hablar* permite hacer la pregunta con el micrófono, y la opción *Respuesta en voz* lee la respuesta en voz alta.

## Estructura del proyecto

```
agente.py         Agente uNex: instrucciones y herramientas
main.py           Servidor FastAPI (página del chat y endpoint POST /chat)
datos/            CSV: estudiante, docente, curso, horario, matricula, pago
static/           Página web del chat (index.html) y logo
requirements.txt  Dependencias de Python
```

## Ejecutar en local

1. Instala las dependencias:
   ```bash
   pip install -r requirements.txt
   ```
2. Crea un archivo `.env` en la carpeta del proyecto con tu clave de Gemini (se obtiene en https://aistudio.google.com/apikey):
   ```
   GEMINI_API_KEY=tu_clave_aqui
   ```
3. Inicia el servidor:
   ```bash
   uvicorn main:app --reload
   ```
4. Abre http://127.0.0.1:8000 en el navegador.

## Despliegue en Render

1. En Render, crea un **Web Service** conectado a este repositorio.
2. Configura:
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `uvicorn main:app --host 0.0.0.0 --port $PORT`
3. En **Environment**, agrega la variable `GEMINI_API_KEY` con tu propia clave.
4. Despliega y abre la URL `https://<tu-servicio>.onrender.com`.

> Nota: en el plan gratuito de Render los archivos no son permanentes. Los registros nuevos que se hagan en los CSV se pierden cuando el servicio se reinicia o se vuelve a desplegar.
