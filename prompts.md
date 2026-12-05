# 🧠 Bitácora de prompts · Domador de la IA

**Equipo:** [nombre de la startup]
**Encargo:** 🌫️ Aire · ¿Podemos predecir el PM2.5 de mañana?
**Domador de la IA:** [tu nombre y usuario de GitHub]

> La IA propone, el equipo propone, el equipo verifica.

---

## Prompt #1 · Entender los datos
**Prompt:**
Te adjunto un archivo de calidad del aire del Valle de Aburrá. Explícame qué significa cada columna como si yo nunca hubiera visto un dataset, y dime 3 preguntas interesantes que podría responder con él.

**Qué respondió Claude (resumen):** [2-3 líneas]
**¿Funcionó?** Sí / No / A medias
**Qué verificamos nosotros:** [qué comprobamos]
**Resultado de la verificación:** [lo que encontramos]

---

## Prompt #2 · Calidad de los datos
**Prompt:**
Revisa este archivo: ¿hay valores raros, faltantes o duplicados? ¿Qué rango de fechas cubre? Dime cómo comprobar cada cosa tú mismo, no solo el resultado.

**Qué respondió Claude (resumen):** [2-3 líneas]
**¿Funcionó?** Sí / No / A medias
**Qué verificamos nosotros:** [qué comprobamos]
**Resultado de la verificación:** [lo que encontramos]

---

## Prompt #3 · El modelo
**Prompt:**
Quiero predecir el PM2.5 de mañana usando el PM2.5 de hoy, el mes y el día de la semana. Explícame paso a paso cómo hacerlo en [Google Sheets / Python], sin saltarte nada.

**Qué respondió Claude (resumen):** [2-3 líneas]
**¿Funcionó?** Sí / No / A medias
**Qué verificamos nosotros:** [qué comprobamos]
**Resultado de la verificación:** [lo que encontramos]

---

## Prompt #4 · Exigirle más al modelo
**Prompt:**
Compara mi modelo contra una línea base simple: "mañana = hoy". ¿Mi modelo realmente la mejora? Si divido en entrenamiento y prueba, hazlo por fecha, no al azar. ¿Qué supuestos estás haciendo y qué podría estar mal en esta respuesta?

**Qué respondió Claude (resumen):** [2-3 líneas]
**¿Funcionó?** Sí / No / A medias
**Qué verificamos nosotros:** [qué comprobamos]
**Resultado de la verificación:** [lo que encontramos]

---

## Prompt #5 · Revisar la conclusión
**Prompt:**
Revisa mi conclusión: "[escribe tu conclusión]". ¿Está respaldada por los datos? ¿Qué me falta verificar?

**Qué respondió Claude (resumen):** [2-3 líneas]
**¿Funcionó?** Sí / No / A medias
**Qué verificamos nosotros:** [qué comprobamos]
**Resultado de la verificación:** [lo que encontramos]

---

## ✅ Cifras verificadas por el equipo

| Cifra | Lo que dijo la tarjeta o Claude | Lo que encontramos nosotros | ¿Coincide? | Quién la verificó |
|---|---|---|---|---|
| Filas con `supera_norma_37 = SI` | 180 | [ ] | [ ] | [ ] |
| [otra cifra] | [ ] | [ ] | [ ] | [ ] |

## 📝 Resumen de 3 líneas (para el README y el cartel)
1. **Qué propuso la IA:** [ ]
2. **Qué corrigió o decidió el equipo:** [ ]
3. **Qué cifra verificamos con nuestras manos:** [ ]
