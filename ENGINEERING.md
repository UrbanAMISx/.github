# Engineering and architecture standards

## Ownership and compatibility
Keep business behavior in the owning module and existing application use case. Preserve established layer and dependency directions. Apply SOLID to clarify responsibilities; avoid parallel frameworks or speculative rewrites. Inspect consumers before changing contracts. Reuse existing authorization, persistence, messaging and UI patterns.

## Technology and development
Use each repository's declared SDK, framework, runtime, package manager and lockfiles. Modern .NET SDK applications and older .NET Framework/MSBuild applications need different build environments. Do not retarget frameworks or upgrade dependencies merely to make a shared workflow pass. Follow scoped formatting and localization conventions. Preserve UTF-8 text, accessibility, keyboard behavior and supported locales.

## Security and data
Deny unauthorized operations on the server, validate resource ownership and keep tenant boundaries explicit. Use parameterized persistence, safe output encoding and bounded external calls. Keep secrets in approved secret stores, redact logs, and use synthetic CI data. Review dependency alerts in context. Generated migrations must preserve data and include compatibility/recovery evidence; live application requires separate approval.

## Validation
Run meaningful build, lint, type and existing test checks appropriate to the change. Cover relevant failure and denied-access cases. UI changes need rendered interaction checks; persistence changes need appropriate database evidence. Green smoke tests validate reusable workflow machinery, not every product or production deployment.

## Architecture decisions
Document consequential service, module, integration, identity or persistence changes with context, options, decision, consequences, owner and validation. Preserve existing ADR locations; use ADR-TEMPLATE.md when no template exists. Do not publish private architecture or customer information here.

## Delivery
Workflows use read-only contents permissions by default, pinned action commits, bounded timeouts and no stored checkout credentials. Request additional permissions only in the job that needs them. Build delivery produces short-lived artifacts; deployment requires a separately approved environment, permissions, validation and recovery plan. Never auto-execute untrusted contributor code with production credentials.
