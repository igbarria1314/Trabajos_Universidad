# MasterPlace

Plataforma web que **conecta clientes con maestros de oficios** (gasfíter, electricista, etc.), con foco en la confianza: identidad verificada, reseñas ligadas a trabajos reales y reputación calculada de forma estadística.

Proyecto de equipo desarrollado para el ramo **Proyecto Informático** ([Tu carrera] · [Tu universidad]).

## Funcionalidades

- **Registro de clientes y maestros**, con validación de RUT.
- **Verificación de identidad** de los maestros mediante foto de la cédula, revisada por un administrador. La imagen se elimina una vez aprobada la revisión.
- **Búsqueda de maestros** por oficio y comuna, con vista de lista y de mapa (cálculo de distancias).
- **Solicitudes de servicio** y **chat en tiempo real** entre cliente y maestro.
- **Reseñas** que solo pueden dejar quienes realmente solicitaron el servicio.
- **Reputación** de cada maestro calculada con promedio bayesiano, para que pocas reseñas no distorsionen el puntaje.
- **Denuncias de reseñas** y panel de **moderación** para administradores.
- **Sellos de confianza** visibles en el perfil público.

## Tecnologías

| Área | Herramientas |
|---|---|
| Frontend | React, TypeScript, Vite |
| Backend | Supabase (PostgreSQL, Auth, Realtime, Row Level Security, Edge Functions) |
| Pruebas | Vitest (unitarias), Playwright (extremo a extremo) |
| Calidad y despliegue | ESLint, GitHub Actions (CI), Dependabot, Vercel |

## Estructura del proyecto

```
.
├── src/
│   ├── components/   # Componentes compartidos
│   ├── features/     # Módulos: búsqueda, cuentas, contacto, reseñas,
│   │                 #          denuncias, solicitudes, admin, maestros
│   └── lib/          # Lógica pura y testeada: RUT, reputación,
│                     #   distancias, moderación, validaciones
├── supabase/
│   ├── migrations/   # Esquema, políticas RLS y funciones SQL
│   ├── functions/    # Edge Function para purgar archivos
│   └── seed*.sql     # Datos de ejemplo
├── e2e/              # Pruebas Playwright (incluye pruebas de abuso)
├── docs/             # Documentación del proyecto
└── .github/          # CI y plantillas
```

## Cómo ejecutarlo

Requisitos: Node.js 18 o superior y la [CLI de Supabase](https://supabase.com/docs/guides/cli) para el entorno local.

```bash
# Instalar dependencias
npm install

# Levantar Supabase local (ver supabase/README.md)
npx supabase start

# Configurar variables de entorno con las credenciales de Supabase (.env)

# Iniciar la aplicación
npm run dev
```

## Pruebas

```bash
npm test             # Pruebas unitarias (Vitest)
npx playwright test  # Pruebas extremo a extremo
```

Además de los flujos normales (búsqueda, registro, solicitudes y reseñas), las pruebas E2E cubren casos de **seguridad y abuso**: privacidad de cédulas y conversaciones, acceso indebido a rutas de administración, RUT duplicado, validación de archivos y texto seguro.

## Documentación

Todo el proceso de ingeniería está documentado en [`docs/`](./docs):

- **Requisitos y planes:** `requisitos.md`, `PLAN_E3.md`, `PLAN_FINAL.md`
- **Decisiones de arquitectura:** [ADR-001](./docs/decisiones/ADR-001-arquitectura-alt2.md)
- **Fundamentos matemáticos:** cálculo de distancias y promedio bayesiano (`docs/ciencias/`)
- **Gestión:** riesgos, costos, replanificación y bitácora de iteraciones (`docs/gestion/`)
- **Pruebas y validación con usuarios:** `docs/pruebas/` y `docs/validacion/`
- **Actas de reunión** y forma de trabajo del equipo (`docs/actas/`, `docs/equipo/`)

Para colaborar, revisa [CONTRIBUTING.md](./CONTRIBUTING.md).

## Equipo

[Nombres de los integrantes, con enlace a su perfil si lo desean]

## Licencia

Proyecto académico. Consulta el archivo `LICENSE` del repositorio.
