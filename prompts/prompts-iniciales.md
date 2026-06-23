# Prompts iniciales - Modelo LTI

## Prompt inicial usado

Disenar en Prisma un modelo de datos normalizado para un flujo completo de reclutamiento (LTI) con companias, empleados, posiciones, flujos de entrevista, pasos, tipos de entrevista, candidatos, aplicaciones y entrevistas, usando PostgreSQL y convenciones consistentes PascalCase en modelos y camelCase en campos Prisma, con @@map y @map para nombres SQL en snake_case.

## ERD del ejercicio

```mermaid
erDiagram
  COMPANY ||--o{ EMPLOYEE : employs
  COMPANY ||--o{ POSITION : offers
  POSITION }o--|| INTERVIEW_FLOW : assigns
  INTERVIEW_FLOW ||--o{ INTERVIEW_STEP : contains
  INTERVIEW_STEP }o--|| INTERVIEW_TYPE : uses
  POSITION ||--o{ APPLICATION : receives
  CANDIDATE ||--o{ APPLICATION : submits
  APPLICATION ||--o{ INTERVIEW : has
  INTERVIEW_STEP ||--o{ INTERVIEW : consists_of
  EMPLOYEE ||--o{ INTERVIEW : conducts
```

Notas:
- El modelo final fue normalizado y mejorado con indices, constraints y enums.
- Se permite reutilizar InterviewFlow en multiples posiciones (N:1).

## Decisiones de diseno tomadas

1. Mantener los modelos existentes (`Candidate`, `Education`, `WorkExperience`, `Resume`) sin borrarlos ni reescribir su logica.
2. Agregar al `Candidate` la relacion `applications: Application[]` para enlazar postulaciones.
3. `InterviewFlow` se modela como entidad reutilizable por multiples `Position` (relacion N:1), aunque el ERD original la muestra como 1:1.
4. Se usan enums para estados y tipos (`PositionStatus`, `EmploymentType`, `ApplicationStatus`, `InterviewResult`) para evitar valores libres.
5. `salaryMin` y `salaryMax` se modelan como `Decimal` con precision `12,2`.
6. `applicationDate` con `@default(now())`.
7. `isActive` e `isVisible` con default `true`.
8. Email de `Employee` unico por compania (`@@unique([companyId, email])`) para permitir el mismo correo en distintas empresas.
9. Restricciones de unicidad para evitar duplicados:
   - una misma aplicacion por candidato y posicion
   - orden duplicado de paso dentro del mismo flujo
   - entrevista repetida para la misma aplicacion y paso
10. `Interview.score` permitido nullable y con check SQL de rango 0..100.

## Mejores aplicadas sobre el ERD base

- Normalizacion de catalogos (`InterviewType`) para reutilizar tipos de entrevista.
- Separacion clara entre `Position` y `InterviewFlow` para reutilizacion.
- Indices en columnas de relaciones FK y campos de consulta.
- Estados por enums en lugar de cadenas libres.
- Restricciones unicas y defaults para reglas de negocio.
- Claves foraneas reales con integridad referencial.
- Check de SQL para `Interview.score` con `CHECK (score IS NULL OR score BETWEEN 0 AND 100)`.

## Indices agregados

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

## Restricciones unicas agregadas

- `Company.name`
- `Employee(company_id, email)`
- `InterviewStep(interview_flow_id, order_index)`
- `InterviewType.name`
- `Application(position_id, candidate_id)`
- `Interview(application_id, interview_step_id)`

## Uso de enums

- `PositionStatus`: `OPEN`, `CLOSED`, `DRAFT`
- `EmploymentType`: `FULL_TIME`, `PART_TIME`, `CONTRACT`, `INTERNSHIP`, `TEMPORARY`, `FREELANCE`
- `ApplicationStatus`: `SUBMITTED`, `SCREENING`, `INTERVIEW`, `OFFER`, `HIRED`, `REJECTED`
- `InterviewResult`: `PENDING`, `PASSED`, `FAILED`, `WITHDRAWN`

## Comandos de validacion sugeridos y usados

- `cd backend`
- `npx prisma@5.19.0 format`
- `npx prisma@5.19.0 validate`
- `npx prisma@5.19.0 migrate dev --name lti_data_model`

## Resultado de validacion Prisma

- `format`: PASO
- `validate`: PASO (con `DATABASE_URL` seteada para la ejecucion)
- `migrate dev --name lti_data_model`: FALLO en este entorno por error de conectividad (`P1001 Can't reach database server at localhost:5432`).

## Supuestos razonables

- `application_deadline`, `application_date`, `interview_date` usan `DateTime` de Prisma/PG (`TIMESTAMP(3)` en SQL).
- No se agregaron `createdAt` ni `updatedAt` al nuevo modelo porque el proyecto base no los usa de forma consistente.
- El modelo conserva relaciones existentes y no altera modelos antiguos.
