# Teams, onboarding and access review

Organization Owners retain administration. Base repository permission is None. Membership in a functional team alone does not grant private source access.

| Team | Purpose | Default source access |
| --- | --- | --- |
| engineering-maintainers | Shared engineering defaults | Maintain on this repository |
| backend | Backend collaboration | Project-specific only |
| frontend | Frontend collaboration | Project-specific only |
| platform | CI and platform collaboration | Project-specific only |
| quality-assurance | Quality practices | Project-specific only |
| security | Security coordination | No organization Security Manager role |
| architecture | Architecture review | Project-specific only |
| product-management | Requirements and priorities | Project-specific only |
| design | Design and accessibility | Project-specific only |
| documentation | Documentation | Triage on this repository |
| release-management | Release coordination | No production credentials by default |

Each product has a closed parent team named project-<name> with Read on that product's repository. Its nested project-<name>-developers team has Write and project-<name>-maintainers has Maintain on the same repository. Child members inherit the parent's Read; the parent does not inherit child Write/Maintain. Actual product names and mappings stay inside the organization.

## Onboarding
An Owner verifies the person's identity, known GitHub account, business purpose, project, required role and review/expiry date. Invite only explicitly approved people. Add functional membership for collaboration and one appropriate product role for source access. Prefer Read/Triage for noncoding work; grant Write/Maintain only when duties require it. Record approval privately. Review access to Actions secrets, environments, packages and integrations separately.

## Access reviews and offboarding
Review membership and effective inherited permissions quarterly and on role/project changes. Check direct grants, nested teams, outside collaborators, deploy keys, tokens, installed apps and environment access. Remove obsolete access with the Owner's authorization and record the result. Never remove the last Owner or enforce authentication changes that could lock out members without explicit approval.

GitHub Free cannot enforce private-repository branch rules. Follow PR review/check discipline there; do not describe that guidance as platform enforcement. Public repository rules can enforce supported checks after they pass. Team membership does not grant organization-wide administration.
