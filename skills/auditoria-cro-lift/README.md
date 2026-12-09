# auditoria-cro-lift

Skill de Claude que audita una página web con el modelo LIFT, prioriza las fricciones con PIE y
convierte las mejores en variantes listas para testear, cada una con su ficha de experimento.

Sirve para cualquier página con una conversión clara: home, landing, ficha de producto o
formulario de registro. No es específica de WordPress, pero encaja con un sitio de WordPress
Studio, donde el agente puede leer los archivos y capturar el sitio.

## Por qué

Pedirle a un LLM "mejora esta página" da ideas genéricas y sin evidencia. Esta skill obliga a un
método: cada hallazgo cita lo que hay en la página, lo que no se puede comprobar se marca como
supuesto y ninguna cifra se inventa. El resultado no es una lista de opiniones, sino hipótesis
que se pueden validar con un test A/B.

## Qué hace

Cuatro pasos, con una pausa entre cada uno para que revises antes de seguir:

1. **Auditoría LIFT.** Evalúa la página con los 6 factores del modelo LIFT (propuesta de valor,
   relevancia, claridad, ansiedad, distracción y urgencia). Devuelve una tabla con hallazgo,
   evidencia literal y severidad.
2. **Priorización PIE.** Puntúa cada oportunidad en Potential, Importance y Ease. Separa lo que
   no se testea sino que se corrige: errores, temas legales o de accesibilidad.
3. **Variantes y ficha de experimento.** Una variante para cada una de las 3 mejores
   oportunidades y, para la más prometedora, la ficha completa: goal, opportunity, idea,
   hipótesis, cambio, métrica primaria, guardrails, riesgos, dependencias y criterio de éxito.
   Si das tasa de conversión, estima el tamaño de muestra.
4. **Especificación de la variante.** Textos exactos, colores con su contraste calculado,
   tamaños y microcopy, lista para construir.

## Reglas que sigue

- Evidencia literal de la página en cada hallazgo.
- `SUPUESTO` en todo lo que no puede comprobar (velocidad, datos de uso, comportamiento).
- `[DATO]` en lugar de cifras inventadas de tráfico o conversión.
- No modifica archivos ni publica nada salvo que se lo pidas.

## Qué necesita

- La página: URL, archivos del sitio o capturas.
- Una frase sobre el negocio y para quién es.
- Qué cuenta como conversión.
- Opcional: tasa de conversión y tráfico mensual.

Para detectar problemas visuales (contraste, contenido bajo el pliegue, jerarquía) el modelo
tiene que ver la página renderizada. Con solo texto o HTML, los marca como supuestos.

## Instalación

**Claude (cuenta):** sube la carpeta comprimida en zip desde la configuración de Skills, o
guárdala desde una tarjeta de propuesta en una sesión.

**Claude Code (local):**

```bash
git clone https://github.com/PabloMoratinos/WordPress-AI-tools.git
cp -r WordPress-AI-tools/skills/auditoria-cro-lift ~/.claude/skills/
```

**Repo de proyecto:** copia la carpeta `auditoria-cro-lift/` en `.claude/skills/` del repo.

## Uso

```
/auditoria-cro-lift
```

O simplemente: *"audita la home de mi sitio con heurísticas de CRO y dame variantes para
testear"*.

## Estructura

```
auditoria-cro-lift/
├── SKILL.md
└── README.md
```

## Fuentes

- Modelo LIFT: Chris Goward, WiderFunnel (hoy Conversion).
  [conversion.com](https://conversion.com/?p=4613)
- Contraste mínimo: WCAG 2.x, nivel AA (4,5:1 para texto normal).
- Tamaño de muestra: regla de Lehr, n ≈ 16·p(1−p)/δ² por variante (α 0,05, potencia 80 %).

## Licencia

Copyright (C) 2026 Pablo Moratinos

Este programa es software libre: puedes redistribuirlo y/o modificarlo bajo los términos de la
GNU General Public License publicada por la Free Software Foundation, en su versión 2 o
cualquier versión posterior.

Se distribuye con la esperanza de que sea útil, pero SIN NINGUNA GARANTÍA, ni siquiera la
garantía implícita de COMERCIABILIDAD o IDONEIDAD PARA UN PROPÓSITO PARTICULAR. Consulta la
GNU General Public License para más detalles: [`LICENSE`](../../LICENSE).
