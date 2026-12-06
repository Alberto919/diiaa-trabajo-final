# Normativa docente de Catamarca: consultas con la norma vigente

Trabajo final del Taller de Trabajo Final, Diplomatura en Inteligencia Artificial (UBA-FIUBA). Track A,
RAG. Autor: Alberto Yapura, trabajo individual.

Un sistema RAG que responde consultas sobre la normativa docente de Catamarca con la norma vigente y
el artículo de donde sale la respuesta. Parte las 13 normas del Digesto de Catamarca en artículos con
su estado de vigencia, busca los cinco artículos más parecidos a la pregunta con una búsqueda híbrida
(BM25, por palabras, y multilingual-e5-small, por sentido), solo entre las normas vigentes, les suma
la ficha de su norma (nombre, estado y enlace) y un modelo de lenguaje responde solo con ese contexto,
citando la norma y el artículo.

## Resultados

Con 36 preguntas escritas a mano y validadas, k = 5:

| Configuración | Modelo | Evidencia@5 | Dato exacto | Cita correcta | Segundos |
|---|---|---|---|---|---|
| B0: tramos de 200 tokens, sin ficha (baseline) | qwen2.5:1.5b | 0,62 | 0,42 | 0,00 | 0,58 |
| B4: un artículo por fragmento, con la ficha, búsqueda híbrida, solo normas vigentes y prompt con reglas (sistema final) | deepseek-v4.1-flash | 0,84 | 0,89 | 0,87 | 6,35 |

La tabla completa (nueve combinaciones de B0 a B4 con los dos modelos), el mapa de calor, los dos
errores analizados y las decisiones de diseño están en el informe técnico y en la sección 15 del
notebook.

## Cómo correrlo

1. Abrir el notebook en Colab:
   [`notebook/trabajo_final.ipynb`](https://colab.research.google.com/github/Alberto919/diiaa-trabajo-final/blob/main/notebook/trabajo_final.ipynb).
2. `Runtime → Run all` (unos 10 minutos). No hace falta clave ni GPU: las casillas de generación de la
   sección 14 vienen desmarcadas y el notebook usa las 324 respuestas guardadas. El notebook descarga de este repositorio la instantánea del
   Digesto (verifica cada archivo con su SHA-256), el conjunto de evaluación y las respuestas
   guardadas, y recalcula todas las métricas. Los 88 controles automáticos tienen que dar `True`. Si
   Colab pide reiniciar la sesión para cargar la versión de Pillow instalada, reiniciar y volver a
   correr todo una vez.
3. La sección 16 abre la interfaz Gradio con el sistema final (B4). Responde el modelo avanzado si la
   clave de OpenCode Go está en los *Secrets* de Colab como `OPENCODE_API_KEY`, con el acceso activado
   para el notebook. Sin la clave responde `qwen2.5:1.5b`, si se marca la casilla
   `OLLAMA_EN_LA_INTERFAZ` (mejor con GPU); si no hay ningún modelo, la interfaz muestra los fragmentos
   que responden.
4. Para generar de nuevo las respuestas (opcional, gasta llamadas al proveedor): en la sección 14,
   marcar `GENERAR_OLLAMA` y `GENERAR_GO`, completar `MODELO_GO` y poner `REGENERAR = True`.

## Contenido

| Ruta | Qué es |
|---|---|
| `notebook/trabajo_final.ipynb` | El sistema completo, de la descarga a la interfaz (secciones 1 a 16), ejecutado en Colab el 5/12/2026 |
| `notebook/fuente_digesto/` | Instantánea del Digesto del 10/11/2026: 13 normas, 8 fichas y el manifiesto con la huella SHA-256 de cada archivo |
| `notebook/conjunto_evaluacion.csv` | Las 36 preguntas de evaluación, con su respuesta esperada y su evidencia |
| `notebook/respuestas_generacion.jsonl` | Las 324 respuestas de los dos modelos, con el modelo, la fecha, el prompt y los fragmentos usados |
| `notebook/diagramas/` | Diagramas de flujo de cada sección del notebook |
| `informe/informe_tecnico.pdf` | Informe técnico (la versión de entrega; el `.docx` es su fuente) |
| `presentacion/demo-day.pptx` | Presentación del Demo Day |
| `figuras/` | Los gráficos del informe y de la presentación, en alta resolución |

## Datos y alcance

Las normas son públicas y se toman del Digesto de Catamarca (`https://digesto.catamarca.gob.ar/`).
Los números de DNI que trae el texto publicado se ocultan en la limpieza, y ningún contexto con un DNI
se envía a un modelo. El sistema es una prueba de concepto y no constituye asesoramiento legal: cada
respuesta muestra la norma, el artículo y el enlace al Digesto para verificarla.
