# Reusable build workflows

All workflows default to contents: read, use GitHub actions pinned to full commit SHAs, disable persisted checkout credentials and set timeouts. Call them using a reviewed immutable commit of this repository. No workflow deploys to production or accepts inherited secrets.

- dotnet-build.yml: Windows-hosted SDK .NET restore, build, optional existing tests and optional application publish artifact. Inputs: project, dotnet-version, publish-project (optional), run-tests (default true). Windows supports solutions containing WPF projects.
- node-build.yml: Linux-hosted npm ci and the repository's build script. Inputs: working-directory, node-version, npm-version (optional), artifact-path (optional). Requires a committed package lock; the application owns lint/type/test coverage.
- framework-build.yml: Windows 2022 Visual Studio MSBuild restore/build for older .NET Framework solutions. Input: solution. Legacy targeting packs, licensed components, private feeds and database/integration prerequisites remain application-owned. It does not retarget or deploy.

The workflow validation run exercises all three build engines with synthetic fixtures and executes downloaded delivery artifacts. Product builds must be validated in their own private repositories. A smoke pass does not prove a legacy application's dependencies are available.

Do not make a check required until it has passed on the intended branch. Do not add reviewer requirements a solo maintainer cannot satisfy. GitHub Free public branch rules are enforceable; private branch restrictions remain documented discipline on this plan. Existing production workflows must be reviewed separately before changing token permissions or globally requiring SHA pinning.

For .NET Framework 4.6.1 applications, set reference-framework: net461. This installs Microsoft reference assemblies package 1.0.3 on the ephemeral runner without changing application target frameworks. Other legacy targeting packs require explicit validation before adding support.
