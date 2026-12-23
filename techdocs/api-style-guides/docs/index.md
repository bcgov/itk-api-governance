# API Style Guides

These style guides document the shared Spectral rulesets used to review OpenAPI descriptions for API
governance. Each guide is generated from the ruleset source, so the rule descriptions, severity
levels, and examples stay aligned with the linting behaviour used by automated tooling.

Use these pages when you need to understand why a lint result was raised, decide which ruleset is
appropriate for an API, or review the examples for valid and invalid OpenAPI patterns.

## Who Should Use These Guides

- **Any team designing an API** can use the Basic and Strict style guides. They describe good general
  practices for OpenAPI descriptions and do not depend on SDX.
- **Teams providing services on Secure Data Exchange (SDX)** should use the SDX style guides, which
  build on the Basic Style Guide and add the requirements SDX checks when an API is registered.
  Currently, that means the [SDX R1 Style Guide](#sdx-r1-style-guide).

## Available Guides

Contributions are welcome, including additional style guides. See
[CONTRIBUTING.md](https://github.com/bcgov/itk-api-governance/blob/main/CONTRIBUTING.md) for how to
propose and build one.

### Basic Style Guide

The [Basic Style Guide](basic-style-guide.md) is the common baseline for OpenAPI quality. It
combines Spectral's built-in OpenAPI rules with B.C. API governance conventions for structure,
naming, examples, descriptions, path design, and safe Markdown.

Use this ruleset for general API projects that need consistent OpenAPI validation and practical
guidance without treating every recommendation as a release blocker.

### Strict Style Guide

The [Strict Style Guide](strict-style-guide.md) extends the Basic Style Guide and promotes many
recommendations to errors. It is intended for teams that want a higher enforcement bar for complete,
well-documented, code-generation-friendly API contracts.

Use this ruleset when an API program wants warnings to be treated as required work before publication
or release.

### SDX Style Guide

The [SDX Style Guide](sdx-style-guide.md) extends the Basic Style Guide with the mandatory validation
rules for APIs published through Secure Data Exchange. It focuses on SDX Gateway authorization,
OAuth2 security declarations, operation security requirements, and exclusion of SDX internal
transport details from external API contracts.

At this time, the only supported connection policy for SDX is SDX.R1.00, so use the SDX R1 Style Guide below.

### SDX R1 Style Guide

R1 refers to the
[SDX.R1.00 connection policy](/docs/default/component/peer-to-peer-techdocs/getting-started-with-p2p/setup-and-management/connection-resources/#sdxr100-policy),
under which consumers request access to a service by choosing scopes from its OAD through Common SSO (CSS). See
[Resource Scopes](/docs/default/component/sdx-api-standards-techdocs/#resource-scopes) in the SDX API
Standard for what R1 means for an API's scopes.

The [SDX R1 Style Guide](sdx-r1-style-guide.md) extends the SDX Style Guide and adds rules for SDX
resource scopes. Every SDX rule still applies.

Use this ruleset for SDX services. Start using it when you design the service's
scopes, before you register the OAD with SDX.

## Reading A Rule

Each rule page includes:

- the rule name used by Spectral
- the severity applied by the ruleset
- a short explanation of the requirement
- valid and invalid examples where the source ruleset provides them
- links back to the Basic Style Guide for rules inherited from another ruleset

## Choosing A Ruleset

For services provided on SDX, use **SDX R1**. It includes every rule in the SDX ruleset.

For other APIs, choose based on how much enforcement the team wants:

- Use **Basic** for broad OpenAPI quality and shared API governance conventions.
- Use **Strict** when documentation completeness and stronger enforcement are required.

## Using The Rulesets

Most API projects use Spectral through a local `.spectral.yaml` file. The local file can extend one
of the generated shared rulesets, and teams can still add project-specific rules or overrides in the
same file.

### Project Ruleset

Use the generated ruleset URL that matches your governance context:

```yaml
extends:
  - https://raw.githubusercontent.com/bcgov/itk-api-governance/dev-ruleset-v1.0.0/dist/spectral/basic-ruleset.yaml
```

For stricter validation, extend the Strict ruleset instead:

```yaml
extends:
  - https://raw.githubusercontent.com/bcgov/itk-api-governance/dev-ruleset-v1.0.0/dist/spectral/strict-ruleset.yaml
```

For services provided on SDX, extend the SDX R1 ruleset:

```yaml
extends:
  - https://raw.githubusercontent.com/bcgov/itk-api-governance/dev-ruleset-v1.1.0/dist/spectral/sdx-r1-ruleset.yaml
```

The SDX and SDX R1 rulesets are available from ruleset version `v1.1.0`.

### Ruleset Versions

Ruleset versions are published as Git tags in this repository. Each validation API environment is
configured with the tag prefix it should discover. The validation API only exposes tags that use the
configured prefix followed by a semantic version.

For example, the dev validation API discovers tags with the `dev-ruleset-` prefix. This repository
tag:

```text
dev-ruleset-v1.0.0
```

is exposed by the dev validation API as version:

```text
v1.0.0
```

Tags that do not use the environment's configured prefix or do not contain a valid semantic version
are ignored by that validation API.

Ruleset releases are promoted through environments by creating the corresponding environment tag:

| Environment | Tag prefix      | Example tag           |
| ----------- | --------------- | --------------------- |
| Dev         | `dev-ruleset-`  | `dev-ruleset-v1.0.0`  |
| Test        | `test-ruleset-` | `test-ruleset-v1.0.0` |
| Prod        | `prod-ruleset-` | `prod-ruleset-v1.0.0` |

Using different tag prefixes allows a new ruleset version to move through development and testing
before it becomes available in production.

Each environment exposes the version without the environment prefix. For example, the dev, test, and
prod tags above are all exposed as version `v1.0.0` by their corresponding validation API
environment.

Use the validation API discovery endpoints to find the currently available versions and rulesets:

```text
GET /versions
GET /versions/{version}/rulesets
```

Validation requests identify both the ruleset version and the ruleset name:

```text
POST /versions/{version}/rulesets/{ruleset}/validations
```

For example:

```text
/versions/v1.0.0/rulesets/basic-ruleset/validations
/versions/v1.1.0/rulesets/sdx-r1-ruleset/validations
```

When validating APIs through SDX tooling, use a published ruleset version rather than `main`. The
`main` branch may change as rules are developed, while an environment ruleset tag represents a
stable ruleset release for that environment.

### Editor Integration

In VS Code, install the Spectral extension and point `spectral.rulesetFile` at the project's local
`.spectral.yaml` file. You can also point it directly at a generated ruleset URL, but using a local
file gives the project a place to document which shared ruleset it uses.

```json
{
  "spectral.rulesetFile": ".spectral.yaml"
}
```

In IntelliJ or other JetBrains IDEs, install the Spectral plugin and configure the ruleset file under
the Spectral tool settings. Use the project's `.spectral.yaml` file when one exists.

### Command Line

Run Spectral from the command line when you want the same validation in scripts or CI jobs:

```bash
npx @stoplight/spectral-cli lint openapi.yaml --ruleset .spectral.yaml
```

You can also lint directly against one of the generated rulesets:

```bash
npx @stoplight/spectral-cli lint openapi.yaml --ruleset https://raw.githubusercontent.com/bcgov/itk-api-governance/dev-ruleset-v1.0.0/dist/spectral/basic-ruleset.yaml
```

### Generated Files

The generated rulesets in `dist/spectral/` are the versions intended for tooling. They are built
from the source rulesets under `__main__/src/yaml/spectral/` so references and custom functions are
bundled into files Spectral can consume consistently.
