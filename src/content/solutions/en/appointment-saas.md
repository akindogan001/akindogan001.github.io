---
title: Appointment Management SaaS
summary: An appointment management system for businesses across different industries.
category: personal
layers: [integration, decision]
stack: [csharp, dotnet, efcore, react, typescript]
status: completed
order: 21
flow:
  - { type: ui, label: "Web interface (React + TypeScript)", layer: decision }
  - { type: service, label: "Application service (.NET)", layer: integration }
  - { type: store, label: "Database (Entity Framework)", layer: integration }
decisions:
  - decision: A shared platform adapted to each business instead of a separate application per industry.
    why: The core booking flow is similar across industries; the shared core is built once and maintained in one place.
---

## Idea

An appointment management system that businesses from different industries can use on the same platform, configured to their own needs.

## Approach

- Web interface with React and TypeScript, application side with .NET.
- Data access with Entity Framework.
- One codebase instead of separate industry-specific versions.

## Status

Personal project. Completed, not yet publicly released.
