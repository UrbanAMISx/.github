# Contributing to AMISx

Read the target repository's README, CONTRIBUTING, scoped AGENTS instructions and existing implementation before changing it. These defaults complement existing guidance; they do not replace it.

1. Describe the problem, intended behavior, affected owner/module and acceptance scenarios in an issue or pull request. Keep private product details in the private repository.
2. Use a focused branch and small pull request. Preserve unrelated work and existing conventions. Reuse shared components, services and contracts before adding new abstractions.
3. Run the repository's actual build, lint, type and test commands. Record failures and skipped checks explicitly. Do not claim a placeholder test proves correctness.
4. Review authorization, tenant isolation, input validation, concurrency and recovery when affected. Never commit credentials, personal/customer data or production configuration.
5. Explain contract or data changes, compatibility, migration and rollback. Record consequential architecture decisions using an ADR.
6. Describe the resulting behavior and validation in the PR. Resolve conversations before merging. A solo maintainer may merge after self-review and successful checks; do not require an unavailable second reviewer.

No production deployment, live migration, new privileged access or paid service is implied by a contribution. Obtain the appropriate Owner approval. Report vulnerabilities privately using SECURITY.md.
