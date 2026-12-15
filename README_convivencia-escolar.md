# Sistema de Convivencia Escolar

Aplicación web para **registrar, dar seguimiento y analizar incidentes de convivencia escolar** en un establecimiento educacional. Desarrollada para el ramo **Ingeniería de Software 2** ([Tu carrera] · [Tu universidad]).

## Funcionalidades

- Autenticación y control de acceso por **roles y permisos**, con pantalla de administración de roles.
- **Registro y gestión de incidentes** asociados a alumnos.
- **Seguimiento de casos** y detección de **reincidencia**.
- Consulta de datos institucionales (cursos, alumnos) y ficha por alumno.
- **Reportes y estadísticas**: dashboard, resumen mensual y ranking.
- **Notificaciones por correo** electrónico.
- **Auditoría y trazabilidad** de las acciones del sistema.

## Arquitectura

Monorepo con dos aplicaciones:

| App | Descripción | Tecnologías |
|---|---|---|
| `apps/api` | API REST con controladores, rutas, middleware de autorización y servicios de dominio. | Node.js, Supabase (PostgreSQL) |
| `apps/web` | Interfaz web con vistas de login, incidencias, seguimiento, reportes y administración. | Next.js, React, TypeScript, Jest |

Los diagramas de arquitectura siguen el modelo C4:

![Contexto del sistema (C1)](./Documentacion%20del%20proyecto/C1-SystemContext-dark.png)
![Contenedores (C2)](./Documentacion%20del%20proyecto/C2-ContainerDiagram-dark.png)
![Componentes del backend (C3)](./Documentacion%20del%20proyecto/C3-BackendComponents-dark.png)

## Estructura del proyecto

```
.
├── apps/
│   ├── api/
│   │   └── src/
│   │       ├── controllers/   # Lógica de cada endpoint
│   │       ├── routes/        # Definición de rutas
│   │       ├── middleware/    # Autorización
│   │       ├── services/      # Correo y notificaciones
│   │       ├── lib/           # Servicios de dominio y persistencia
│   │       ├── db/            # Esquema SQL
│   │       └── test/          # Pruebas automáticas
│   └── web/
│       └── src/
│           ├── app/           # Páginas (Next.js)
│           ├── components/    # Componentes reutilizables
│           ├── hooks/
│           └── lib/           # Cliente de API y permisos
└── Documentacion del proyecto/  # Diagramas y requisitos
```

## Cómo ejecutarlo

Requisitos: Node.js 18 o superior y un proyecto de [Supabase](https://supabase.com).

```bash
# 1. Instalar dependencias
npm install

# 2. Configurar variables de entorno (credenciales de Supabase y de correo)
#    Crea un archivo .env en apps/api y otro en apps/web

# 3. Levantar la API y la web (ver scripts en cada package.json)
```

Para cargar datos de demostración en la API: `apps/api/src/seed-demo.js`.

## Pruebas

La API incluye pruebas automáticas para incidentes, reportes, autorización, roles y permisos, y datos institucionales. La web incluye pruebas de la lógica de permisos.

## Documentación

- [Requisitos funcionales](./Documentacion%20del%20proyecto/requisitos_funcionales.md)
- [Diagrama de casos de uso](./Documentacion%20del%20proyecto/Casos_de_uso_SCE.png)

## Equipo

[Nombres de los integrantes, si corresponde]

## Licencia

Proyecto académico. Consulta el archivo `LICENSE` del repositorio.
