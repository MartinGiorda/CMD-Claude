# SPEC.md — Sistema de Gestión Club Atlético Unión (CAU)

## 0. Metadatos del documento
- **Proyecto:** Sistema de Gestión CAU
- **Propósito:** Reemplazo del sistema legado de gestión del club (perfiles, usuarios y permisos como núcleo inicial)
- **Audiencia:** Asistente de programación (Cursor / Claude Code) actuando como ejecutor técnico
- **Stack:** C# / .NET / Entity Framework Core / PostgreSQL (Supabase)

---

## 1. Visión general del proyecto y casos de uso

### 1.1 Contexto
El Club Atlético Unión (CAU) opera actualmente sobre un sistema antiguo de gestión que resulta difícil de mantener y escalar. Este proyecto reemplaza ese sistema comenzando por el núcleo transversal que todos los demás módulos dependerán: **gestión de usuarios, perfiles (socios, empleados, administradores, etc.) y permisos (roles y control de acceso)**.

### 1.2 Objetivos
- Centralizar la identidad de todas las personas que interactúan con el club (socios, empleados, profesores, administradores).
- Implementar un sistema de roles y permisos granular (RBAC) que sirva de base para módulos futuros (cobranzas, actividades, canchas, etc.).
- Exponer una API REST documentada y versionada para ser consumida por un frontend (web/mobile) a definir.
- Sentar una arquitectura limpia y mantenible que facilite la incorporación de nuevos módulos sin reescribir el core.

### 1.3 Actores del sistema
| Actor | Descripción |
|---|---|
| **Socio** | Persona asociada al club, con perfil y cuota. Acceso limitado a su propia información. |
| **Empleado/Staff** | Personal administrativo con permisos operativos (carga de datos, atención al socio). |
| **Administrador** | Control total: gestión de usuarios, roles y configuración del sistema. |
| **Superadmin (opcional)** | Gestión de administradores y configuración global (multi-sede a futuro). |

### 1.4 Casos de uso principales (MVP)
1. **CU-01** — Un administrador crea un nuevo usuario y le asigna un perfil/rol.
2. **CU-02** — Un usuario se autentica en el sistema (login) y recibe un token de sesión.
3. **CU-03** — Un administrador edita los datos de un socio (perfil).
4. **CU-04** — Un administrador asigna/revoca permisos a un rol.
5. **CU-05** — Un usuario autenticado consulta y edita su propio perfil.
6. **CU-06** — Un administrador da de baja (soft delete) a un usuario.
7. **CU-07** — El sistema restringe el acceso a endpoints según el rol/permiso del usuario autenticado.
8. **CU-08** — Un administrador lista y filtra usuarios (por rol, estado, nombre).

### 1.5 Fuera de alcance (por ahora)
- Módulo de cobranzas/cuotas.
- Reserva de canchas/actividades.
- Notificaciones push/email.
- Frontend (este documento es solo backend/API).

---

## 2. Stack tecnológico y arquitectura

### 2.1 Stack
| Capa | Tecnología |
|---|---|
| Lenguaje | C# (.NET 8 LTS) |
| Framework Web | ASP.NET Core Web API |
| ORM | Entity Framework Core 8 |
| Base de datos | PostgreSQL (hosteado en Supabase) |
| Autenticación | ASP.NET Core Identity + JWT Bearer |
| Documentación API | Swagger / OpenAPI (Swashbuckle) |
| Validación | FluentValidation |
| Mapeo de objetos | AutoMapper (o mapeo manual si el equipo lo prefiere) |
| Testing | xUnit + Moq |
| Control de versiones | Git / GitHub (ramas por desarrollador) |

### 2.2 Arquitectura propuesta
Arquitectura en capas (**Layered / Clean Architecture simplificada**), pensada para un equipo de 5 personas que ya trabaja con clases asignadas por desarrollador:

```
┌─────────────────────────┐
│   CAU.Api (Presentación)│  Controllers, Middlewares, Program.cs
├─────────────────────────┤
│   CAU.Application       │  Services, DTOs, Interfaces, Validators
├─────────────────────────┤
│   CAU.Domain             │  Entidades, Enums, Reglas de negocio puras
├─────────────────────────┤
│   CAU.Infrastructure     │  DbContext, Repositorios, EF Migrations, Supabase
└─────────────────────────┘
```

**Principios:**
- El **Domain** no depende de ninguna otra capa (POCOs puros, sin atributos de EF si es posible).
- La **Application** orquesta casos de uso y depende de interfaces (no de implementaciones concretas).
- La **Infrastructure** implementa esas interfaces (repositorios, DbContext).
- La **Api** solo expone endpoints y delega en la Application.
- Inyección de dependencias nativa de .NET (`IServiceCollection`).

### 2.3 Autenticación y autorización
- **Autenticación:** JWT (JSON Web Token) emitido tras login válido.
- **Autorización:** Basada en roles y permisos (RBAC), usando `[Authorize(Roles = "...")]` y/o políticas custom (`[Authorize(Policy = "...")]`) para permisos granulares.
- **Passwords:** Hasheados con BCrypt o el hasher de ASP.NET Core Identity.

---

## 3. Estructura de carpetas propuesta

```
CAU/
├── src/
│   ├── CAU.Api/
│   │   ├── Controllers/
│   │   │   ├── AuthController.cs
│   │   │   ├── UsersController.cs
│   │   │   ├── RolesController.cs
│   │   │   └── ProfilesController.cs
│   │   ├── Middlewares/
│   │   │   └── ExceptionHandlingMiddleware.cs
│   │   ├── Program.cs
│   │   ├── appsettings.json
│   │   └── appsettings.Development.json
│   │
│   ├── CAU.Application/
│   │   ├── DTOs/
│   │   │   ├── Auth/
│   │   │   ├── Users/
│   │   │   └── Roles/
│   │   ├── Interfaces/
│   │   │   ├── IUserService.cs
│   │   │   ├── IRoleService.cs
│   │   │   └── IAuthService.cs
│   │   ├── Services/
│   │   │   ├── UserService.cs
│   │   │   ├── RoleService.cs
│   │   │   └── AuthService.cs
│   │   ├── Validators/
│   │   └── Mappings/
│   │
│   ├── CAU.Domain/
│   │   ├── Entities/
│   │   │   ├── User.cs
│   │   │   ├── Profile.cs
│   │   │   ├── Role.cs
│   │   │   └── Permission.cs
│   │   ├── Enums/
│   │   │   └── UserStatus.cs
│   │   └── Common/
│   │       └── BaseEntity.cs
│   │
│   └── CAU.Infrastructure/
│       ├── Persistence/
│       │   ├── CauDbContext.cs
│       │   ├── Configurations/
│       │   │   ├── UserConfiguration.cs
│       │   │   ├── RoleConfiguration.cs
│       │   │   └── PermissionConfiguration.cs
│       │   └── Migrations/
│       ├── Repositories/
│       │   ├── UserRepository.cs
│       │   └── RoleRepository.cs
│       └── Auth/
│           └── JwtTokenGenerator.cs
│
├── tests/
│   ├── CAU.UnitTests/
│   └── CAU.IntegrationTests/
│
├── docs/
│   └── SPEC.md
│
├── .gitignore
├── CAU.sln
└── README.md
```

---

## 4. Modelos de datos (Esquema de base de datos)

### 4.1 Diagrama entidad-relación (conceptual)

```
User ──1:1── Profile
User ──N:M── Role (a través de UserRole)
Role ──N:M── Permission (a través de RolePermission)
```

### 4.2 Tablas

#### `users`
| Campo | Tipo | Notas |
|---|---|---|
| id | uuid (PK) | default `gen_random_uuid()` |
| email | varchar(255) | unique, not null |
| password_hash | varchar(255) | not null |
| status | varchar(20) | Active / Inactive / Suspended |
| created_at | timestamptz | default now() |
| updated_at | timestamptz | nullable |
| deleted_at | timestamptz | nullable (soft delete) |

#### `profiles`
| Campo | Tipo | Notas |
|---|---|---|
| id | uuid (PK) | |
| user_id | uuid (FK → users.id) | unique |
| first_name | varchar(100) | not null |
| last_name | varchar(100) | not null |
| dni | varchar(20) | unique, nullable |
| phone | varchar(30) | nullable |
| birth_date | date | nullable |
| address | varchar(255) | nullable |
| created_at | timestamptz | default now() |
| updated_at | timestamptz | nullable |

#### `roles`
| Campo | Tipo | Notas |
|---|---|---|
| id | uuid (PK) | |
| name | varchar(50) | unique (ej: "Socio", "Empleado", "Administrador") |
| description | varchar(255) | nullable |

#### `permissions`
| Campo | Tipo | Notas |
|---|---|---|
| id | uuid (PK) | |
| code | varchar(100) | unique (ej: `users.create`, `users.delete`) |
| description | varchar(255) | nullable |

#### `user_roles` (tabla puente)
| Campo | Tipo | Notas |
|---|---|---|
| user_id | uuid (FK → users.id) | |
| role_id | uuid (FK → roles.id) | |
| | | PK compuesta (user_id, role_id) |

#### `role_permissions` (tabla puente)
| Campo | Tipo | Notas |
|---|---|---|
| role_id | uuid (FK → roles.id) | |
| permission_id | uuid (FK → permissions.id) | |
| | | PK compuesta (role_id, permission_id) |

### 4.3 Notas de implementación
- Usar `Guid` en C# mapeado a `uuid` de PostgreSQL.
- Configurar todas las relaciones vía Fluent API (`IEntityTypeConfiguration<T>`), no Data Annotations, para mantener el Domain limpio.
- Habilitar soft delete con un filtro global de EF Core (`HasQueryFilter`) sobre `deleted_at`.
- Los índices únicos (`email`, `dni`, `code` de permission) deben definirse explícitamente en las configuraciones.

---

## 5. Endpoints principales de la API

### 5.1 Auth
| Método | Ruta | Descripción | Auth requerida |
|---|---|---|---|
| POST | `/api/auth/login` | Autentica y devuelve JWT | No |
| POST | `/api/auth/refresh` | Renueva el token | No (usa refresh token) |
| POST | `/api/auth/logout` | Invalida sesión/token | Sí |

### 5.2 Users
| Método | Ruta | Descripción | Auth requerida |
|---|---|---|---|
| GET | `/api/users` | Lista usuarios (paginado, filtros por rol/estado/nombre) | Admin |
| GET | `/api/users/{id}` | Detalle de un usuario | Admin / Propio |
| POST | `/api/users` | Crea usuario nuevo | Admin |
| PUT | `/api/users/{id}` | Actualiza usuario | Admin / Propio (campos limitados) |
| DELETE | `/api/users/{id}` | Baja (soft delete) | Admin |
| GET | `/api/users/me` | Perfil del usuario autenticado | Sí |

### 5.3 Profiles
| Método | Ruta | Descripción | Auth requerida |
|---|---|---|---|
| GET | `/api/profiles/{userId}` | Obtiene perfil de un usuario | Admin / Propio |
| PUT | `/api/profiles/{userId}` | Actualiza datos de perfil | Admin / Propio |

### 5.4 Roles
| Método | Ruta | Descripción | Auth requerida |
|---|---|---|---|
| GET | `/api/roles` | Lista roles disponibles | Admin |
| POST | `/api/roles` | Crea un rol | Admin |
| PUT | `/api/roles/{id}` | Edita un rol | Admin |
| DELETE | `/api/roles/{id}` | Elimina un rol | Admin |
| POST | `/api/roles/{id}/permissions` | Asigna permisos a un rol | Admin |
| DELETE | `/api/roles/{id}/permissions/{permissionId}` | Revoca permiso de un rol | Admin |
| POST | `/api/users/{id}/roles` | Asigna un rol a un usuario | Admin |
| DELETE | `/api/users/{id}/roles/{roleId}` | Revoca rol de un usuario | Admin |

### 5.5 Permissions
| Método | Ruta | Descripción | Auth requerida |
|---|---|---|---|
| GET | `/api/permissions` | Lista todos los permisos del sistema | Admin |

### 5.6 Convenciones
- Respuestas de error estandarizadas (`ProblemDetails` de ASP.NET Core).
- Paginación vía query params: `?page=1&pageSize=20`.
- Todas las rutas versionadas bajo `/api/` (evaluar `/api/v1/` si se prevé evolución de contrato).

---

## 6. Plan de desarrollo (Fases)

### Fase 0 — Setup del proyecto
- [ ] Crear solución .NET (`CAU.sln`) con los 4 proyectos de la arquitectura (Api, Application, Domain, Infrastructure)
- [ ] Configurar referencias entre proyectos según las dependencias de capas
- [ ] Instalar paquetes NuGet base (EF Core, Npgsql, Identity, JWT, Swashbuckle, FluentValidation)
- [ ] Configurar conexión a Supabase (connection string en `appsettings.Development.json` + variables de entorno/secrets)
- [ ] Configurar Swagger básico y verificar que la API levanta

### Fase 1 — Modelo de dominio y base de datos
- [ ] Crear entidades del Domain (`User`, `Profile`, `Role`, `Permission`)
- [ ] Crear `CauDbContext` con `DbSet` correspondientes
- [ ] Crear configuraciones Fluent API (`IEntityTypeConfiguration`) para cada entidad
- [ ] Generar la migración inicial de EF Core
- [ ] Aplicar la migración contra la base de Supabase y verificar tablas creadas
- [ ] Crear seed inicial de roles y permisos base (Admin, Empleado, Socio)

### Fase 2 — Autenticación
- [ ] Implementar hasheo de contraseñas
- [ ] Implementar `AuthService` (login, generación de JWT)
- [ ] Implementar `JwtTokenGenerator` en Infrastructure
- [ ] Configurar middleware de autenticación JWT en `Program.cs`
- [ ] Implementar `AuthController` (login, refresh, logout)
- [ ] Probar login end-to-end con Swagger

### Fase 3 — Gestión de usuarios y perfiles
- [ ] Implementar `IUserRepository` / `UserRepository`
- [ ] Implementar `UserService` (CRUD + soft delete)
- [ ] Implementar DTOs y Validators de Users
- [ ] Implementar `UsersController` con todos los endpoints de la sección 5.2
- [ ] Implementar `ProfilesController` y su servicio asociado
- [ ] Escribir tests unitarios de `UserService`

### Fase 4 — Roles y permisos (RBAC)
- [ ] Implementar `RoleService` y `RolesController`
- [ ] Implementar asignación/revocación de permisos a roles
- [ ] Implementar asignación/revocación de roles a usuarios
- [ ] Implementar política de autorización custom basada en permisos (no solo roles)
- [ ] Proteger endpoints existentes con `[Authorize]` según corresponda
- [ ] Escribir tests de autorización (acceso denegado/permitido según rol)

### Fase 5 — Calidad, documentación y despliegue
- [ ] Middleware global de manejo de excepciones (`ExceptionHandlingMiddleware`)
- [ ] Completar documentación Swagger (ejemplos, descripciones, tags)
- [ ] Revisar y completar tests de integración
- [ ] Configurar CORS para el futuro frontend
- [ ] Documentar variables de entorno necesarias en `README.md`
- [ ] Preparar pipeline de CI básico (build + tests en cada PR)
- [ ] Definir estrategia de despliegue (Docker / hosting a elegir)

---

## 7. Notas finales para el asistente de programación
- Respetar estrictamente la separación de capas: el Domain no debe tener referencias a EF Core ni a ASP.NET Core.
- Cada clase de dominio debe ser desarrollada teniendo en cuenta que el equipo trabaja con ramas por desarrollador — evitar archivos "god class" que generen conflictos de merge innecesarios.
- Priorizar consistencia con el diagrama de clases y los mockups de Figma ya definidos por el equipo (solicitar esos artefactos si hace falta contrastarlos).
- Ante ambigüedad en un requerimiento, preferir la opción más simple que no comprometa la extensibilidad futura del sistema (nuevos módulos del club).