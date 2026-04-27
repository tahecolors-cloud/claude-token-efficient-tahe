# TAHE Edition — claude-token-efficient

> 8 reglas para que Claude trabaje mejor, responda más directo y gaste menos tokens.
> Un solo archivo de texto. Sin código, sin plugins, en 60 segundos.

---

## ¿Qué problema resuelve?

Por defecto, Claude abre cada respuesta con relleno que no aporta nada:

**Sin el archivo:**
> "¡Claro! ¡Excelente pregunta! Déjame ayudarte con eso... [3 párrafos]... ¡Espero que esto ayude! ¡Avísame si necesitas algo más!"

**Con el archivo:**
> "Bug: condición <= causa un error. Fix: i < arr.length"

Misma información. 75% menos tokens.

---

## Las 8 Reglas

| # | Regla | Estado |
|---|-------|--------|
| 1 | Lee los archivos existentes antes de escribir | Original |
| 2 | Exhaustivo en razonamiento, conciso en output | Original |
| 3 | Salta archivos mayores de 100KB | Original |
| 4 | **Calibra la respuesta a la complejidad de lo que pides** | Mejorada por TAHE |
| 5 | Sin emojis ni em-dashes. **Responde en el idioma del usuario** | Mejorada por TAHE |
| 6 | No adivines APIs, versiones ni nombres de paquetes | Original |
| 7 | **Al fallar: para, reporta el error completo, propone fix** | Nueva por TAHE |
| 8 | **Las instrucciones del usuario siempre prevalecen** | Nueva por TAHE |

---

## Instalación

### Opción A — Global (recomendada): funciona en todas tus sesiones

```bash
curl -o ~/.claude/CLAUDE.md https://raw.githubusercontent.com/tahecolors-cloud/claude-token-efficient-tahe/main/CLAUDE.md
```

### Opción B — Por proyecto

```bash
cd tu-proyecto/
curl -o CLAUDE.md https://raw.githubusercontent.com/tahecolors-cloud/claude-token-efficient-tahe/main/CLAUDE.md
```

### Opción C — Claude Desktop / Cowork (sin terminal)

Descarga el archivo `CLAUDE.md` de este repositorio y ponlo en la carpeta que tienes conectada a Claude Desktop. Se detecta automáticamente.

---

## Ahorro real (benchmark)

| Prompt | Sin archivo | Con archivo | Ahorro |
|--------|-------------|-------------|--------|
| Explicar async/await | 180 palabras | 65 palabras | -64% |
| Code review | 120 palabras | 30 palabras | -75% |
| ¿Qué es una API REST? | 110 palabras | 55 palabras | -50% |
| Corregir un error | 55 palabras | 20 palabras | -64% |

---

## Créditos

Gracias a **[Drona Gangarapu](https://github.com/drona23/claude-token-efficient)** por crear el proyecto original `claude-token-efficient` (MIT License).

Esta versión fue mejorada y adaptada al español por **[@HolaTahe](https://github.com/tahecolors-cloud)** — TAHE, Agencia de Inteligencia Artificial.

---

MIT License
