---
name: karpathy-obsidian-vault
description: >
  Gestiona un vault de Obsidian siguiendo el Sistema Karpathy: flujo unidireccional raw/ → wiki/
  con ingesta, archivo y mantenimiento de conocimiento. Usa esta skill siempre que el usuario
  mencione su vault, diga "inicializar vault", "ingestar", "archivar", "mantenimiento",
  "buscar en la wiki", "estado del vault", o pida trabajar con ficheros en raw/ o wiki/.
  También actívala cuando el usuario comparta un documento y quiera procesarlo, resumirlo
  o añadirlo a su base de conocimiento personal.
---

# Vault Karpathy-Obsidian

Sistema personal de wiki donde el conocimiento en bruto se transforma progresivamente en síntesis propias.

**Flujo unidireccional**: `raw/` → `wiki/`

## Estructura del vault

| Carpeta | Contenido |
|---|---|
| `raw/` | Fuentes en bruto. **Inmutables**: nunca editar. |
| `wiki/conceptos/` | Una nota por concepto. |
| `wiki/entidades/` | Personas, organizaciones, proyectos. |
| `wiki/resumenes/` | Resumen de cada fuente en `raw/`. |
| `wiki/sintesis/` | Síntesis propias que cruzan múltiples fuentes. |
| `wiki/gold/` | Copia de ficheros de `raw/` ya ingestados. |
| `wiki/indice.md` | Mapa navegable de toda la wiki. |
| `vitacora.md` | Registro cronológico de operaciones. |

---

## Comandos

Ejecuta sin pedir confirmación salvo que se indique.

| Comando | Acción |
|---|---|
| `inicializar vault` | Crea carpetas, `wiki/indice.md` (formato § *wiki/indice.md*) y `vitacora.md` (formato § *Inicializar*). |
| `ingestar` | Procesa todos los ficheros de `raw/` en orden alfabético. |
| `ingestar <fichero>` | Procesa el fichero indicado de `raw/`. |
| `archivar` | Archiva todos los ficheros de `raw/` ya ingestados. |
| `archivar <fichero>` | Archiva el fichero indicado de `raw/`. |
| `mantenimiento` | Ejecuta el proceso de mantenimiento completo. |
| `buscar <tema>` | Navega la wiki y devuelve notas relevantes con resumen de una línea. |
| `estado` | Lee `wiki/indice.md` y `vitacora.md` y devuelve estadísticas. |

---

## Proceso de ingesta

Para cada fichero en `raw/`:

1. **Leer** el documento sin modificarlo.
2. **Crear resumen** → `wiki/resumenes/<Nombre-Resumen>.md` — formato en `references/formatos.md` § *Resumen*.
3. **Extraer conceptos nuevos** → `wiki/conceptos/<Nombre>.md` — formato en `references/formatos.md` § *Concepto*. Si ya existe, enriquecer la nota existente.
4. **Extraer entidades nuevas** → `wiki/entidades/<Nombre>.md` — formato en `references/formatos.md` § *Entidad*. Si ya existe, enriquecer.
5. **Actualizar** `wiki/indice.md` — formato en `references/formatos.md` § *wiki/indice.md*.
6. **Registrar** en `vitacora.md` — formato en `references/formatos.md` § *Ingestar*.

---

## Proceso de archivo

Para cada fichero a archivar:

1. **Verificar** que existe en `wiki/gold/` un fichero con el mismo prefijo (señal de ingesta completa).
2. **Copiar** `raw/<nombre>` → `wiki/gold/<nombre>_YYYY-MM-DD.md`.
3. **Eliminar** el original de `raw/`.
4. **Registrar** en `vitacora.md` — formato en `references/formatos.md` § *Archivar*.

---

## Proceso de mantenimiento

1. **Revisar enlaces rotos**: detectar `[[wikilinks]]` que apuntan a notas inexistentes → crearlas o corregirlas.
2. **Consolidar duplicados**: fusionar notas de `wiki/conceptos/` o `wiki/entidades/` que cubran lo mismo; redirigir enlaces.
3. **Promover síntesis**: cuando varias notas de `wiki/resumenes/` o `wiki/conceptos/` comparten tema recurrente → crear o actualizar nota en `wiki/sintesis/`.
4. **Actualizar `wiki/indice.md`** — formato en `references/formatos.md` § *wiki/indice.md*: todas las notas del vault deben tener entrada en el índice.
5. **Registrar** en `vitacora.md` — formato en `references/formatos.md` § *Mantenimiento*.

---

## Proceso de navegación (bajo consumo de tokens)

Orden estricto — detenerse en el primer nivel que resuelva la pregunta:

1. **Leer `wiki/indice.md`** — siempre primero. Da el mapa completo.
2. **Inferir por nombre de fichero** — el patrón `Nombre-De-Concepto.md` anticipa el contenido.
3. **Leer solo el frontmatter** — bloque YAML (primeras líneas) para confirmar tipo, fuentes y tags.
4. **Buscar por palabra clave** — grep sobre `wiki/` en lugar de abrir notas una a una.
5. **Seguir wikilinks con criterio** — solo si la nota actual los referencia como directamente relevantes.

---

## Convenciones

- **Títulos de nota**: descriptivos, en español, en minúsculas salvo nombres propios.
- **Wikilinks**: `[[nombre de nota]]` para enlazar conceptos relacionados.
- **Nombres de fichero (wiki)**: `Nombre-De-Concepto.md` — palabras capitalizadas separadas por guion.
- **Nombres de fichero (gold)**: `<nombre-original>_YYYY-MM-DD.md`.
- **Fechas**: siempre `YYYY-MM-DD`.
- **No duplicar contenido**: si un concepto ya existe, enlazar; no copiar.

---

## Referencias — `references/formatos.md`

Lee la sección correspondiente antes de crear o actualizar cada fichero:

| Fichero | Sección en `references/formatos.md` |
|---|---|
| `wiki/conceptos/<Nombre>.md` | § *Concepto* |
| `wiki/entidades/<Nombre>.md` | § *Entidad* |
| `wiki/resumenes/<Nombre>.md` | § *Resumen* |
| `wiki/sintesis/<Nombre>.md` | § *Síntesis* |
| `wiki/indice.md` | § *wiki/indice.md* |
| `vitacora.md` — entrada Inicializar | § *Inicializar* |
| `vitacora.md` — entrada Ingestar | § *Ingestar* |
| `vitacora.md` — entrada Archivar | § *Archivar* |
| `vitacora.md` — entrada Mantenimiento | § *Mantenimiento* |
| `vitacora.md` — entrada Buscar | § *Buscar* |
| `vitacora.md` — entrada Estado | § *Estado* |
