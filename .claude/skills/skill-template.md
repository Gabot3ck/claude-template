## Creación de SKILL
### 1.- Estructura
La estructura recomendada es una carpeta por skill, con *SKILL.md* como punto de entrada, y opcionalmente archivos de apoyo como ejemplos, referencias y scripts. Claude Code carga el skill desde rutas como `~/.claude/skills/<skill-name>/SKILL.md` para skills personales o `.claude/skills/<skill-name>/SKILL.md` dentro del proyecto para skills locales.

```bash
.claude/
└── skills/
    └── mi-skill/
        ├── SKILL.md
        ├── reference.md
        ├── examples.md
        └── scripts/
            └── helper.py
```
Los archivos extra no son obligatorios, pero conviene referenciarlos explícitamente desde *SKILL.md* para que Claude sepa cuándo leerlos o ejecutarlos.

### 2.- Frontmatter
En Claude Code, el frontmatter va entre `---` al inicio del archivo y controla cómo se descubre e invoca el skill. Según la documentación oficial, todos los campos son opcionales, pero description es el recomendado porque Claude usa esa `descripción` para decidir cuándo activar el skill automáticamente.

La plantilla completa del frontmatter:
```yaml
---
name: mi-skill
description: Qué hace este skill y cuándo debe usarse.
when_to_use: Frases de activación, ejemplos de prompts o contexto adicional.
argument-hint: "[archivo] [modo]"
arguments:
  - archivo
  - modo
disable-model-invocation: false
user-invocable: true
allowed-tools:
  - Read
  - Grep
  - Bash(git status *)
model: inherit
effort: medium
context: fork
agent: general-purpose
hooks: {}
paths:
  - "src/**/*.ts"
  - "docs/**/*.md"
shell: bash
---
```
- **name**: Nombre del skill. Si se omite, usa el nombre de la carpeta. Solo letras minúsculas, números y guiones (máx 64 chars).
- **description**: Qué hace el skill y cuándo usarlo. Claude lo usa para decidir cuándo aplicarlo. El texto combinado de `description` + `when_to_use` se trunca a 1,536 caracteres.
- **when_to_use**: Contexto adicional de cuándo Claude debería invocarlo (frases, ejemplos de peticiones). Se añade al `description`.
- **argument-hint**: Hint que se muestra en autocompletado. Ej: `[issue-number]` o `[filename]` `[format]`.
- **arguments**: Argumentos posicionales nombrados para sustitución `$nombre`. Lista YAML o string separado por espacios.
- **disable-model-invocation**: `true` = solo tú puedes invocar el skill (Claude no lo ejecuta automáticamente). Para `/deploy`, `/commit`, etc.
- **user-invocable**: `false` = solo Claude puede invocarlo. Para conocimiento de fondo que no tiene sentido como comando
- **allowed-tools**: Herramientas que Claude puede usar sin pedir permiso cuando el skill está activo. Ej: `Bash(git add *) Bash(git commit *)`.
- **model**: Modelo a usar cuando el skill está activo. Ej: `opus`,` sonnet`. `inherit` mantiene el actual.
- **effort**: Nivel de esfuerzo: `low`, `medium`, `high`, `xhigh`, `max`.
- **context**: fork = ejecutar en un subagente aislado con su propio contexto.
- **agent**: Qué tipo de subagente usar cuando `context: fork`. Puede ser built-in (`Explore, Plan`) o un custom de `.claude/agents/`.
- **paths**: Patrones glob que limitan cuándo se activa automáticamente. Ej: `"src/**/*.ts"`. Solo carga el skill cuando Claude trabaja con archivos que coincidan.
- **shell**: Shell para comandos inline: `bash` (default) o `powershell`.


##### Variables de Sustitución Disponibles
Dentro del contenido del skill puedes usar:

| Variable | Qué contiene |
|----------|----------|
| `$ARGUMENTS` | Todo lo que el usuario escribió después del /nombre |
| `$ARGUMENTS[0]`, `$0` | Primer argumento |
| `$ARGUMENTS[1]`, `$1` | Segundo argumento |
| `$nombre` | Argumento nombrado (declarado en `arguments`) |
| `${CLAUDE_SESSION_ID}` | ID de la sesión actual |
| `${CLAUDE_EFFORT}` | Nivel de esfuerzo activo |
| `${CLAUDE_SKILL_DIR}` | Directorio donde vive el SKILL.md |


### 3.- Plantilla base
Esta es una plantilla práctica y segura para empezar un skill reutilizable en Claude Code:
```markdown
---
name: mi-skill
description: Este skill se usa para [tarea específica]. Úsalo cuando el usuario pida [casos concretos o frases típicas].
when_to_use: Ejemplos: "genera documentación", "revisa este diff", "crea un plan de refactor".
disable-model-invocation: false
user-invocable: true
---

# Propósito

Este skill ayuda a Claude a [objetivo principal] de forma consistente y reutilizable.

## Cuándo usarlo

Usar este skill cuando:
- El usuario pida [caso 1].
- El usuario necesite [caso 2].
- Se requiera [caso 3].

No usarlo cuando:
- El pedido sea demasiado general y no requiera este flujo.
- Exista otro skill más específico para la tarea.

## Instrucciones

1. Analiza primero el contexto actual.
2. Identifica el objetivo exacto del usuario.
3. Sigue este procedimiento:
   - Paso A.
   - Paso B.
   - Paso C.
4. Devuelve el resultado en este formato:
   - Sección 1
   - Sección 2
   - Sección 3

## Criterios de calidad

- Debe ser preciso.
- Debe evitar suposiciones no verificadas.
- Debe pedir aclaraciones si faltan datos críticos.

## Recursos adicionales

- Ver [reference.md](reference.md) para detalles extendidos.
- Ver [examples.md](examples.md) para ejemplos de entrada/salida.
```
Si el skill tiene efectos colaterales, por ejemplo deploy, commits, publicar mensajes o ejecutar scripts delicados, lo correcto es poner disable-model-invocation: true para que solo se ejecute manualmente con /mi-skill. La documentación oficial recomienda esto precisamente para workflows que quieres controlar explícitamente

### 4.- Ejemplo de plantilla Skill real con argumentos:
```markdown
---
name: revisar-diff
description: Revisa cambios git y detecta riesgos. Usar cuando el usuario pida revisar un diff o resumir cambios.
disable-model-invocation: true
argument-hint: "[rama-o-contexto]"
arguments:
  - objetivo
allowed-tools:
  - Bash(git diff *)
  - Bash(git status *)
---

# Revisión de cambios

Revisa el contexto indicado: $objetivo

## Contexto git
!`git status --short`
!`git diff HEAD`

## Tarea
1. Resume los cambios.
2. Detecta riesgos técnicos.
3. Sugiere pruebas faltantes.
4. Entrega la respuesta en bullets cortos.
```

### 5.- Ejemplo de plantilla mínima de Skill:
```markdown
---
name: nombre-del-skill
description: Este skill se usa para [tarea concreta]. Usar cuando el usuario pida [casos concretos].
disable-model-invocation: false
---

# Qué hace

Explica el objetivo del skill en 2 a 4 líneas.

## Cuándo usarlo

- Caso 1.
- Caso 2.
- Caso 3.

## Pasos

1. Analiza el contexto.
2. Ejecuta el flujo indicado.
3. Devuelve la salida en el formato esperado.

## Salida esperada

- Resumen
- Hallazgos
- Próximos pasos
```
Un detalle útil: para que Claude use el skill automáticamente como conocimiento de fondo, se debe dejar invocable por modelo; si se desea que aparezca en el menú `/` pero no se autoactive, usar `disable-model-invocation: true`; y si se desea que funcione como conocimiento oculto que el usuario no llamar manualmente, se puede usar `user-invocable: false`.





### 6.- Buenas prácticas:
La descripción debe ser muy específica y escrita pensando en activación, porque Claude la usa para decidir si ese skill aplica al prompt actual. La guía oficial recomienda incluir frases gatillo reales, escenarios concretos y mantener el skill enfocado en una sola tarea o workflow en vez de meter muchas cosas distintas en uno solo.

Conviene también mantener **SKILL.md** relativamente corto y mover detalle pesado a archivos auxiliares, porque cuando un skill se invoca su contenido entra al contexto de la conversación y permanece allí. Además, Claude Code soporta variables como `$ARGUMENTS`, `$0`, `$1`, `$nombre`, `${CLAUDE_SESSION_ID}` y `${CLAUDE_SKILL_DIR}`, así que puedes hacer skills parametrizables o que llamen scripts del propio directorio del skill.
