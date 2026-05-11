## Estructura Base de Carpetas
 ```bash
~/claude-code/
├── .claude/
│   ├── skills/           # Skills personalizados
│   ├── rules/            # Reglas globales del proyecto
│   └── workflows/        # Workflows automatizados
├── templates/            # Templates de arquitectura
│   ├── landing-page/
│   ├── ecommerce/
│   ├── dashboard/
│   ├── intranet/
│   └── ticket-system/
├── shared/               # Recursos compartidos
│   ├── components/       # Componentes reutilizables
│   ├── configs/          # Configuraciones base
│   └── utils/            # Utilidades
└── projects/             # Proyectos activos
    └── [nombre-proyecto]/
 ```




## Spec-Driven Development (In the Loop)
Crear especificaciones antes de código:

##### 1.- Crear Spec Document
 ```markdown
 #[Feature Name] Specification

## Objetivo
Descripción clara del objetivo

## Requisitos Funcionales
- RF1: ...
- RF2: ...

## Requisitos No Funcionales
- Performance: < 2s load time
- Seguridad: OWASP compliant
- Accesibilidad: WCAG 2.1 AA
- SEO: Score > 85

## Arquitectura
[Diagrama o descripción]

## Tests
- Casos de prueba unitarios
- Casos de integración
- Casos E2E

## Criterios de Aceptación
- [ ] Criterio 1
- [ ] Criterio 2
```

##### 2.- Loop de Desarrollo
```bash
Spec → Implementación → Tests → Review → Refactor → Deploy
  ↑                                                      |
  └──────────────────────────────────────────────────────┘
```


### Comandos Esenciales de Claude Code
```markdown
# Iniciar proyecto con skill
claude code --skill new-project --input "tipo=landing-page,nombre=mi-landing"

# Ejecutar workflow
claude code --workflow pre-deployment

# Usar skill de terceros (ejemplo)
claude code --skill @community/react-optimizer

# Testing con debugging
claude code --debug --test

# Análisis de seguridad
claude code --skill security-audit --target ./src

# Optimización SEO
claude code --skill seo-optimizer --url localhost:3000
```

### Integración con Herramientas
#### 1.- Docker Setup para Desarrollo:
```yaml
# docker-compose.dev.yml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "3000:3000"
    volumes:
      - .:/app
    environment:
      - NODE_ENV=development
  
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: mydb
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
    ports:
      - "5432:5432"
  
  sonarqube:
    image: sonarqube:latest
    ports:
      - "9000:9000"
```

#### 2.- Sugerencias para testing:
```javascript
// tests/setup.ts
import '@testing-library/jest-dom';

// Mock de APIs
global.fetch = jest.fn();

// Helpers de accesibilidad
import { axe } from 'jest-axe';
```


#### 3.- Sugerencias para seguridad:
```javascript
// middleware/security.ts
import helmet from 'helmet';
import rateLimit from 'express-rate-limit';

export const securityMiddleware = [
  helmet(),
  rateLimit({
    windowMs: 15 * 60 * 1000,
    max: 100
  })
];
```


