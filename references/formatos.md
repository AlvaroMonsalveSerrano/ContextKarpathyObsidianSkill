# Formatos y plantillas del vault

Plantillas de referencia para cada tipo de fichero. Copiar y rellenar los campos entre `<>`.

---

## Notas wiki — Frontmatter YAML

Toda nota en `wiki/` debe comenzar con este bloque YAML. El campo `tipo` determina dónde se guarda.

### Concepto (`wiki/conceptos/`)

```yaml
---
fecha: YYYY-MM-DD
tipo: concepto
fuentes: [<nombre-fichero-raw>]
tags: []
---
```

Estructura recomendada del cuerpo:

```markdown
# <nombre del concepto>

Definición clara y concisa del concepto.

## Relaciones

- [[Concepto-Relacionado-1]] — breve descripción de la relación.
- [[Entidad-Relacionada]] — breve descripción de la relación.

## Ejemplos

Ejemplos concretos o casos de uso.

## Notas

Matices, excepciones o aspectos a profundizar.
```

---

### Entidad (`wiki/entidades/`)

```yaml
---
fecha: YYYY-MM-DD
tipo: entidad
fuentes: [<nombre-fichero-raw>]
tags: []
---
```

Estructura recomendada del cuerpo:

```markdown
# <nombre de la entidad>

Descripción breve: quién es / qué es / qué hace.

## Contexto

Rol, ámbito, relevancia dentro del vault.

## Relaciones

- [[Concepto-Relacionado]] — breve descripción.
- [[Otra-Entidad]] — breve descripción.

## Fuentes

Referencias a los documentos donde aparece.
```

---

### Resumen (`wiki/resumenes/`)

```yaml
---
fecha: YYYY-MM-DD
tipo: resumen
fuentes: [<nombre-fichero-raw>]
tags: []
---
```

Estructura recomendada del cuerpo:

```markdown
# <título descriptivo del documento>

**Fuente**: `raw/<nombre-fichero-original>`

## Síntesis

Resumen del contenido en 3-5 párrafos.

## Ideas principales

- Idea 1
- Idea 2
- ...

## Conceptos extraídos

- [[Concepto-1]]
- [[Concepto-2]]

## Entidades mencionadas

- [[Entidad-1]]
- [[Entidad-2]]
```

---

### Síntesis (`wiki/sintesis/`)

```yaml
---
fecha: YYYY-MM-DD
tipo: sintesis
fuentes: [<fichero-1>, <fichero-2>]
tags: []
---
```

Estructura recomendada del cuerpo:

```markdown
# <título de la síntesis>

Contexto: por qué se cruzan estas fuentes y qué pregunta responde esta síntesis.

## Argumento central

Tesis o idea principal que emerge del cruce de fuentes.

## Desarrollo

Argumentación con referencias a notas de conceptos y resúmenes.

## Tensiones o contradicciones

Aspectos donde las fuentes divergen o se contradicen.

## Conclusión

Síntesis final y posibles líneas de profundización.

## Fuentes cruzadas

- [[Resumen-Fuente-1]]
- [[Resumen-Fuente-2]]
- [[Concepto-Relacionado]]
```

---

## wiki/indice.md — Estructura completa

```markdown
---
titulo: Índice de la Wiki
actualizado: YYYY-MM-DD
---

# Índice de la Wiki

<Descripción general del vault: propósito, temática principal y estado actual del conocimiento acumulado.>

## Conceptos

1. [[Nombre-De-Concepto]] — Una línea describiendo el concepto.

## Entidades

1. [[Nombre-De-Entidad]] — Una línea describiendo la entidad.

## Resúmenes

1. [[Nombre-De-Resumen]] — `raw/nombre-fichero-original`

## Síntesis

1. [[Nombre-De-Sintesis]] — Una línea describiendo la síntesis.
```

---

## vitacora.md — Entradas por operación

Cada entrada corresponde a una operación. El separador `---` va al final de cada entrada.

### Inicializar

```markdown
## YYYY-MM-DD — Inicializar

- **Operación**: Inicializar
- **Generado**: `wiki/indice.md`, `vitacora.md` y estructura de directorios

---
```

### Ingestar

```markdown
## YYYY-MM-DD — Ingestar

- **Operación**: Ingestar
- **Fuente**: `raw/<nombre-archivo>`
- **Generado**: `wiki/resumenes/<Nombre>.md`, `wiki/conceptos/<Nombre>.md`, `wiki/entidades/<Nombre>.md`
- **Actualizado**: `wiki/indice.md`

---
```

### Archivar

```markdown
## YYYY-MM-DD — Archivar

- **Operación**: Archivar
- **Generado**: `wiki/gold/<nombre-archivo>_YYYY-MM-DD.md`
- **Eliminado**: `raw/<nombre-archivo>`

---
```

### Mantenimiento

```markdown
## YYYY-MM-DD — Mantenimiento

- **Operación**: Mantenimiento
- **Actualizado**: <lista de notas modificadas>
- **Generado**: <lista de notas creadas, si las hay>

---
```

### Buscar

```markdown
## YYYY-MM-DD — Buscar

- **Operación**: Buscar
- **Consulta**: <término o tema buscado>

---
```

### Estado

```markdown
## YYYY-MM-DD — Estado

- **Operación**: Estado

---
```
