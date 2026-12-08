# Lección 5 — What is Generative AI?

> Curso: **AI Fluency** · Notas personales

---

## 1. IA tradicional vs. IA generativa

| | IA tradicional | IA generativa (Generative AI) |
|---|---|---|
| ¿Qué hace? | **Analiza** datos existentes | **Crea** contenido nuevo |
| Ejemplos | Clasificar spam, detectar fraudes, recomendar productos | Escribir textos, generar código, imágenes, resúmenes |
| Pregunta típica | "¿Esto es A o B?" | "Escríbeme / créame X" |

**Idea clave:** la IA tradicional *reconoce* patrones en datos; la IA generativa usa esos patrones para *producir* algo que antes no existía.

---

## 2. ¿Qué es un LLM?

**LLM = Large Language Model** (Modelo de Lenguaje Grande).

- **Language Model:** su tarea es **predecir y generar lenguaje humano**. En el fondo, predice cuál es la siguiente palabra (o fragmento de palabra, llamado *token*) más probable dado el texto anterior.
- **Large:** porque contiene **miles de millones de parámetros** (*billions of parameters*). Los parámetros son los "ajustes internos" que el modelo aprende durante el entrenamiento; entre más tiene, más patrones complejos puede capturar.

> Analogía: es como el autocompletado del teclado del celular, pero entrenado con muchísimo más texto y con capacidad de mantener coherencia en respuestas largas.

---

## 3. Los tres pilares que hicieron posible la IA generativa

### 3.1 Algoritmos (Algorithms)
- **Redes neuronales (neural networks):** sistemas inspirados vagamente en el cerebro, formados por capas de "neuronas" que aprenden patrones a partir de ejemplos.
- **Arquitectura Transformer:** el gran avance. Permite que el modelo preste **atención** a todas las palabras de un texto al mismo tiempo y entienda cómo se relacionan entre sí, aunque estén lejos una de otra. Es la base de casi todos los LLMs actuales.

### 3.2 Datos (Data)
- Hubo una **explosión de datos digitales** disponibles para entrenar.
- Los modelos aprenden de fuentes como **la web, libros, repositorios de código**, etc.
- Más datos y más variados → el modelo ve más ejemplos de cómo se usa el lenguaje.

### 3.3 Cómputo (Computation)
- Hardware especializado para hacer millones de operaciones en paralelo:
  - **GPUs** (Graphics Processing Units)
  - **TPUs** (Tensor Processing Units, diseñadas específicamente para IA)
  - **Clusters:** miles de estos chips conectados trabajando juntos.

---

## 4. Scaling laws (leyes de escalamiento)

Se descubrió que **al aumentar el cómputo, los datos y el tamaño del modelo, sus capacidades mejoran de forma predecible**.

```
más datos + más cómputo + más parámetros  →  modelo más capaz
```

Esto explica por qué en los últimos años los modelos han mejorado tan rápido: se ha invertido en escalar los tres ingredientes.

---

## 5. ¿Cómo se entrena un LLM?

### Paso 1 — Pre-training (pre-entrenamiento)
- Se le muestra al modelo una cantidad enorme de texto y se le pide **predecir qué viene después**.
- Así aprende **las relaciones entre palabras**, gramática, hechos sobre el mundo, estilos de escritura y patrones de razonamiento.
- Resultado: un modelo que "sabe" mucho del lenguaje, pero que todavía no se comporta como un asistente útil.

### Paso 2 — Fine-tuning (ajuste fino)
- Se entrena el modelo con ejemplos más específicos para que:
  - Siga instrucciones.
  - Sea útil y responda de forma clara.
  - **Evite generar contenido dañino.**
- Frecuentemente incluye **retroalimentación humana** (*human feedback*): personas evalúan respuestas y el modelo aprende cuáles son mejores. (Se conoce como RLHF, *Reinforcement Learning from Human Feedback*.)

---

## 6. Context window (ventana de contexto)

Es la **"memoria de trabajo"** de la IA durante una conversación.

Contiene:
- Tus prompts (mensajes).
- Las respuestas de la IA.
- Cualquier otra información que hayas compartido (documentos, código, imágenes…).

⚠️ **Limitación:** la IA **no puede acceder a contenido fuera de su ventana de contexto actual**. Si algo no está ahí (o ya quedó fuera porque la conversación es muy larga), el modelo no lo "ve".

> Analogía: es como un escritorio. Solo puedes trabajar con las hojas que están encima del escritorio; lo que está guardado en otro cuarto no cuenta.

---

## 7. ¿Qué hace poderosa a la IA generativa?

1. **Procesa enormes cantidades de información** durante el entrenamiento y aprende patrones complejos.
2. **Se adapta a tareas nuevas mediante *in-context learning*:** sin reentrenarla, puedes darle ejemplos o instrucciones en el prompt y aprende a hacer la tarea en ese momento.
3. **Muestra capacidades emergentes (*emergent capabilities*)** gracias a la escala: habilidades que no se programaron explícitamente (traducir, razonar paso a paso, escribir código) y que aparecen cuando el modelo es suficientemente grande.

---

## ✅ Resumen rápido

- La IA generativa **crea**; la tradicional **analiza**.
- Un LLM predice el siguiente token y tiene miles de millones de parámetros.
- Pilares: **algoritmos (transformers) + datos + cómputo**.
- **Scaling laws:** más escala → más capacidad.
- Entrenamiento: **pre-training** (predecir texto) → **fine-tuning** (útil y seguro, con feedback humano).
- **Context window** = memoria de trabajo limitada.
- Poder: patrones complejos, *in-context learning* y capacidades emergentes.
