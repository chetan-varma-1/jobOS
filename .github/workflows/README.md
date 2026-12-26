# Planned GitHub Actions

These workflows are manual starting points. They need application files that have not been built yet. They do not run on a push, publish images or change Azure resources.

| Workflow | What it will do | Needs |
|---|---|---|
| [test.yml](test.yml) | Run offline checks with fictional data | A Compose service named `tests` |
| [build.yml](build.yml) | Build the local demo image | A Compose service named `demo` |
| [deploy.yml](deploy.yml) | Compile the Azure infrastructure template only | `infra/azure/main.bicep` |

When the app is ready, add automatic checks on proposed changes, then implement publishing and deployment as described in the [deployment diagram](../../docs/architecture/deployment.png). Record real run links and results in [Automate](../../docs/evidence/08-automate.md).
