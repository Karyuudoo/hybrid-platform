# 1. Use a monorepo for the platform

Date: 2026-12-23
Status: Accepted

## Context
The platform covers infrastructure (Terraform), configuration (Ansible),
networking, observability, an application, and Kubernetes deployment.
These could live in separate repositories or in one.

## Decision
Use a single repository with one top-level folder per area, and
path-filtered CI pipelines so each area only runs its own checks.

## Consequences
- Easier: one place to see the whole platform; changes that span areas
  (new VM + its monitoring) can be one PR only.
- Harder: CI must be path-filtered to stay fast; in a real company,
  separate teams might need separate permissions, which favours polyrepos but again this is simply to test my skills and hone them.
