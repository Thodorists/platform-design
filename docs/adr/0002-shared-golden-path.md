# ADR 0002: A shared Golden Path for all development teams

Status: accepted

## Context

The company has five development teams, each using different processes and configurations to build and deploy applications.

This creates inconsistent workflows, increases maintenance effort and makes it harder to apply common security practices.

Developers need a reliable and easy-to-use way to build, test and deploy their applications without having to create their own infrastructure and pipelines from scratch.

Evidence could be collected from deployment pipeline configurations, support tickets, deployment failures and developer interviews.

## Options considered

- Keep allowing each team to maintain its own deployment process. This preserves flexibility but increases operational complexity and maintenance effort.
- Build a shared Golden Path that provides a recommended and supported way to build, test and deploy applications. Teams can use alternative approaches when there is a valid technical reason.

## Decision

Build a shared Golden Path and make it the recommended default for all development teams, not a mandatory requirement.

The path will provide reusable templates, automated CI/CD workflows and common security practices.

Teams remain free to choose alternative approaches when their technical requirements justify them.

## Consequences

- Developers can start new projects faster using a tested and supported workflow.
- The Platform Team can maintain and improve a common set of tools and templates.
- Security and deployment practices become more consistent.
- The Platform Team will still need to support some alternative workflows, increasing maintenance effort.
- Some teams may choose not to adopt the Golden Path, resulting in lower overall standardisation.