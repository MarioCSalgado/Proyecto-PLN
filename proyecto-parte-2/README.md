# Proyecto parte 2 · Deep learning para clasificar opinión

Mario Salgado · Procesamiento del Lenguaje Natural · Universidad de Concepción · 30 de noviembre de 2026

Continuación de la parte 1 (protestas en Francia, comentarios de YouTube). Pregunta: **¿un modelo pequeño entrenado con etiquetas de un LLM iguala o supera al LLM que lo etiquetó?**

**Resultado:** no. RoBERTuito obtiene F1-macro 0,344 ± 0,024 (5 semillas) en los 200 comentarios anotados a mano, contra 0,523 del maestro (Qwen2.5-7B-Instruct, 4 bits; McNemar p < 0,001). El alumno hereda el sesgo del maestro hacia `neutro`.

## Dónde está cada cosa

| Entregable | Archivo |
|---|---|
| Notebook ejecutado, con todas sus salidas | `proyecto_parte_2.ipynb` |
| Versiones exactas (Colab, GPU Tesla T4) | `requirements.txt` y `resultados/versiones_usadas.txt` |
| CSV con una fila por ejecución | `resultados/ejecuciones.csv` |
| Etiquetas silver con su confianza | `resultados/etiquetas_silver.csv` (y `llm/etiquetas_Qwen2.5-7B-Instruct.csv` con las log-probabilidades) |
| Textos eliminados por duplicados o filtraciones | `resultados/eliminados_filtraciones.csv` |
| Informe (3 páginas + anexos: prompt, errores, figuras y plan) | `docs/informe_parte_2.pdf` |
| Presentación de la defensa | `docs/defensa_parte_2.pdf` |
| Plan de experimentos | `plan_experimentos.md` (también en el Anexo D del informe) |
| Errores alumno vs. maestro, con su tipo | `resultados/errores_alumno_vs_maestro.xlsx` |
| Prompt y registro del maestro (modelo, revisión, cuantización, parámetros) | `llm/prompt_silver_sistema.txt`, `llm/registro_Qwen2.5-7B-Instruct.json` |

La referencia de la parte 1 (ChatGPT, F1-macro 0,646 con 4 clases) se obtuvo en el chat web gratuito. En la tabla de costos, el precio de la API es solo una estimación con la tarifa pública.

## Cómo volver a correrlo (Google Colab)

1. Subir **toda esta carpeta** a Google Drive, con el nombre `Tarea2-PLN` (el notebook usa la ruta `MyDrive/Tarea2-PLN/`), con `datos/` y `llm/` adentro.
2. Abrir `proyecto_parte_2.ipynb` con Colab y elegir *Entorno de ejecución → Cambiar tipo de entorno de ejecución → **GPU T4***.
3. *Entorno de ejecución → **Ejecutar todas***. La primera celda pide permiso para montar Drive.

Con `resultados/` incluido, el notebook reconoce las 48 ejecuciones guardadas y las etiquetas del maestro, no vuelve a entrenar y reproduce los mismos números. Sin `resultados/`, vuelve a etiquetar y a entrenar todo (unas 1,5–2 horas en una T4). Si la sesión se corta, basta con volver a *Ejecutar todas*: retoma donde quedó.

**La versión de scikit-learn importa.** Con una versión distinta de 1.6.1, la división entrenamiento/validación cambia (860 en vez de 868 comentarios de entrenamiento), el notebook no reconoce las corridas guardadas y vuelve a entrenar con otros números. Si Colab trae otra versión: `pip install scikit-learn==1.6.1` antes de ejecutar.

## Estructura

```
├── proyecto_parte_2.ipynb        notebook completo (secciones 0 a 12), ejecutado
├── plan_experimentos.md          plan, escrito antes de entrenar
├── requirements.txt
├── datos/                        corpus seudonimizado y etiquetas de la parte 1 (NO publicar)
├── llm/                          prompts, etiquetas del maestro y registro del modelo
├── resultados/                   CSV de ejecuciones, silver, filtraciones, pruebas, costos y tablas
├── figuras/                      gráficos del informe
└── docs/                         informe y presentación (PDF)
```

## Privacidad

`datos/` y los archivos de `resultados/` y `llm/` con textos de comentarios no se publican: igual que en la parte 1, cada comentario se puede buscar en YouTube y llevar a su autor.
