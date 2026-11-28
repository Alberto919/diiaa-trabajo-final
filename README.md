# Normativa docente de Catamarca: consultas con la norma vigente

Trabajo final del Taller de Trabajo Final, Diplomatura en Inteligencia Artificial (FIUBA). Track A,
RAG. Autor: Alberto Yapura, trabajo individual.

Un sistema RAG que responde consultas sobre la normativa docente de Catamarca con la norma vigente y
el artículo de donde sale la respuesta. Parte las 13 normas del Digesto de Catamarca en artículos con
su estado de vigencia, busca con BM25 los cinco artículos más parecidos a la pregunta, les suma la
ficha de su norma (nombre, estado y enlace) y un modelo de lenguaje responde solo con ese contexto,
citando la norma y el artículo.

## Resultados

Con 36 preguntas escritas a mano y validadas, BM25 con k = 5 y el mismo prompt:

| Configuración | Modelo | Evidencia@5 | Dato exacto | Cita correcta | Segundos |
|---|---|---|---|---|---|
| B0: tramos de 200 tokens, sin ficha (baseline) | qwen2.5:1.5b | 0,62 | 0,42 | 0,00 | 0,58 |
| B2: un artículo por fragmento, con la ficha de la norma | deepseek-v4.1-flash | 0,75 | 0,69 | 0,73 | 3,53 |

La tabla completa (B0, B1 y B2 con los dos modelos), los dos errores analizados y las decisiones de
diseño están en el informe técnico y en la sección 15 del notebook.

## Cómo correrlo

1. Abrir el notebook en Colab:
   [`corte_b/02_fragmentacion_y_baseline.ipynb`](https://colab.research.google.com/github/Alberto919/diiaa-trabajo-final/blob/master/corte_b/02_fragmentacion_y_baseline.ipynb).
2. `Runtime → Run all`. No hace falta clave ni GPU. El notebook descarga de este repositorio la
   instantánea del Digesto (verifica cada archivo con su SHA-256), el conjunto de evaluación y las 180
   respuestas guardadas, y recalcula todas las métricas. Los 70 controles automáticos tienen que dar
   `True`.
3. La última sección abre la interfaz Gradio. Responde el modelo avanzado si la clave de OpenCode Go
   está en los *Secrets* de Colab como `OPENCODE_API_KEY`, con el acceso activado para el notebook.
   Sin la clave responde `qwen2.5:1.5b`, si se marca la casilla `OLLAMA_EN_LA_INTERFAZ` (mejor con
   GPU); si no hay ningún modelo, la interfaz muestra los fragmentos que responden.
4. Para generar de nuevo las respuestas (opcional, gasta llamadas al proveedor): en la sección 14,
   marcar `GENERAR_OLLAMA` y `GENERAR_GO`, completar `MODELO_GO` y poner `REGENERAR = True`.

## Contenido

| Ruta | Qué es |
|---|---|
| `corte_a/01_preparacion_corpus.ipynb` | Primera entrega: adquisición, extracción, limpieza, EDA, duplicados y entidades |
| `corte_a/fuente_digesto/` | Instantánea del Digesto del 10/11/2026: 13 normas, 8 fichas y el manifiesto con la huella SHA-256 de cada archivo |
| `corte_b/02_fragmentacion_y_baseline.ipynb` | El sistema completo, de la descarga a la interfaz (secciones 1 a 16), ejecutado en Colab |
| `corte_b/conjunto_evaluacion.csv` | Las 36 preguntas de evaluación, con su respuesta esperada y su evidencia |
| `corte_b/respuestas_generacion.jsonl` | Las 180 respuestas de los dos modelos, con el modelo, la fecha, el prompt y los fragmentos usados |
| `corte_a/diagramas/`, `corte_b/diagramas/` | Diagramas de flujo de cada sección del notebook |
| `docs/informe/informe_tecnico.docx` | Informe técnico |

## Datos y alcance

Las normas son públicas y se toman del Digesto de Catamarca (`https://digesto.catamarca.gob.ar/`).
Los números de DNI que trae el texto publicado se ocultan en la limpieza, y ningún contexto con un DNI
se envía a un modelo. El sistema es una prueba de concepto y no constituye asesoramiento legal: cada
respuesta muestra la norma, el artículo y el enlace al Digesto para verificarla.
