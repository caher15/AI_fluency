# Lección 6 — Capabilities and Limitations

> Curso: **AI Fluency** · Notas personales

---

## 1. La idea central

Para trabajar bien con la IA hay que **entender sus fortalezas y sus limitaciones**, igual que harías con un **nuevo colaborador** en un equipo: no le das cualquier tarea sin saber en qué es bueno y en qué no.

---

## 2. Limitaciones principales

### 2.1 Limitada por sus datos de entrenamiento
- El modelo solo "sabe" lo que vio durante su entrenamiento.
- Tiene una **fecha de corte de conocimiento (*knowledge cutoff*)**: no conoce eventos posteriores a la fecha en que se entrenó (a menos que tenga herramientas como búsqueda web).

### 2.2 Información incorrecta y alucinaciones
- Puede cometer errores.
- **Alucinación (*hallucination*):** cuando el modelo genera algo que **suena convincente y posible, pero es falso** (un dato inventado, una cita que no existe, una función de librería que no existe).
- ¿Por qué pasa? Porque funciona con **patrones estadísticos**: genera lo que *parece* una respuesta probable, no consulta una base de datos de hechos verificados.

> 💡 Regla práctica: verifica datos, cifras, citas y referencias antes de usarlos en algo importante.

### 2.3 Ventana de contexto limitada
- La **context window** es la cantidad de información que puede procesar **a la vez**.
- Si el documento o la conversación es demasiado largo, parte de la información queda fuera y el modelo no la considera.

### 2.4 Salida no determinista (*non-deterministic output*)
- Si le haces la misma pregunta dos veces, **puede responder distinto**.
- Esto es porque toma **decisiones probabilísticas** al elegir cada palabra.

| Esto es bueno para… | Requiere cuidado cuando… |
|---|---|
| Lluvia de ideas (*brainstorming*) | Necesitas **consistencia** |
| Escritura creativa | Necesitas **precisión** (datos, cálculos, código crítico) |
| Explorar alternativas | El resultado debe ser reproducible |

### 2.5 Temperature (temperatura)
- Es el parámetro que **controla la aleatoriedad** del modelo.
  - **Temperatura baja** → respuestas más predecibles, conservadoras y consistentes.
  - **Temperatura alta** → respuestas más variadas y creativas (pero con más riesgo de desviarse).

### 2.6 No tiene acceso a tu información
- Es como tener un **compañero brillante que no tiene acceso a tu base de datos** ni a tus archivos: puede razonar muy bien, pero si no le das la información necesaria, no puede resolver el problema con datos reales.
- Por eso es clave **darle contexto** en el prompt.

---

## 3. Humano + IA: cada uno aporta algo distinto

| El humano aporta | La IA aporta |
|---|---|
| 🧠 Pensamiento crítico | ⚡ Velocidad |
| ⚖️ Juicio | 📈 Escala (mucho trabajo a la vez) |
| 🎨 Creatividad (dirección, visión) | 🔍 Reconocimiento de patrones |
| 🛡️ Supervisión ética | 🖥️ Capacidad de procesar grandes cantidades de información |

**Conclusión:** la mejor colaboración combina ambas partes. La IA acelera y amplía el trabajo; la persona decide, valida y se responsabiliza del resultado.

---

## ✅ Resumen rápido

- Trata a la IA como un **nuevo colaborador**: conoce sus fortalezas y límites.
- Está limitada por sus **datos de entrenamiento** y su **fecha de corte**.
- Puede **alucinar**: respuestas que suenan bien pero son falsas → verifica.
- **Context window** limitada.
- Respuestas **no deterministas**; la **temperatura** controla la aleatoriedad.
- No conoce tu información si no se la das.
- Humano = juicio, ética, pensamiento crítico · IA = velocidad, escala, patrones.
