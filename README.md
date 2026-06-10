# ContextKarpathyObsidian

> **Skill de Claude para Cowork** — Esta carpeta es tanto el vault de conocimiento como el repositorio de la skill que lo gestiona. La skill define el comportamiento de Claude para operar el vault; el vault es el resultado de usarla.

Sistema personal de wiki donde el conocimiento en bruto se transforma progresivamente en síntesis propias, gestionado por Claude a través de Cowork.

El flujo es unidireccional: `raw/` → `wiki/`.

---

## Prerrequisitos

- [Claude](https://claude.ai) con acceso a **Cowork** (modo escritorio)
- La skill `karpathy-obsidian-vault` instalada en Claude (ver sección [Distribución](#distribución))

---

## Estructura del vault

```
.
├── raw/                  # Fuentes en bruto (PDF, txt, artículos…). Inmutables.
├── wiki/
│   ├── conceptos/        # Una nota por concepto
│   ├── entidades/        # Personas, organizaciones, proyectos
│   ├── resumenes/        # Resúmenes de cada fuente de raw/
│   ├── sintesis/         # Síntesis propias que cruzan múltiples fuentes
│   ├── gold/             # Copias archivadas de raw/ una vez ingestadas
│   └── indice.md         # Índice navegable de toda la wiki
├── vitacora.md           # Registro cronológico de operaciones
└── CLAUDE.md             # Instrucciones del sistema para Claude
```

---

## Comandos

Se ejecutan escribiéndolos directamente en Cowork:

| Comando | Acción |
|---|---|
| `inicializar vault` | Crea la estructura de carpetas, `indice.md` y `vitacora.md` |
| `ingestar` | Procesa todos los ficheros de `raw/` pendientes |
| `ingestar <fichero>` | Procesa un fichero concreto de `raw/` |
| `archivar` | Mueve a `wiki/gold/` los ficheros de `raw/` ya ingestados |
| `archivar <fichero>` | Archiva un fichero concreto |
| `mantenimiento` | Revisa enlaces rotos, consolida duplicados y promueve síntesis |
| `buscar <tema>` | Localiza notas relevantes sobre un tema |
| `estado` | Muestra número de notas por carpeta, última actividad y pendientes en `raw/` |

---

## Quick start

1. Clona el repositorio y ábrelo como carpeta de trabajo en Cowork.
2. Deposita uno o varios documentos en `raw/`.
3. Escribe `ingestar` en Cowork — Claude generará resúmenes, conceptos y entidades en `wiki/`.
4. Cuando la ingesta esté completa, escribe `archivar` para mover las fuentes a `wiki/gold/`.
5. Usa `buscar <tema>` para navegar el conocimiento acumulado.

---

## Distribución

La skill se distribuye como un fichero `.skill` (archivo zip con extensión renombrada) que incluye el fichero `SKILL.md` con las instrucciones para Claude.

### Instalar la skill

1. Descarga el fichero `karpathy-obsidian-vault.skill`.
2. En Claude desktop, ve a **Settings → Capabilities**.
3. Arrastra el fichero `.skill` o usa el botón de importar.
4. La skill quedará disponible automáticamente en Cowork.

### Crear el fichero .skill

Una skill es un directorio con un único fichero `SKILL.md` comprimido en zip con extensión `.skill`. La estructura mínima es:

```
karpathy-obsidian-vault/
└── SKILL.md
```

`SKILL.md` debe comenzar con un frontmatter YAML con los campos `name` y `description`:

```markdown
---
name: karpathy-obsidian-vault
description: >
  Descripción que Claude usa para decidir cuándo activar la skill.
  Debe incluir los triggers principales (palabras clave y situaciones).
---

# Contenido de la skill

Instrucciones que Claude seguirá cuando la skill esté activa...
```

Una vez listo el directorio, genera el fichero `.skill` desde la carpeta raíz del repositorio:

```bash
zip -r karpathy-obsidian-vault.skill karpathy-obsidian-vault/
```

### Distribuir la skill

Comparte el fichero `karpathy-obsidian-vault.skill` resultante. Para instalarlo, el destinatario solo necesita arrastrarlo a **Settings → Capabilities** en Claude desktop — no hay dependencias adicionales.
