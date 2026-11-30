# AGENTS.md

This single-module Maven plugin generates APIKit REST and SOAP flows for downstream Mule 4 applications.

## Build and verification

- Use `./mvnw` (Maven 3.8.6) with Temurin 17 to match CI. The parent POM still
  sets Java source and target to 8; check compatibility before using newer JDK APIs.
- Run `./mvnw clean verify` before submitting a fix. It compiles Groovy, runs the
  inherited Spotless check, generates the Maven plugin descriptor, runs the JUnit
  suite and packages the plugin. It took about 25 seconds with dependencies cached.
- To isolate REST contract coverage, run `./mvnw -q -Dtest=RestContractGenerationTest test`.
- [`.github/workflows/build.yml`](.github/workflows/build.yml) calls the shared
  Maven build on PRs to `main` and pushes to `main`, `chore/**`, `feat/**` and
  `fix/**`. It enables the Mule EE repository and runs
  `./mvnw --no-transfer-progress compile` followed by
  `./mvnw --no-transfer-progress --batch-mode verify`. Check the `Build-Maven`
  job on fix PRs.
- Release and post-release are separate jobs in that workflow; local fix verification
  does not require publishing to Maven Central.
- `pom.xml` defines the plugin version. `jreleaser.yml` uses conventional commit
  prefixes to group release notes.

## Plugin interface

- `src/main/groovy/com/avioconsulting/mule/RestGenerateMojo.groovy` and
  `src/main/groovy/com/avioconsulting/mule/SoapGenerateMojo.groovy` define the
  public goal names and Maven parameter names, defaults and required fields.
  Ask before changing these or changing generated XML that downstream apps rely on,
  such as listener paths, flow names or APIKit resource references.
- REST source options are checked in order: local directory, Exchange coordinates,
  then Design Center. Keep source-specific behavior intact when changing shared
  scaffolding in `RestGenerator.groovy`. See [README.md](README.md) for current
  parameter names and Exchange dependency requirements.
- SOAP uses dotted Maven properties; `SoapGenerateMojo.groovy` resolves the WSDL
  service and port before handing them to `SoapGenerator.groovy`.

## Regression coverage

- Under `src/test/groovy/com/avioconsulting/mule/`, `RestContractGenerationTest`
  checks generated Mule XML and AVIO wiring for local and Exchange RAML and OAS.
  `ExchangeArtifactResolutionTest` covers dependency selection separately.
- Reuse `src/test/resources/contracts/` for REST fixtures. SOAP coverage uses
  `SoapGeneratorTest`, `src/test/resources/wsdl/` and the `expectedInput*.xml`
  fixtures in `src/test/resources/`.
- Design Center and Anypoint HTTP tests in
  `src/test/groovy/com/avioconsulting/mule/designcenter/` use a local mock server.

## Issue triage

- Classify with `bug` for broken behavior, `enhancement` for a new or improved
  capability, or `question` for usage help. Leave classification unset if unclear.
  Ask for missing details in the comment. The optional `need information` and
  `ai-triaged` labels are skipped unless they exist in this repository.
- For a bug, ask for the plugin, Maven, JDK and Mule runtime versions, the exact
  goal invocation and a minimal POM snippet, the first relevant error or generated
  XML diff, and what the reporter expected instead.
- Ask for the smallest contract that reproduces the problem, including referenced
  files: RAML or OAS for REST, or WSDL and XSD for SOAP. For SOAP selection issues,
  include the service and port. For Exchange issues, include sanitized ZIP
  coordinates, classifier and `exchange.json` entrypoint. For Design Center, ask
  for the branch and authentication method only.
- Redact credentials, tokens, private URLs, organization IDs and customer data
  from all examples and logs. Use synthetic contracts for regression fixtures.
