# VetifyPro / Nova Vet Family — AI-Assisted Veterinary Product Platform

**Operational status:** Working AI-assisted veterinary software platform with documented development, staging, and production environments. Access is restricted.

**Technology:** Python · Django/DRF · Next.js · NestJS · TypeScript · gRPC · Docker · AWS · CI/CD

VetifyPro combines an interactive veterinary product, Python-based AI services, APIs, and practice-data processing. Its AI services support language-model and transcription workflows; its web application connects through backend APIs to the wider practice-management platform.

[← Back to the project showcase](../../README.md)

### What the software does

- Provides application workflows for veterinary teams through a Next.js web frontend.
- Exposes language-model generation and transcription capabilities through a Python/Django AI service.
- Connects the web product to its underlying practice-management services through a NestJS backend-for-frontend and environment-specific gRPC interfaces.
- Ingests practice-management exports through a separate pipeline for clinic and business information.
- Keeps development, staging, and production release paths separate.


## Engineering work

- Full-stack integration between frontend interfaces, API/BFF services, and AI-backed capabilities.
- AI application boundaries for transcription and language-model workflows.
- Integration with external core practice-management services without reproducing their proprietary internals.
- Environment-specific configurations, automated QA, and release-aware software delivery.

## My contribution

My engineering work includes AI-service integration, product and full-stack development, architecture, testing, debugging, and delivery coordination. This case study does not claim authorship of third-party platform components.

## Integration and delivery

The web application communicates with a NestJS backend-for-frontend, which integrates with existing practice-management services through generated gRPC interfaces. A separate Python/Django service handles transcription and language-model workflows. Practice-data ingestion is separated from interactive application requests.

My contribution focused on integrating AI capabilities into the existing product architecture, connecting frontend workflows to backend services, debugging cross-service behavior and coordinating environment-specific delivery. This required working within established external API contracts rather than replacing the underlying practice-management platform.

Development, staging and production release environments are separated. Automated QA and integration checks support delivery across those boundaries. The engineering value is the integration of applied AI into a wider software product, not a standalone chatbot.
