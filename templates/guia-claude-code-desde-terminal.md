# Guía Práctica: Cómo Iniciar Proyectos con Claude Code desde Terminal

## Conceptos Clave Antes de Empezar

Claude Code funciona con una arquitectura de archivos que se leen automáticamente al inicio de cada sesión. Hay un límite práctico importante: **Claude puede seguir de forma confiable entre 100 y 150 instrucciones personalizadas** (el sistema ya consume ~50 del presupuesto), por lo que todo debe ser conciso y relevante.

### La Jerarquía de Configuración

```
~/.claude/CLAUDE.md              ← Global (aplica a TODOS tus proyectos)
~/.claude/settings.json          ← Permisos y configuración global

./CLAUDE.md                      ← Proyecto compartido (va al repo, lo ve el equipo)
./.claude/CLAUDE.md              ← Alternativa al anterior
./CLAUDE.local.md                ← Tu config local (NO va al repo, solo tú)

./.claude/settings.json          ← Permisos del proyecto
./.claude/rules/                 ← Reglas con scope por tipo de archivo
./.claude/skills/                ← Skills (slash commands personalizados)
./.claude/agents/                ← Subagentes especializados
```

La prioridad es: managed > flags CLI > proyecto > usuario global.

---

## Paso 1: Configuración Global (Solo una vez)

Esto aplica a todos tus proyectos. Aquí van SOLO las cosas universales.

### 1.1 Crear tu CLAUDE.md global

```bash
mkdir -p ~/.claude
nano ~/.claude/CLAUDE.md
```

```markdown
# Perfil de Desarrollo

## Stack Principal
- Lenguaje: TypeScript (strict mode)
- Estilos: Tailwind CSS
- Testing: Jest + Testing Library
- Backend: Node.js + Express cuando aplique
- Base de datos: PostgreSQL cuando aplique

## Estándares de Código
- ES Modules (import/export), nunca CommonJS (require)
- Tipos estrictos en todo: parámetros, retornos, variables
- Nombres descriptivos en inglés para código, comentarios en español si se indica
- Funciones pequeñas de responsabilidad única

## Seguridad (siempre)
- Sanitizar toda entrada de usuario
- Usar prepared statements para queries SQL
- No exponer información sensible en respuestas de error
- Variables de entorno para secretos, nunca hardcoded

## Accesibilidad (siempre)
- HTML semántico (header, main, nav, footer, article, section)
- Atributos alt en imágenes
- Labels en formularios
- Navegable por teclado
- Contraste WCAG AA mínimo

## Testing
- Escribir tests antes de reportar que algo está terminado
- Ejecutar los tests después de implementar

## Comandos de verificación
- Lint: npx eslint .
- Types: npx tsc --noEmit
- Tests: npx jest
```

> **Nota importante:** Mantén este archivo en ~120 líneas máximo. Si Claude ya hace algo bien sin la instrucción, no la incluyas.

---

## Paso 2: Iniciar un Proyecto — Landing Page (con SEO)

### 2.1 Crear el proyecto e inicializar

```bash
mkdir ~/projects/landing-cliente-x
cd ~/projects/landing-cliente-x

# Inicializar el proyecto con tu framework
npm create astro@latest . -- --template minimal --typescript strict

# Entrar a Claude Code
claude
```

### 2.2 Generar CLAUDE.md del proyecto con /init

Ya dentro de Claude Code, ejecuta:

```
/init
```

Esto analiza tu proyecto y genera un `CLAUDE.md` base. Luego edítalo para agregar contexto específico:

```markdown
# Landing Page — Cliente X

## Sobre el proyecto
Landing page corporativa para [Cliente X]. Objetivo: captar leads.
Framework: Astro 5 con Tailwind CSS y TypeScript.
Deploy: Hostinger

## Comandos
- Dev: npm run dev
- Build: npm run build
- Preview: npm run preview
- Tests: npx jest
- Lint: npx eslint src/

## Estructura
src/
├── components/    # Componentes Astro
├── layouts/       # Layout principal
├── pages/         # Rutas (index, gracias, etc.)
├── styles/        # CSS global
└── utils/         # Helpers

## Convenciones
- Componentes: PascalCase (HeroSection.astro)
- Utilidades: camelCase
- Imágenes optimizadas en WebP/AVIF via CDN
```

### 2.3 Crear Rules específicas del proyecto

Las rules se cargan **condicionalmente** según el tipo de archivo o ruta que Claude esté leyendo/editando, lo que las hace perfectas para SEO que solo aplica a este proyecto.

```bash
mkdir -p .claude/rules
```

**`.claude/rules/seo.md`** — Se carga cuando Claude trabaja en páginas:

```markdown
---
when_to_use: "When creating or editing pages, layouts, or HTML templates"
---

# SEO On-Page

Cada página debe incluir:
- Tag <title> único y descriptivo (50-60 chars)
- Meta description única (150-160 chars)
- Un solo <h1> por página con keyword principal
- Jerarquía de headings lógica (h1 > h2 > h3)
- Canonical URL
- Open Graph tags (og:title, og:description, og:image, og:url)
- Twitter Card tags
- Atributo lang="es" en <html>
- Lazy loading en imágenes below the fold
- URLs amigables y descriptivas

Al finalizar el proyecto generar:
- sitemap.xml
- robots.txt
- Schema.org/JSON-LD según corresponda
```

**`.claude/rules/performance.md`**:

```markdown
---
when_to_use: "When working on components, images, or build configuration"
---

# Performance

- Imágenes: formatos WebP/AVIF, srcset para responsive
- Code splitting automático de Astro (islands architecture)
- CSS crítico inline, resto defer
- Preconnect a CDN y servicios externos
- Lighthouse target > 90 en todas las métricas
```

### 2.4 El flujo de trabajo real

Ahora sí, dentro de Claude Code usas el enfoque **Spec-Driven**:

```
# FASE 1: Explorar y Planificar (Plan Mode con Shift+Tab)
# Activa plan mode para que Claude NO haga cambios, solo analice

> Necesito una landing page para [Cliente X] que es una empresa de 
> consultoría IT. Debe tener: Hero con CTA, sección de servicios (4), 
> testimonios, formulario de contacto con Nodemailer, y footer.
> Mobile first, accesible, SEO optimizado.
> Crea un plan detallado de implementación.
```

Claude te devuelve un plan. Lo revisas, ajustas, y luego:

```
# FASE 2: Implementar (sal de plan mode)

> Implementa el plan. Empieza por el layout principal y el Hero.
> Después de cada componente, ejecuta el build para verificar que compila.
```

```
# FASE 3: Verificar

> Ejecuta npm run build y verifica que no hay errores.
> Revisa que todas las páginas tengan los meta tags SEO correctos.
> Haz un checklist de accesibilidad del HTML generado.
```

```
# FASE 4: Commit

> Haz commit con un mensaje descriptivo y descriptivo
```

---

## Paso 3: Iniciar un Proyecto — Chatbot para Intranet (sin SEO)

### 3.1 Crear el proyecto

```bash
mkdir ~/projects/chatbot-intranet
cd ~/projects/chatbot-intranet

# Inicializar (puede ser Next.js para esta)
npx create-next-app@latest . --typescript --tailwind --app --src-dir

claude
```

### 3.2 CLAUDE.md del proyecto

```
/init
```

Luego editar:

```markdown
# Chatbot Intranet — [Empresa Y]

## Sobre el proyecto
Chatbot interno para soporte de TI. Solo accesible por VPN/intranet.
NO requiere SEO. Requiere autenticación RBAC.
Stack: Next.js + TypeScript + Tailwind + PostgreSQL + Express API

## Comandos
- Dev: npm run dev
- Build: npm run build
- Tests: npx jest --coverage
- DB migrate: npx prisma migrate dev
- DB seed: npx prisma db seed

## Estructura
src/
├── app/           # App Router de Next.js
├── components/    # UI del chat
├── lib/           # Lógica de negocio, auth, db
├── api/           # API routes
└── types/         # Tipos TypeScript compartidos

## Reglas específicas
- Toda ruta debe validar sesión y permisos
- Logs de todas las acciones del usuario (auditoría)
- Rate limiting en endpoints de chat
- WebSocket para mensajes en tiempo real
```

### 3.3 Rules del proyecto (sin SEO, con auth)

**`.claude/rules/auth.md`**:

```markdown
---
when_to_use: "When creating API routes, pages, or middleware"
---

# Autenticación y Autorización

- Toda ruta protegida debe verificar sesión válida via middleware
- Implementar RBAC: admin, soporte, usuario
- Tokens JWT con expiración corta (15min access, 7d refresh)
- Logout debe invalidar token en servidor
- Registrar intentos fallidos de login
- Bloquear después de 5 intentos (lockout 15min)
```

**`.claude/rules/chat-ux.md`**:

```markdown
---
when_to_use: "When working on chat components or WebSocket logic"
---

# UX del Chat

- Indicador de "escribiendo..." cuando el bot procesa
- Scroll automático a último mensaje
- Timestamps relativos ("hace 2 min")
- Soporte para markdown en respuestas
- Estado de conexión visible (online/offline/reconectando)
- Persistencia de historial por sesión
- Touch targets mínimo 44x44px
```

**Nota:** No hay archivo `seo.md` en este proyecto. Claude no recibirá ninguna instrucción de SEO.

### 3.4 Subagentes especializados

Los subagentes son como "especialistas" que Claude puede invocar. Corren en su propio contexto aislado, así no contaminan tu ventana principal.

**`.claude/agents/security-reviewer.md`**:

```markdown
---
name: security-reviewer
description: Revisa código buscando vulnerabilidades de seguridad
tools: Read, Grep, Glob, Bash
model: opus
---

Eres un ingeniero de seguridad senior. Revisa el código buscando:
- Inyección SQL, XSS, command injection
- Fallos de autenticación y autorización
- Secretos o credenciales en el código
- Manejo inseguro de datos
- OWASP Top 10

Proporciona referencias específicas a líneas y correcciones sugeridas.
```

Para usarlo:

```
> Usa un subagente para revisar src/lib/auth.ts buscando
> vulnerabilidades de seguridad
```

---

## Paso 4: Skills Personalizados (Slash Commands)

Los skills son comandos reutilizables que invocas con `/nombre`. Se guardan en `.claude/skills/` (nivel proyecto) o `~/.claude/skills/` (global).

### Skill global: Auditoría SEO (para invocar bajo demanda)

**`~/.claude/skills/seo-audit/SKILL.md`**:

```markdown
---
name: seo-audit
description: Ejecuta auditoría SEO completa del proyecto actual
disable-model-invocation: true
---

Realiza una auditoría SEO completa del proyecto:

1. Escanear todas las páginas en src/pages/
2. Verificar que cada página tenga:
   - <title> único (50-60 chars)
   - meta description (150-160 chars)
   - Un solo <h1>
   - Jerarquía correcta de headings
   - Open Graph tags completos
   - Canonical URL
3. Verificar existencia de sitemap.xml y robots.txt
4. Buscar imágenes sin atributo alt
5. Buscar enlaces rotos internos
6. Verificar que lang está definido en <html>

Generar reporte con:
- ✅ Lo que está correcto
- ⚠️ Advertencias
- ❌ Errores críticos
- Recomendaciones priorizadas
```

Uso dentro de Claude Code:

```
/seo-audit
```

### Skill global: Pre-deploy checklist

**`~/.claude/skills/pre-deploy/SKILL.md`**:

```markdown
---
name: pre-deploy
description: Checklist de verificación antes de deploy
disable-model-invocation: true
---

Ejecuta verificación pre-deploy:

1. Ejecutar npm run build — debe completar sin errores
2. Ejecutar npx jest --coverage — coverage > 80%
3. Ejecutar npx eslint . — sin errores
4. Ejecutar npx tsc --noEmit — sin errores de tipos
5. Verificar que no hay console.log en código de producción
6. Verificar que .env.example existe y documenta todas las variables
7. Verificar que no hay secretos hardcodeados (grep por patterns comunes)
8. Si existe Dockerfile, verificar que el build de Docker funciona

Reportar resultado de cada paso con ✅ o ❌
```

---

## Paso 5: Spec-Driven Development (SDD)

Este es el enfoque que preguntabas. La idea central es: **primero especificar, luego implementar**. Hay herramientas de la comunidad que automatizan esto, las dos más populares:

### Opción A: Usando `cc-sdd` (recomendado para empezar)

```bash
cd ~/projects/mi-proyecto
npx cc-sdd@latest --claude --lang es
```

Esto instala skills de SDD en tu proyecto. Luego dentro de Claude Code:

```
/kiro-discovery     # Define qué vas a construir
/kiro-requirements  # Genera especificación de requisitos
/kiro-design        # Diseño técnico
/kiro-tasks         # Desglose en tareas
/kiro-impl          # Implementación autónoma tarea por tarea
```

### Opción B: Usando `claude-code-spec-workflow`

```bash
cd ~/projects/mi-proyecto
npx @pimzino/claude-code-spec-workflow
claude
```

```
/spec-create user-dashboard "Panel de gestión de usuarios"
/spec-requirements
/spec-design
/spec-tasks
/spec-execute
```

### Opción C: Manual (sin herramientas externas)

Crea tu propio skill para specs:

**`.claude/skills/spec/SKILL.md`**:

```markdown
---
name: spec
description: Crea especificación técnica antes de implementar
disable-model-invocation: true
---

Crea una especificación para: $ARGUMENTS

Genera un archivo docs/specs/[nombre].md con:

## 1. Objetivo
Qué problema resuelve y para quién

## 2. Requisitos Funcionales
Lista numerada de RF

## 3. Requisitos No Funcionales
- Performance esperada
- Seguridad requerida
- Accesibilidad requerida

## 4. Arquitectura
- Componentes involucrados
- Flujo de datos
- Integraciones

## 5. Plan de Implementación
Tareas ordenadas con dependencias

## 6. Criterios de Aceptación
Lista de verificación para considerar completado

## 7. Tests Requeridos
Casos de prueba específicos

NO implementes nada. Solo genera la especificación y espera aprobación.
```

Uso:

```
/spec formulario de contacto con validación y envío por Nodemailer
```

Claude genera la spec, tú la revisas, y luego:

```
> La spec está aprobada. Implementa siguiendo el plan.
> Después de cada tarea, ejecuta los tests.
```

---

## Resumen Visual: Qué va dónde

```
┌─────────────────────────────────────────────────────┐
│                 ~/.claude/CLAUDE.md                  │
│         (Global: stack, estilo, seguridad base,     │
│          accesibilidad base, testing)                │
│                 ~120 líneas máximo                   │
└───────────────────────┬─────────────────────────────┘
                        │ aplica a todo
        ┌───────────────┼───────────────┐
        ▼               ▼               ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│ Landing Page │ │   Chatbot    │ │  Dashboard   │
│              │ │   Intranet   │ │              │
│ CLAUDE.md    │ │ CLAUDE.md    │ │ CLAUDE.md    │
│ (proyecto)   │ │ (proyecto)   │ │ (proyecto)   │
│              │ │              │ │              │
│ rules/       │ │ rules/       │ │ rules/       │
│ ├─ seo.md ✓  │ │ ├─ auth.md   │ │ ├─ auth.md   │
│ ├─ perf.md   │ │ ├─ chat-ux.md│ │ ├─ dataviz.md│
│ └─ forms.md  │ │ └─ logging.md│ │ └─ perf.md   │
│              │ │              │ │              │
│ NO auth.md   │ │ NO seo.md    │ │ NO seo.md    │
└──────────────┘ └──────────────┘ └──────────────┘
        │               │               │
        └───────────────┼───────────────┘
                        ▼
              ~/.claude/skills/
              (Skills globales bajo demanda)
              ├─ seo-audit/     → /seo-audit
              ├─ pre-deploy/    → /pre-deploy
              └─ spec/          → /spec
```

---

## Tips Importantes de la Documentación Oficial

1. **CLAUDE.md debe ser corto.** Si es muy largo, Claude ignora partes uniformemente — no solo las del final, sino todas por igual.

2. **Si Claude ya lo hace bien sin la instrucción, elimínala.** No desperdicies presupuesto de instrucciones.

3. **Usa Plan Mode** (Shift+Tab) para explorar antes de implementar. Para cambios pequeños y claros, ve directo.

4. **Siempre da una forma de verificar.** Tests, comandos de build, screenshots. Sin verificación, no puedes confiar en el resultado.

5. **Contexto se llena rápido.** Sesiones largas degradan calidad. Para tareas grandes, usa subagentes que corren en su propio contexto aislado.

6. **Las rules con `when_to_use`** solo se cargan cuando Claude trabaja en archivos relevantes, ahorrando presupuesto de instrucciones.

7. **`/compact`** comprime la conversación cuando el contexto se llena. Úsalo antes de que Claude empiece a "olvidar".

8. **Plugins del marketplace:** Ejecuta `/plugin` dentro de Claude Code para explorar plugins de la comunidad que agregan capacidades sin configuración manual.
