# BreezeCare / ClinicCare — Healthcare SaaS

[Back to portfolio](../../README.md)

## Business problem

Fragmented clinical and financial workflows across specialties and branches.

## My role

Led modular product architecture and full-stack engineering.

## Architecture and capabilities

Tenant and branch context, appointments, clinical records, POS, billing, inventory and specialty modules.

## Technology stack

Laravel 12, PHP 8.3, React, TypeScript, Inertia.js, PostgreSQL, Redis, Docker, Tailwind CSS.

## Engineering practices

Regression testing, database integrity checks, concurrency testing and tenant authorization.

## Architecture decisions

The application uses a modular monolith with explicit clinical and business domains. Tenant and branch context are resolved on the backend rather than relying on browser filtering. Billing, inventory and POS share operational records while specialty modules remain extensible. This avoids the operational overhead of distributed services for tightly related transactions.

Unlike QlinicPro, which focuses on veterinary clinic operations, BreezeCare targets multiple healthcare specialties. The design separates common workflows from specialty-specific functionality.

## My engineering contribution

I led the architecture and implementation direction for tenant boundaries, branch-scoped workflows and integrated clinical and financial modules. Verification covers regression behavior, database integrity, concurrent operations and authorization boundaries. The engineering objective is consistent state across clinical and financial workflows, not simply a collection of management screens.
