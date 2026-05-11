# Reglas de Arquitectura

## Stack Principal
- Framework: Astro 5/6 o Next.js
- Styling: Tailwind CSS
- Lenguaje: TypeScript
- Backend: Node.js + Express
- Base de datos: PostgreSQL

## Estructura de Proyecto
- Separación clara entre frontend/backend
- Componentes atómicos (Atomic Design)
- Arquitectura limpia (Clean Architecture)
- Patrones: Repository, Service Layer, DTOs

## Seguridad
- Seguir OWASP Top 10
- Validación de entrada/salida
- Sanitización de datos
- Rate limiting
- CORS configurado correctamente
- Headers de seguridad (Helmet.js)