---
name: auditoria-cro-lift
description: Audita una página web con el modelo LIFT, prioriza fricciones con PIE y genera variantes con ficha de experimento. Úsala para auditorías CRO, ideas de test A/B o variantes de landing.
---

# Auditoría CRO con LIFT

Convierte una página real en hipótesis de experimento en 4 pasos. Cada paso es una respuesta separada: termina el paso, enséñalo y espera a que el usuario diga "sigue" antes de pasar al siguiente.

## Antes de empezar

Pide lo que falte, en una sola pregunta:

1. **Página o páginas** a auditar (URL, archivos del sitio o capturas).
2. **Qué es el negocio** y **para quién** (una frase).
3. **Conversión**: qué acción cuenta como éxito (alta, compra, lead, reserva…).
4. Opcional: tasa de conversión actual y tráfico mensual, si se conocen.

Si puedes, mira la página renderizada (capturas de escritorio y móvil) además del texto o el HTML. El contraste, la posición respecto al pliegue y la jerarquía visual solo se ven así. Si solo tienes texto, dilo y marca esos puntos como SUPUESTO.

## Reglas para todos los pasos

- Cada hallazgo cita evidencia literal de la página: un texto, un elemento o un valor medible (por ejemplo, contraste 1,9:1).
- Lo que no puedas comprobar con lo que ves (velocidad, datos de uso, comportamiento) va marcado como **SUPUESTO**.
- No inventes cifras de tráfico, conversión ni resultados. Si hacen falta, deja el hueco como **[DATO]**.
- No modifiques archivos ni publiques nada salvo que el usuario lo pida.

## Paso 1 · Auditoría LIFT

Evalúa la página con los 6 factores del modelo LIFT (Chris Goward, WiderFunnel):

| Factor | Pregunta |
| --- | --- |
| Propuesta de valor | ¿Queda claro qué obtengo y por qué me interesa? |
| Relevancia | ¿Encaja con lo que esperaba encontrar el visitante? |
| Claridad | ¿Se entiende el mensaje y qué hacer a continuación? |
| Ansiedad | ¿Qué genera dudas o miedo a dar el paso? |
| Distracción | ¿Qué aparta la atención de la acción principal? |
| Urgencia | ¿Hay motivo para actuar ahora? (Solo si es real.) |

Salida: tabla `Factor | Hallazgo | Evidencia literal | Severidad (alta/media/baja)`, con 8 hallazgos como máximo. Sin recomendaciones todavía.

## Paso 2 · Priorización PIE

Convierte los hallazgos en oportunidades y puntúalas de 1 a 10 en Potential (cuánto puede mejorar), Importance (cuánto tráfico o valor pasa por ahí) y Ease (qué fácil es cambiarlo).

Salida: tabla `Oportunidad | P | I | E | Media | Justificación`, ordenada de mayor a menor.

Aparte, lista lo que **no se testea sino que se corrige**: errores, incoherencias, problemas legales o de accesibilidad (por ejemplo, contraste por debajo de WCAG AA 4,5:1).

Recuerda al usuario que las puntuaciones son una opinión del modelo: hay que contrastarlas con datos de analítica y grabaciones de sesión.

## Paso 3 · Variantes y ficha de experimento

Para las 3 oportunidades con mayor puntuación, propone una variante cada una. Indica qué cambia exactamente (copy literal, elementos, orden) y qué se queda igual.

Para la variante con más potencial, rellena esta ficha:

| Campo | Contenido |
| --- | --- |
| Goal | Objetivo de negocio que mueve |
| Opportunity | Problema detectado, con su evidencia |
| Idea | El cambio en una frase |
| Hipótesis | "Si [cambio], entonces [métrica] [sube/baja] porque [razón]" |
| Cambio | Qué se toca y qué se deja igual |
| Métrica primaria | Una sola, con su fórmula |
| Guardrails | Métricas que no deben empeorar |
| Riesgos | Incluye si es un cambio agrupado (varios elementos a la vez) |
| Dependencias | Medición, permisos, desarrollo |
| Criterio de éxito | Mejora significativa de la métrica primaria (α 0,05, potencia 80 %) sin empeorar guardrails más de [DATO] |

Si el usuario dio tasa de conversión (p) y quieres un efecto mínimo relativo, estima el tamaño de muestra por variante con la regla de Lehr: n ≈ 16·p(1−p)/δ², donde δ es la diferencia absoluta. Si el tráfico no da para ese tamaño en 2–4 semanas, dilo claramente.

## Paso 4 · Especificación de la variante

Describe la variante elegida lista para construir: textos exactos, colores con su contraste calculado frente al fondo, tamaños y microcopy. No la construyas salvo que el usuario lo pida.

## Cierre

Termina con tres recordatorios en una línea cada uno:

1. Un hallazgo sin evidencia es una hipótesis, no un dato.
2. La IA propone; el test decide.
3. Si la variante cambia varias cosas a la vez y gana, no sabrás cuál de ellas lo explica.
