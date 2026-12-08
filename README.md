# Welcome to PIT Policies API project
This is the primary code repository for PIT Policies API.

The Production Insurance Tools Policies API project supports the Ministry of Agriculture suite of applications developed to help farmers manage the risks associated with crop damage or loss due to naturally occurring perils.

## Technologies used

* [Java](https://www.java.com/en/)

### CI/CD for DEV/TEST/PROD Deployments

The PIT Policies API is built and deployed via GitHub Actions and the Polaris Pipeline.

The Maven workflows build the public library reactor first, then use its
run-scoped artifacts to build and package the
`cirras-policies-api-rest-endpoints` WAR as an OCI artifact for Tomcat. Set the
GitHub repository variable `DEFAULT_VERSION` to the current base version without
`-SNAPSHOT`, for example `1.15.0`.
Builds can run without Broker tracking if the Broker token is missing or fails
validation. The deployment workflow requires a Broker-tracked build; configure a
Broker client ID and valid token before building for deployment. Builds also
require the `ARTIFACTORY_USERNAME` and `ARTIFACTORY_PASSWORD` GitHub secrets to
resolve private Maven dependencies.

The deployment-config workflow runs on `ubuntu-latest`, configured through
`deploymentConfigRunner`. If Broker validation fails or its token is missing, it
publishes an untracked OCI artifact that cannot be deployed through Broker.
`deploymentProjectName` preserves the `BRMB` Broker and Jenkins project name.

### Maven libraries for consumers

The application remains an OCI artifact. The client library is the entrypoint
for one Maven reactor job; Maven's `--also-make` selects its upstream projects.
Currently this selects the following public artifacts:

| Group ID | Artifact ID | Packaging |
| --- | --- | --- |
| `ca.bc.gov.mal.cirras.policies` | `cirras-policies-api-parent` | POM (required by the libraries) |
| `ca.bc.gov.mal.cirras.policies` | `cirras-policies-api-rest-client` | JAR |
| `ca.bc.gov.mal.cirras.policies` | `cirras-policies-api-rest-common` | JAR |
| `ca.bc.gov.mal.cirras.policies` | `cirras-policies-model` | JAR |

The parent, model and common catalogs remain discoverable without separate
build jobs. Their `dependsOn` relationships let Composer associate them with
the client job; the workflow verifies that Maven actually selects them before
publishing. All projects selected by `--also-make` are published on a release,
so review changes to the Maven dependency graph before adding dependencies.
Ensure published libraries' required parents and dependencies are available
to external consumers.

Maven publishing is enabled for **pushes of `v*` tags**. A push of `v1.15.0`,
for example, publishes all four with version `1.15.0`. Manual and PR snapshot
publication are disabled for this test configuration. Other builds install
the libraries locally and transfer them to the application job as artifacts
of the same workflow run; they do not publish Maven packages. The application
job may still publish an OCI artifact.

The workflow uses its `GITHUB_TOKEN` with `packages: write` for publication;
PIT common dependencies still need the separate read credentials described
below. Release versions cannot be overwritten: use a new version/tag rather
than blindly rerunning a published release. A failed application build can
leave already-published release libraries.

Regenerate with a composer version that supports catalog-driven Maven reactor
handoff:

```bash
./nr-repository-composer.sh cirras-policies-api-rest-client gh-maven-build --headless --force
./nr-repository-composer.sh . gh-maven-build --headless --force
./nr-repository-composer.sh . gh-common-mono-build --headless --force
```

Keep the application type as `service`, the root `${revision}` /
`version-from-env` setup, and inherited Flatten Maven Plugin configuration. They ensure all selected
modules use one version and their published POMs resolve outside this reactor.
The endpoints WAR, persistence, and service-api modules are not Maven-published.
The deploy generator is not needed to change Maven publishing.

#### Consumer POM

Use the version of an actually published tag; `1.15.0` below is an example, not
a claim that the package already exists:

```xml
<properties>
  <pit-policies.version>1.15.0</pit-policies.version>
</properties>
<repositories>
  <repository>
    <id>pit-policies</id>
    <url>https://maven.pkg.github.com/bcgov/nr-brmb-pit-policies</url>
  </repository>
  <repository>
    <id>github</id>
    <url>https://maven.pkg.github.com/bcgov/nr-brmb-pit-common</url>
    <snapshots><enabled>true</enabled></snapshots>
  </repository>
</repositories>
<dependencies>
  <dependency>
    <groupId>ca.bc.gov.mal.cirras.policies</groupId>
    <artifactId>cirras-policies-api-rest-client</artifactId>
    <version>${pit-policies.version}</version>
  </dependency>
</dependencies>
```

The client brings in `cirras-policies-api-rest-common`, which brings in
`cirras-policies-model`, at the matching Policies version. Consumers may instead
depend directly on either of those artifacts.

These are not standalone JARs: their POMs also require the Policies parent above
and dependencies from **`bcgov/nr-brmb-pit-common`**:

* `ca.bc.gov.mal.pit.common:pit-common-rest-client`
* `ca.bc.gov.mal.pit.common:pit-common-rest-common`
* `ca.bc.gov.mal.pit.common:pit-common-model`
* Those artifacts' parent POMs and transitive dependencies.

The Policies parent currently selects PIT common version **`1.0.0-SNAPSHOT`**.
Enable snapshots for the PIT common repository even when consuming a Policies
release. A GitHub Packages URL indexes one repository, not all packages in the
organization. Do not assign both URLs the same repository ID: `github` is also
the PIT common repository ID inherited from the Policies parent. Dependencies
from NR Artifactory, if required by the resolved transitive graph, also need its
`nr-artifactory` credentials and network access. A release of Policies does not
make its snapshot PIT common dependencies immutable.

#### Authentication and access

Maven downloads from GitHub Packages require authentication even for public
packages. In the consumer's Maven settings, configure both repository IDs:

```xml
<settings>
  <servers>
    <server>
      <id>pit-policies</id>
      <username>${env.GITHUB_USERNAME}</username>
      <password>${env.GITHUB_TOKEN}</password>
    </server>
    <server>
      <id>github</id>
      <username>${env.GITHUB_USERNAME}</username>
      <password>${env.GITHUB_TOKEN}</password>
    </server>
  </servers>
</settings>
```

Package visibility is unchanged. Maven packages inherit access from their
producing repository; they do not support the granular **Manage Actions access**
grants offered by other GitHub registries. A consumer's built-in `GITHUB_TOKEN`
may not read private packages in another repository.

For private cross-repository downloads in Actions, use an approved classic PAT
with `read:packages`, owned by an account with read access to both Policies and
PIT common (and any other private transitive dependencies). Store it as an
Actions secret, then map that secret to `GITHUB_TOKEN` and its account name to
`GITHUB_USERNAME` in the consumer's Maven environment above. Here `GITHUB_TOKEN`
names an environment variable for the read credential, not necessarily
`${{ secrets.GITHUB_TOKEN }}`. Adding `packages: read` to a built-in token does
not grant cross-repository access. Pass the settings file to Maven, for example
`mvn --settings settings.xml dependency:tree`.

Local development uses the same classic PAT and account permissions. Authorize
it for the organization's SAML SSO if required. Keep credentials in environment
variables or untracked settings, never committed. Access to Policies alone is
insufficient when PIT common transitive downloads return 401/403. See
[GitHub's Maven permissions documentation](https://docs.github.com/en/packages/learn-github-packages/about-permissions-for-github-packages#permissions-for-repository-scoped-packages).

**Credential setup is deferred.** The generated publishing workflow still uses
the built-in token and does not provision a dependency-reading PAT. Before
triggering a release, configure approved PIT common download credentials in the
build/settings, separating their Maven server credentials from the publication
server as needed, while retaining the built-in token for uploading Policies.
The local selected-reactor build currently stops at PIT common with HTTP 401.
A separate Maven project resolved the actual flattened parent POM from a local
file repository; full client/common/model dependency resolution remains
unverified. No packages were uploaded to GitHub during local validation.

<!-- README.md.tpl:START -->

## Working With the Polaris Pipeline

This repository uses the Polaris Pipeline to build and deploy.

Components in this repository:
- [pit-policies-api](.) - service (Maven build)
- [pit-policies-libraries](catalog-parent) - library
- [cirras-policies-model](cirras-policies-model) - library
- [cirras-policies-api-rest-common](cirras-policies-api-rest-common) - library
- [cirras-policies-api-rest-client](cirras-policies-api-rest-client) - library (Maven build)

### Management on Packages
The Polaris Pipeline also generates jobs to manage unnecessary packages during developments period:
- Delete PR package when PR merged
- Only keep top {number} non-release packages

Refer to [nr-polaris-docs](https://bcgov.github.io/nr-polaris-docs/#/) for more information about how to use the Polaris Pipeline.

## Resources

[NRM Architecture Confluence: GitHub Repository Best Practices](https://apps.nrs.gov.bc.ca/int/confluence/x/TZ_9CQ)
<!-- README.md.tpl:END -->

<!-- README-buildenv.md.tpl:START -->

### Setting Up Your Build Environment

Use the `env.sh` script to initialize your build or development runtime environment.

Refer to [nr-polaris-docs](https://bcgov.github.io/nr-polaris-docs/#/BUILD) for more information on how `env.sh` sets up the build environment.

#### Usage

```bash
source env.sh [mode] [path] [--skip-vault]
```

**Parameters:**
- `mode`: `build` (default) or `local`
  - `build` mode: Setup for builds
  - `local` mode: Setup for local development runtime
- `path`: Directory containing catalog-info.yaml (default: current directory)
- `--skip-vault`: Skip Vault authentication (for offline/CI scenarios)

#### Examples

<!-- Monorepo Repository (Location with Components) -->

```bash
# Load build environment for pit-policies-api
source env.sh build .
# Load build environment for cirras-policies-api-rest-client
source env.sh build ./cirras-policies-api-rest-client
```

#### Setting the Artifact Version

The `pom.xml` uses a `VERSION` environment variable and the `${revision}` property for the project version (see https://maven.apache.org/guides/mini/guide-maven-ci-friendly.html).

A profile named `version-from-env` activates automatically when the `VERSION` environment variable is present and sets `${revision}` to its value.

When the environment variable is absent, the POM uses the hardcoded value in the properties section.

The Flatten Maven Plugin is used for install / deploy as described in the official Maven CI Friendly guide.

| Context | Version resolved |
|---|---|
| **Local build — no env var, no env.sh** | Maven uses the default version configured in the POM |
| **Local build — after `source env.sh`** | `.env-build.sh` resolves `VERSION` by precedence: `VERSION` env var → `pom.xml` (via `mvn help:evaluate`) → a `VERSION` file beside `catalog-info.yaml` → `0.0.0-SNAPSHOT` |
| **CI/CD — branch or PR** | Version detection generally uses `<base>-<pr-or-branch>-SNAPSHOT`; configured snapshot-publishing modes may use the default snapshot version |
| **CI/CD — tag `v1.2.3`** | Version detection strips the `v` prefix and passes `VERSION=1.2.3` to Maven |

The `VERSION` file is a fallback only: it is consulted when no `VERSION` environment
variable is set and `mvn help:evaluate` cannot resolve a version from `pom.xml`. It
must contain a single version string (for example `1.2.0-SNAPSHOT`); surrounding
whitespace is ignored.

To build with a specific version locally, set the `VERSION` environment variable —
it takes precedence over `pom.xml` and the `VERSION` file:

```bash
export VERSION=1.2.0-SNAPSHOT
source env.sh build --skip-vault
unset MAVEN_ARGS
./mvnw clean package
```

Or as a one-liner (no shell modification):

```bash
VERSION=1.2.0-SNAPSHOT ./mvnw clean package
```

<!-- Please add section showing how to build this application after the template marker -->

<!-- README-buildenv.md.tpl:END -->

#### PIT Maven versioning

The root POM defaults to `1.15.0-SNAPSHOT` when `VERSION` is not set. CI branch
and PR builds use `<DEFAULT_VERSION>-<modifier>-SNAPSHOT`; a `v1.2.3` tag uses
`1.2.3`.

To build locally with a specific version:

```bash
export VERSION=1.2.0-SNAPSHOT
source env.sh build --skip-vault
unset MAVEN_ARGS
./mvnw clean package
```

Or use `VERSION=1.2.0-SNAPSHOT ./mvnw clean package` without changing the shell.

<!-- README-localenv.md.tpl:START -->
#### Local Development Runtime Environment

Use the `env.sh` script to initialize with the `local` mode to setup the environment to run your application locally on your development machine.

```bash
source env.sh local ...
```

Refer to [nr-polaris-docs](https://bcgov.github.io/nr-polaris-docs/#/LOCAL) for more information on how `env.sh` sets up the local development runtime environment and how to customize the environment.

<!-- Please add section showing how to run this application after the template marker -->

<!-- README-localenv.md.tpl:END -->
