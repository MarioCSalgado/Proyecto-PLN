# Opinión en YouTube sobre las protestas en Francia

Proyecto del curso **Procesamiento del Lenguaje Natural** (Universidad de Concepción, 2026). Trabajo individual.

El proyecto tiene dos partes. Este README describe la primera; la segunda está en [`proyecto-parte-2/`](proyecto-parte-2/).

En octubre de 2026 hubo protestas estudiantiles en Francia que, desde el fin de semana del 17 de octubre, terminaron en disturbios. Quise ver si eso cambió lo que la gente comentaba en YouTube. Antes de mirar los datos dejé escrita la hipótesis: **después del 17 de octubre sube la proporción de comentarios negativos hacia las protestas**.

Para probarla descargué **1.433 comentarios** de cuatro videos de BBC News Mundo y El Heraldo de México con la API de YouTube, los seudonimicé, anoté a mano una muestra de 200 y comparé cinco métodos de clasificación de sentimiento: un léxico, dos variantes de un modelo preentrenado (pysentimiento) y un LLM con prompts zero-shot y few-shot.

## Resultados

- **La hipótesis no se pudo confirmar.** Con el método elegido, el % de comentarios negativos hacia las protestas pasó de 38,1 % a 36,7 %: una diferencia de −1,4 puntos (IC 95 %: −6,5 a +3,6; chi-cuadrado p = 0,84). El resultado se mantiene al repetirlo por medio, por video, sin respuestas y sin cuentas sospechosas de ser bots.
- **Lo que sí cambió fueron las emociones.** Después del 17 de octubre subieron los comentarios con palabras de **ira** (+6,6 puntos), **asco** (+6,2) y **tristeza** (+5,8), aunque la postura hacia las protestas se mantuvo.
- **Tono no es lo mismo que postura.** Cerca del 69 % de los comentarios tiene tono negativo, pero solo cerca del 37 % está en contra de las protestas: mucha de la indignación va dirigida al gobierno, no a quienes protestan.
- **El LLM fue el mejor clasificador, pero no el elegido.** En los 200 comentarios anotados logró un F1-macro de 0,68, frente a 0,42 de pysentimiento dirigido. Elegí pysentimiento dirigido para el corpus completo porque es reproducible, gratis y mide la postura y no solo el tono.

| Método | F1-macro (IC 95 %) |
|---|---|
| LLM few-shot | 0,68 (0,61 a 0,75) |
| LLM zero-shot | 0,67 (0,60 a 0,75) |
| pysentimiento dirigido a «las protestas» | 0,42 (0,35 a 0,49) |
| Léxico NRC en español | 0,38 (0,31 a 0,45) |
| pysentimiento general | 0,38 (0,31 a 0,45) |

![Robustez del cambio en % negativo](proyecto-parte-1/figuras/robustez.png)

![Emociones antes y después del 17 de octubre](proyecto-parte-1/figuras/emociones_periodo.png)

## Cómo lo hice

- **Datos:** comentarios y respuestas de cuatro videos, uno de cada fase en cada medio, descargados con la API de YouTube. Comparé esta selección con una búsqueda automática (`protestas Francia`) para ver qué cambia según cómo se arma el corpus.
- **Privacidad (Ley 21.719):** el autor quedó como hash con sal secreta, las menciones a otros usuarios como `@usuario`, y eliminé los ids de YouTube, que permiten recuperar al autor.
- **Análisis de cuentas:** cuatro señales de comportamiento (actividad, comentarios muy seguidos, textos repetidos y textos casi idénticos) para separar medios, posibles bots y particulares, validadas con una revisión a mano de 38 cuentas.
- **Anotación:** escribí una guía de una página y anoté 200 comentarios estratificados por medio y periodo. Como el trabajo era individual, el segundo anotador fue un LLM (Gemini) con la misma guía, con autorización de la profesora. El acuerdo fue de **kappa = 0,68**, y los 45 desacuerdos los resolví yo.
- **Métodos de sentimiento:** léxico NRC con manejo de negación y emojis, pysentimiento (RoBERTuito) general y dirigido a «las protestas», y ChatGPT con prompts zero-shot y few-shot. Comparé los métodos con F1-macro, intervalos bootstrap y bootstrap pareado.
- **Antes vs. después:** proporciones con IC 95 %, chi-cuadrado, pruebas de robustez, serie diaria con intervalos de Wilson, palabras distintivas de cada periodo (log-odds con prior de Dirichlet), 6 temas con NMF y emociones del léxico NRC.

Todas las decisiones, con sus alternativas y la evidencia para elegir, están en la bitácora al final del notebook. También hay una sección con los errores que encontré en el código y las respuestas generadas con IA, y cómo los corregí.

## Estructura

```
├── proyecto-parte-1/                 primera parte: opinión antes y después del 17 de octubre
│   ├── proyecto_parte_1.ipynb        análisis completo (2.1 a 2.6), ya ejecutado
│   ├── descarga_comentarios.ipynb    descarga desde la API de YouTube
│   ├── requirements.txt
│   ├── datos/videos.csv              título, vistas y likes de cada video
│   ├── llm/                          prompts del anotador 2 y de los métodos zero-shot y few-shot
│   ├── resultados/                   cruce de temas y sentimiento, y versiones de las librerías
│   ├── figuras/                      gráficos del informe
│   └── docs/                         documento de decisiones, guía de anotación y presentación
└── proyecto-parte-2/                 segunda parte: alumno vs. maestro LLM
```

## Segunda parte: deep learning con etiquetas de un LLM

En [`proyecto-parte-2/`](proyecto-parte-2/) usé el mismo corpus para preguntar si un modelo pequeño entrenado con etiquetas de un LLM iguala o supera al LLM que lo etiquetó. **No lo hace:** RoBERTuito obtiene un F1-macro de 0,344 ± 0,024 (5 semillas) en los 200 comentarios anotados a mano, frente a 0,523 del maestro (Qwen2.5-7B-Instruct en 4 bits; McNemar p < 0,001). El alumno hereda el sesgo del maestro hacia `neutro`. El detalle está en [`proyecto-parte-2/README.md`](proyecto-parte-2/README.md).

## Sobre los datos

**El corpus no está en este repositorio.** Aunque está seudonimizado, cada comentario se puede buscar en YouTube y llegar a su autor, así que tampoco publiqué las anotaciones, las predicciones por comentario ni los lotes enviados al LLM. Por eso el notebook no se puede volver a correr desde aquí, pero quedó ejecutado con todas sus salidas y gráficos. Algunas salidas muestran unos pocos comentarios de ejemplo.

## Documentos

- [`proyecto-parte-1/docs/documento_decisiones.pdf`](proyecto-parte-1/docs/documento_decisiones.pdf): informe con las decisiones, la ficha de datos, la declaración de uso de IA y los prompts.
- [`proyecto-parte-1/docs/presentacion.pdf`](proyecto-parte-1/docs/presentacion.pdf): presentación de los resultados.
- [`proyecto-parte-1/docs/guia_anotacion.docx`](proyecto-parte-1/docs/guia_anotacion.docx): guía de anotación de una página.

## Referencias

- Mohammad, S. y Turney, P. (2013). *Crowdsourcing a word-emotion association lexicon*. Computational Intelligence.
- Pérez, J. M., Giudici, J. C. y Luque, F. (2021). *pysentimiento: A Python toolkit for sentiment analysis and SocialNLP tasks*.
- Kralj Novak, P., Smailović, J., Sluban, B. y Mozetič, I. (2015). *Sentiment of emojis*. PLOS ONE.
- Monroe, B., Colaresi, M. y Quinn, K. (2008). *Fightin' words: Lexical feature selection and evaluation for identifying the content of political conflict*. Political Analysis.
