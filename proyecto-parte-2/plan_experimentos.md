# Plan de experimentos · Proyecto parte 2

*Escrito antes de entrenar. Las cifras de tiempo son estimaciones.*

**Hipótesis.**
- El maestro (Qwen2.5-7B-Instruct) obtendrá el mejor F1-macro en los 200 anotados a mano, y RoBERTuito ajustado quedará cerca, a menos de 0,05.
  - RoBERTuito aprende de etiquetas con el mismo sesgo que el maestro, así que su techo es parecido.
  - A su favor tiene que fue pre-entrenado con texto informal en español (tuits), y el fine-tuning puede suavizar errores del maestro que no son sistemáticos.
- Se espera que la diferencia con el maestro **no** sea significativa (McNemar / bootstrap pareado), a una fracción del costo de inferencia.
- Orden esperado: Qwen ≳ RoBERTuito > BiLSTM ≈ TF-IDF + RL.
- Se estima que el transformer necesita **unas 500 etiquetas silver** para acercarse al maestro, y que de ahí en adelante la curva se aplana.
- Filtrar por confianza no debería mejorar mucho, porque reduce datos y puede desbalancear las clases.

**Particiones.**
- **Prueba:** los 200 comentarios anotados a mano en la parte 1. No se usan para entrenar ni para elegir nada; se evalúan al final.
- **Silver:** los 1.233 comentarios restantes, etiquetados por el LLM. Antes de dividirlos se eliminan:
  1. los comentarios de usuarios que también aparecen en la prueba (148);
  2. los duplicados exactos de algún texto de prueba;
  3. los casi duplicados: similitud de coseno de embeddings de oraciones (MiniLM multilingüe) mayor a 0,90, umbral que se revisará con ejemplos por franja de similitud.
- El silver restante se divide en **80 % entrenamiento y 20 % validación** por grupos (`StratifiedGroupKFold`). Un grupo reúne los comentarios del mismo usuario y los casi duplicados entre sí, para que no queden repartidos entre entrenamiento y validación.
- La validación se usa para elegir la tasa de aprendizaje, la mejor época y si se usan todas las etiquetas o solo las de alta confianza.

**Presupuesto de cómputo.**
- **LLM:** Qwen2.5-7B-Instruct cuantizado a 4 bits, en una GPU T4 gratuita de Google Colab, ejecutado desde el notebook. Etiqueta **1.433 textos**: los 1.233 silver más los 200 de prueba, para evaluarlo como maestro. Se estiman **20–30 min**.
- **Modelos propios:**
  - TF-IDF: menos de 1 min, en CPU.
  - BiLSTM: 3 semillas, unos 5 min.
  - RoBERTuito: unas 37 ejecuciones (búsqueda de tasa de aprendizaje 4×3, curva de aprendizaje 3×3, calidad 2×3, 2 semillas finales adicionales y deriva temporal 2×3), de 1 a 2 min cada una.
- **Total estimado: 1,5–2 horas de GPU.**
- **Respaldo:** todo se guarda en Google Drive apenas se genera.
  - Las etiquetas del LLM se escriben cada 25 comentarios.
  - Cada ejecución agrega una fila a `ejecuciones.csv` y sus predicciones a `predicciones_corpus.csv`.
  - Si la sesión se corta, el notebook se vuelve a correr completo y salta lo que ya está hecho.
