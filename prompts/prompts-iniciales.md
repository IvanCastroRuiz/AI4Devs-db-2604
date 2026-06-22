# Prompts iniciales - Modelo LTI

## Prompt inicial usado

Diseñar en Prisma un modelo de datos normalizado para un flujo completo de reclutamiento (LTI) con compañías, empleados, posiciones, flujos de entrevista, pasos, tipos de entrevista, candidatos, aplicaciones y entrevistas, usando PostgreSQL y convenciones consistentes `PascalCase` en modelos y `camelCase` en campos Prisma, con `@@map` y `@map` para nombres SQL en `snake_case`.

## Decisiones de diseño tomadas

1. Mantener los modelos existentes (`Candidate`, `Education`, `WorkExperience`, `Resume`) sin borrarlos ni reescribir su lógica.
2. Agregar al `Candidate` la relación `applications: Application[]` para enlazar postulaciones.
3. `InterviewFlow` se modela como entidad reutilizable por múltiples `Position` (relación N:1), aunque el ERD original la muestra como 1:1. Esta decisión evita duplicación de flujo y permite estandarizar entrevistas por rol o plantilla.
4. Se usan `enum` para estados y tipos (`PositionStatus`, `EmploymentType`, `ApplicationStatus`, `InterviewResult`) para evitar valores libres.
5. `salaryMin` y `salaryMax` se modelan como `Decimal` con precisión `12,2`.
6. `applicationDate` con `@default(now())`.
7. `isActive` e `isVisible` con default `true`.
8. Email de `Employee` único por compañía (`@@unique([companyId, email])`) para permitir el mismo correo en empresas distintas si aplica.
9. Restricciones de unicidad para evitar duplicados:
   - una misma aplicación por candidato y posición
   - orden duplicado de paso dentro del mismo flujo
   - entrevista repetida para la misma aplicación y paso

## Mejoras aplicadas sobre el ERD base

- Normalización de catálogos (`InterviewType`) para reutilizar tipos de entrevista.
- Separación clara entre `Position` y `InterviewFlow` para reutilización.
- Índices en todas las columnas FK.
- Estado de entidades por enums en lugar de cadenas libres.
- Restricciones únicas y defaults para reglas de negocio.
- Claves foráneas reales con integridad referencial.
- Restricción SQL de rango para `Interview.score` (0..100) con `CHECK` en la migración.

## Índices agregados

- `employees(company_id)`
- `employees(email)`
- `positions(company_id)`
- `positions(interview_flow_id)`
- `positions(status)`
- `positions(is_visible)`
- `interview_steps(interview_flow_id)`
- `interview_steps(interview_type_id)`
- `applications(position_id)`
- `applications(candidate_id)`
- `applications(status)`
- `interviews(application_id)`
- `interviews(interview_step_id)`
- `interviews(employee_id)`
- `interviews(interview_date)`

## Restricciones únicas agregadas

- `Company.name`
- `Employee(company_id, email)`
- `InterviewStep(interview_flow_id, order_index)`
- `InterviewType.name`
- `Application(position_id, candidate_id)`
- `Interview(application_id, interview_step_id)`

## Decisiones de normalización

- `InterviewFlow` y `InterviewStep` son estructuras reutilizables y no están embebidas.
- `InterviewType` funciona como tabla catálogo para controlar la taxonomía de entrevistas.
- `Application` conecta `Position` con `Candidate` (tabla intermedia de muchos a muchos con atributos).
- `Interview` conecta `Application` con `InterviewStep` y `Employee` para registrar cada instancia de entrevista.

## Comandos de Prisma sugeridos (validación)

- `cd backend`
- `npx prisma format`
- `npx prisma validate`
- `npx prisma migrate dev --name lti_data_model`

(Usar `pnpm` en caso de estar configurado el proyecto con pnpm).

## Supuestos razonables

- `application_deadline`, `application_date`, `interview_date` usan `DateTime` de Prisma/PG (`TIMESTAMP(3)` en SQL).
- No se añadieron `createdAt` ni `updatedAt` al nuevo modelo porque el proyecto base no los usa de forma consistente.
- `Employee.email` puede repetirse entre compañías; se evita duplicado solo dentro de cada compañía.
- `score` puede ser nulo.
- No se modifican campos de frontend ni endpoints.
