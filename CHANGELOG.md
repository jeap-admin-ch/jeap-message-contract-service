# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres
to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

> - The Spring Boot 4 upgrade process happens on the `master` branch, with the goal of releasing Spring Boot 4 compatible versions of all jeap components in a single major release.

## [16.4.0] - 2026-12-31

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 44.6.1 → 44.7.0 (minor)

## [16.3.2] - 2026-12-31

### Changed
- Maven wrapper: use the script-only wrapper of maven-wrapper 3.4.0 without the `maven-wrapper.jar`

## [16.3.1] - 2026-12-30

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 44.6.0 → 44.6.1 (patch)

## [16.3.0] - 2026-12-30

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 44.5.0 → 44.6.0 (minor)

## [16.2.0] - 2026-12-30

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 44.2.0 → 44.5.0 (minor)

## [16.1.0] - 2026-12-23

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 44.1.0 → 44.2.0 (minor)

## [16.0.0] - 2026-12-22

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 43.4.0 → 44.1.0 (major)

## [15.3.0] - 2026-12-18

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 43.3.0 → 43.4.0 (minor)

## [15.2.0] - 2026-12-18

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 43.1.0 → 43.3.0 (minor)

## [15.1.0] - 2026-12-16

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 43.0.0 → 43.1.0 (minor)

## [15.0.0] - 2026-12-16

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 42.7.0 → 43.0.0 (major)

## [14.0.0] - 2026-12-13

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 42.6.0 → 42.7.0 (minor)
- **com.nimbusds:nimbus-jose-jwt**: 10.11 → 10.11.1 (patch)
- **org.eclipse.jgit:org.eclipse.jgit**: 7.8.1.202611041320-r → 8.0.0.202612020050-r (major)

## [13.3.0] - 2026-12-09

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 42.5.0 → 42.6.0 (minor)

## [13.2.0] - 2026-12-09

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 42.2.0 → 42.5.0 (minor)

## [13.1.0] - 2026-12-06

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 42.0.0 → 42.2.0 (minor)

## [13.0.0] - 2026-12-03

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.46.0 → 42.0.0 (major)

## [12.28.0] - 2026-12-02

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.45.1 → 41.46.0 (minor)

## [12.27.0] - 2026-12-02

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.44.0 → 41.45.1 (minor)
- **com.nimbusds:nimbus-jose-jwt**: 10.10 → 10.11 (minor)

## [12.26.0] - 2026-11-26

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.42.0 → 41.44.0 (minor)

## [12.25.0] - 2026-11-25

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.41.0 → 41.42.0 (minor)

## [12.24.0] - 2026-11-22

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.39.0 → 41.41.0 (minor)

## [12.23.0] - 2026-11-18

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.37.0 → 41.39.0 (minor)

## [12.22.0] - 2026-11-15

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.36.0 → 41.37.0 (minor)

## [12.21.0] - 2026-11-11

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.34.0 → 41.36.0 (minor)

## [12.20.0] - 2026-11-09

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.29.1 → 41.34.0 (minor)
- **org.eclipse.jgit:org.eclipse.jgit**: 7.8.0.202609011348-r → 7.8.1.202611041320-r (patch)

## [12.19.2] - 2026-11-01

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.29.0 → 41.29.1 (patch)

## [12.19.1] - 2026-10-29

### Security
- Fix CVE-2026-94029 (SNYK-JAVA-ORGAPACHESSHD-21715425, resource exhaustion in the SFTP v6 `check-file-name` / `check-file-handle` extension of `org.apache.sshd:sshd-sftp` 2.19.0) by removing the dependency on `org.eclipse.jgit:org.eclipse.jgit.ssh.apache`, which pulled in `sshd-sftp` and `sshd-osgi`. The repositories are cloned over HTTPS, so the SSH transport is not needed; `org.eclipse.jgit` itself is unchanged.

## [12.19.0] - 2026-10-28

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.27.0 → 41.29.0 (minor)

## [12.18.0] - 2026-10-27

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.25.0 → 41.27.0 (minor)

## [12.17.0] - 2026-10-27

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.23.0 → 41.25.0 (minor)

## [12.16.1] - 2026-10-26

- Update documentation

## [12.16.0] - 2026-10-21

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.21.0 → 41.23.0 (minor)

## [12.15.1] - 2026-10-21

### Fixed
- Renovate datasource requests no longer overload the database when Renovate queries many message types at once. New indexes support the lookup of the currently deployed contracts of a message type, and the lookup no longer loads the stored avro schemas of all deployed contracts. Schemas are loaded only for the contracts actually compared, and only if a newer candidate version exists.
- Version-status no longer rejects the whole snapshot with HTTP 503 when a single contract cannot be resolved. Contracts whose latest version cannot be determined (message type missing from the registry, no registry URL, invalid semantic version) are returned with `status: UNKNOWN` and `latestVersion: null`, and a warning naming app, version, message type, registry and reason is logged. All other contracts are still resolved.

### Changed
- The deployed contracts per message type and environment, the compared schemas and the message type registry data used to answer Renovate datasource requests are reused for `jeap.messagecontract.renovate.cache-ttl` (default 5 minutes), so a burst of Renovate requests no longer repeats the same database queries and registry reads. Within this time, new deployments and newly published message type versions may not yet be taken into account. Set the property to `0s` to disable the reuse.
- Message type registry clone and fetch operations time out after `messages.git-timeout` (default 3 minutes), so a hanging registry no longer blocks Renovate and version-status requests indefinitely. The timeout applies to each connect and network read, not to the total duration of an operation. A registry timeout is reported like any other registry outage with HTTP 503.
- Version-status entries contain a new `status` field (`UP_TO_DATE`, `OUTDATED`, `UNKNOWN`); `upToDate` is `true` only for `UP_TO_DATE`. HTTP 503 is now returned only if a message type registry cannot be read as a whole, and is logged as a warning instead of an error since consumers retain their previous snapshot and retry. Deploy jeap-governance-service 9.12.1 or later before this version, as older governance versions cannot store contracts without a latest version.

## [12.15.0] - 2026-10-18

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.20.0 → 41.21.0 (minor)

## [12.14.0] - 2026-10-14

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.19.0 → 41.20.0 (minor)

## [12.13.1] - 2026-10-13

### Fixed
- Remove a trailing semicolon from a test comment that Sonar incorrectly classified as commented-out code.

## [12.13.0] - 2026-10-12

### Changed
- Version-status returns HTTP 200 only for a complete snapshot, including `[]` when no contracts are deployed. Registry failures, missing message types and invalid version data now return HTTP 503 instead of silently omitting entries. Governance retains its previous snapshot through its existing HTTP error handling; legitimately empty snapshots clear it automatically, without configuration changes.
- Deployment registration always records the deployed application version, including versions without contracts and previously unknown applications, and returns HTTP 201. Previously, versions without contracts were ignored with HTTP 200, leaving obsolete contracts marked as deployed. No pipeline flag or additional request is required. Missing contract publication is treated as an empty contract set.
- Before upgrading, verify that deployment versions match the versions used for contract publication. Applications with mismatched versions now disappear from deployed-contract, version-status and compatibility views. The service logs a warning when a deployed version has no contracts while other versions of the application do.

## [12.12.0] - 2026-10-12

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.18.1 → 41.19.0 (minor)

## [12.11.0] - 2026-10-11

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.17.1 → 41.18.1 (minor)

## [12.10.1] - 2026-10-08

### Fixed
- The contract upload no longer rejects an uploaded avro schema whose namespace ends with a version suffix differing from the major version of the contract's message type version. Several message type registries use a `.v<n>` namespace for an api or domain generation unrelated to the message type version, so valid schemas were rejected.

## [12.10.0] - 2026-10-07

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.14.0 → 41.17.1 (minor)

## [12.9.0] - 2026-10-01

### Added
- The contract upload accepts the Avro schema of a message type in the new optional `schema` attribute. If the schema is provided in the upload, it is stored as is and the message type registry git repository is not accessed anymore for that contract. The uploaded schema must be the Avro record schema of the declared message type.
- The avro schema of a message type is no longer part of the contract upload log statement.

## [12.8.0] - 2026-10-01

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.13.0 → 41.14.0 (minor)

## [12.7.1] - 2026-09-30

### Fixed
- Preserve version statuses for valid message contracts when another referenced message type is missing or ambiguous in the same registry.

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.10.0 → 41.13.0 (minor)

## [12.7.0] - 2026-09-27

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.9.0 → 41.10.0 (minor)

## [12.6.0] - 2026-09-23

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.7.0 → 41.9.0 (minor)

## [12.5.0] - 2026-09-17

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.5.1 → 41.7.0 (minor)

## [12.4.1] - 2026-09-17

### Removed
- Removed the redundant `commons-io.version` property: it repeated the value `jeap-internal-spring-boot-parent` already sets. The two modules using commons-io now take the version from the parent's dependency management.
- Removed the explicit versions on `jeap-messaging-avro`, `-avro-compiler` and `-avro-validator`: all used the parent's own `${jeap-messaging.version}` for artifacts the parent already manages.

## [12.4.0] - 2026-09-17

### Dependencies
- **com.nimbusds:nimbus-jose-jwt**: 10.9.1 → 10.10 (minor)

## [12.3.0] - 2026-09-16

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.3.0 → 41.5.1 (minor)

## [12.2.0] - 2026-09-15

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.2.0 → 41.3.0 (minor)

## [12.1.0] - 2026-09-15

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 41.1.0 → 41.2.0 (minor)

## [12.0.0] - 2026-09-13

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 40.11.0 → 41.1.0 (major)

## [11.8.0] - 2026-09-09

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 40.9.2 → 40.11.0 (minor)
- **org.eclipse.jgit:org.eclipse.jgit**: 7.7.1.202607240634-r → 7.8.0.202609011348-r (minor)
- **org.eclipse.jgit:org.eclipse.jgit.ssh.apache**: 7.7.1.202607240634-r → 7.8.0.202609011348-r (minor)

## [11.7.0] - 2026-09-06

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 40.8.0 → 40.9.2 (minor)

## [11.6.0] - 2026-09-03

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 40.7.0 → 40.8.0 (minor)

## [11.5.0] - 2026-09-02

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 40.5.0 → 40.7.0 (minor)

## [11.4.0] - 2026-08-28

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 40.4.0 → 40.5.0 (minor)

## [11.3.0] - 2026-08-28

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 40.2.0 → 40.4.0 (minor)

## [11.2.0] - 2026-08-26

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 40.1.0 → 40.2.0 (minor)

## [11.1.0] - 2026-08-24

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 40.0.0 → 40.1.0 (minor)

## [11.0.0] - 2026-08-21

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 39.5.0 → 40.0.0 (major)

## [10.2.0] - 2026-08-19

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 39.0.1 → 39.5.0 (minor)

## [10.1.2] - 2026-08-18

### Changed
- The message version status endpoint now checks the registry default branch and skips unavailable version information with a warning.

## [10.1.1] - 2026-08-17

### Changed
- Consolidated semantic-version parsing used by contract status and Renovate compatibility checks.

## [10.1.0] - 2026-08-17

### Changed
- Added a read-authenticated endpoint that reports whether deployed contracts use the latest registry message versions.

## [10.0.0] - 2026-08-16

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 38.6.0 → 39.0.1 (major)

## [9.4.0] - 2026-08-13

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 38.3.0 → 38.6.0 (minor)

## [9.3.0] - 2026-08-11

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 38.2.0 → 38.3.0 (minor)

## [9.2.0] - 2026-08-10

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 38.1.0 → 38.2.0 (minor)

## [9.1.0] - 2026-08-05

### Dependencies
- Updated dependencies

## [9.0.1] - 2026-08-02

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 38.0.0 → 38.0.1 (patch)

## [9.0.0] - 2026-07-29

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 37.6.0 → 38.0.0 (major)

## [8.4.0] - 2026-07-27

### Added

- Added the read-only `GET /api/renovate/message-types/{packageName}` datasource endpoint for returning newer
  message-type versions that are compatible with currently deployed contracts.
- Added global and application-specific compatibility modes with selectable deployment environments. Application-specific
  checks use the deployed application's role and topic to validate candidates against opposite-role counterparts.
- Added candidate discovery from Maven coordinates and immutable message-type registry snapshots, including support for
  canonical `definingSystem` and legacy event descriptor fields.
- Added configurable `messagecontract-read` users for compatibility queries. Expected incompatibilities and missing
  contract data return an empty release list, while registry infrastructure failures return HTTP 503.
- Added documentation for the Renovate integration, configuration, API behavior, and local verification.

### Tests

- Added domain compatibility, HTTP security and validation, registry snapshot, and persistence query coverage.

## [8.3.0] - 2026-07-26

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 37.4.0 → 37.6.0 (minor)
- **org.eclipse.jgit:org.eclipse.jgit**: 7.7.0.202606012155-r → 7.7.1.202607240634-r (patch)
- **org.eclipse.jgit:org.eclipse.jgit.ssh.apache**: 7.7.0.202606012155-r → 7.7.1.202607240634-r (patch)

## [8.2.0] - 2026-07-23

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 37.2.0 → 37.4.0 (minor)

## [8.1.0] - 2026-07-22

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 37.0.0 → 37.2.0 (minor)

## [8.0.0] - 2026-07-21

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 36.10.0 → 37.0.0 (major)

## [7.5.0] - 2026-07-18

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 36.9.0 → 36.10.0 (minor)

## [7.4.0] - 2026-07-15

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 36.7.0 → 36.9.0 (minor)

## [7.3.0] - 2026-07-13

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 36.3.1 → 36.7.0 (minor)

## [7.2.0] - 2026-07-08

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 36.2.0 → 36.3.1 (minor)

## [7.1.0] - 2026-07-06

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 36.1.0 → 36.2.0 (minor)

## [7.0.1] - 2026-07-01

### Fixed

- Add missing `test` scope to the `spring-boot-starter-data-jpa-test` dependency in `jeap-message-contract-persistence`

## [7.0.0] - 2026-06-30

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 35.11.1 → 36.1.0 (major)

## [6.5.0] - 2026-06-29

### Dependencies
- **ch.admin.bit.jeap:jeap-spring-boot-parent**: 35.11.0 → 35.11.1 (patch)
- **org.eclipse.jgit:org.eclipse.jgit**: 7.6.0.202603022253-r → 7.7.0.202606012155-r (minor)
- **org.eclipse.jgit:org.eclipse.jgit.ssh.apache**: 7.6.0.202603022253-r → 7.7.0.202606012155-r (minor)

## [6.4.0] - 2026-06-23

### Changed

- Update parent from 35.6.0 to 35.11.0

## [6.3.1] - 2026-06-16

### Fixed

- Sonar issues
- Deprecated spring boot starter

## [6.3.0] - 2026-06-12

### Changed

- Update parent from 35.3.0 to 35.6.0

## [6.2.0] - 2026-06-04

### Changed

- Update parent from 35.0.0 to 35.3.0
- update nimbus-jose-jwt from 10.9 to 10.9.1

## [6.1.0] - 2026-05-29

### Added

- Local reference repository cache for configured message type registries. Refreshed on startup and on a
  configurable cron (default `0 0 1 * * *`); per-request worktrees share its objects via JGit alternates and
  copy refs directly from it, so requests against a fresh cache hit zero network round-trips. Configured via
  `messages.repository-cache.{enabled,directory,refresh-cron}`.
- Upgraded JGit from 7.4.0 to 7.6.0.

## [6.0.0] - 2026-05-28

### Changed

- Official release with spring boot 4
- Use shallow clone and per-checkout fetch when loading message type registries, reducing data transferred from the git
  remote
- Fix duplicate errors when uploading multiple contracts

## [4.26.0] - 2026-04-16

### Changed

- Update parent from 33.2.0 to 33.3.0

## [4.25.0] - 2026-04-13

### Changed

- Update parent from 33.1.1 to 33.2.0

## [4.24.0] - 2026-04-09

### Changed

- Update parent from 33.1.0 to 33.1.1

## [4.23.0] - 2026-04-09

### Changed

- Update parent from 33.0.0 to 33.1.0

## [4.22.0] - 2026-04-02

### Changed

- Update parent from 32.0.0 to 33.0.0

## [4.21.0] - 2026-03-31

### Changed

- Update parent from 31.5.0 to 32.0.0

## [4.20.0] - 2026-03-26

### Changed

- Update parent from 31.4.0 to 31.5.0

## [4.19.0] - 2026-03-23

### Changed

- Update parent from 31.0.0 to 31.4.0

## [4.18.0] - 2026-03-12

### Changed

- Update parent from 30.20.0 to 31.0.0

## [4.17.0] - 2026-03-10

### Changed

- Update parent from 30.19.0 to 30.20.0

## [4.16.0] - 2026-03-05

### Changed

- Update parent from 30.18.0 to 30.19.0

## [4.15.0] - 2026-03-02

### Changed

- Update parent from 30.15.0 to 30.18.0

## [4.14.0] - 2026-01-28

### Changed

- Update parent from 30.14.0 to 30.15.0

## [4.13.0] - 2026-01-26

### Changed

- Update parent from 30.8.0 to 30.14.0

## [4.12.0] - 2026-01-15

### Changed

- Update parent from 30.7.0 to 30.8.0
- update commons-io from 2.20.0 to 2.21.0

## [4.11.0] - 2026-01-07

### Changed

- Update parent from 30.6.0 to 30.7.0

## [4.10.0] - 2025-12-23

### Changed

- Update parent from 30.5.0 to 30.6.0

## [4.9.0] - 2025-12-19

### Changed

- Update parent from 30.4.0 to 30.5.0

## [4.8.0] - 2025-12-17

### Changed

- Update parent from 30.3.0 to 30.4.0

## [4.7.0] - 2025-12-16

### Changed

- Update parent from 30.2.0 to 30.3.0

## [4.6.0] - 2025-12-08

### Changed

- Update parent from 30.1.0 to 30.2.0

## [4.5.0] - 2025-12-05

### Changed

- Update parent from 30.0.0 to 30.1.0

## [4.4.0] - 2025-12-03

### Changed

- Update parent from 29.4.0 to 30.0.0

## [4.3.0] - 2025-12-02

### Changed

- Update parent from 29.2.0 to 29.4.0

## [4.2.0] - 2025-11-28

### Changed

- Update parent from 28.3.0 to 29.2.0

## [4.1.0] - 2025-11-14

### Changed

- Update parent from 27.4.0 to 28.3.0

## [4.0.1] - 2025-11-07

### Changed

- Remove webflux test dependencies

## [4.0.0] - 2025-11-06

### Changed

-  Breaking Change
    - **Removed** the PostgreSQL `afterMigrate` script (previously required only for Cloud Foundry).
    - **Updated** Flyway migration path to `db/migration`.
    - **Cloud Foundry deployments are no longer supported** starting with this version.

## [3.45.0] - 2025-10-03

### Changed

- Update parent from 27.3.0 to 27.4.0
- update commons-io from 2.19.0 to 2.20.0

## [3.44.0] - 2025-09-29

### Changed

- Update parent from 27.2.0 to 27.3.0

## [3.43.0] - 2025-09-19

### Changed

- Update parent from 27.1.1 to 27.2.0

## [3.42.0] - 2025-09-11

### Changed

- Update parent from 26.76.0 to 27.1.1

## [3.41.0] - 2025-09-10

### Changed

- Add support for GitHub repositories, including authentication with GitHub App.

## [3.40.0] - 2025-09-02

### Changed

- Update parent from 26.75.1 to 26.76.0

## [3.39.0] - 2025-08-29

### Changed

- Update parent from 26.74.0 to 26.75.1

## [3.38.0] - 2025-08-26

### Changed

- Update parent from 26.72.0 to 26.74.0

## [3.37.0] - 2025-08-05

### Changed

- Update parent from 26.71.0 to 26.72.0

## [3.36.0] - 2025-07-25

### Changed

- Update parent from 26.68.0 to 26.71.0

## [3.35.0] - 2025-07-08

### Changed

- Update parent from 26.67.0 to 26.68.0

## [3.34.0] - 2025-07-04

### Changed

- Update parent from 26.61.0 to 26.67.0
- update commons-io from 2.18.0 to 2.19.0

## [3.33.0] - 2025-06-17

### Changed

- Update parent from 26.57.0 to 26.61.0

## [3.32.0] - 2025-06-13

### Changed

- Update parent from 26.55.0 to 26.57.0

## [3.31.0] - 2025-06-06

### Changed

- Update parent from 26.43.2 to 26.55.0

## [3.30.0] - 2025-04-15

### Changed

- Update parent from 26.42.0 to 26.43.2

## [3.29.0] - 2025-04-01

### Changed

- Update parent from 26.33.0 to 26.42.0

## [3.28.0] - 2025-03-06

### Changed

- Update parent from 26.24.2 to 26.33.0

## [3.27.0] - 2025-02-13

### Changed

- Update parent from 26.23.0 to 26.24.2
- Disable license plugins for service instances

## [3.26.0] - 2025-02-10

### Changed

- Update parent from 26.22.3 to 26.23.0
- Publish to maven central

## [3.25.0] - 2025-02-03

### Changed

- Prepare repository for Open Source distribution

## [3.24.0] - 2025-01-20

### Changed

- Users with the role 'messagecontract-contract-upload' can also check the compatibility of deployments

## [3.23.0] - 2025-01-14

### Changed

- Added the module jeap-message-contract-service-instance which will instantiate an MCS instance when used as parent project.
- Update parent from 26.21.1 to 26.22.3

## [3.22.0] - 2024-12-19

### Changed

- Update parent from 26.14.0 to 26.21.1

## [3.21.1] - 2024-10-31

### Changed

- Update parent from 26.5.0 to 26.14.0
- Narrowed dependencies to jeap-messaging, avoid dependency on jeap-messaging maven plugin 

## [3.21.0] - 2024-10-31

### Changed

- Update parent from 26.4.0 to 26.5.0

## [3.20.0] - 2024-10-17

### Changed

- Update parent from 26.3.0 to 26.4.0

## [3.19.0] - 2024-09-20

### Changed

- Update parent from 26.0.0 to 26.3.0

## [3.18.0] - 2024-09-06

### Changed

- Update parent from 25.4.0 to 26.0.0

## [3.17.0] - 2024-08-27

### Changed

- Add a transactionId to the message contract to support projects uploading contracts from different modules

## [3.16.0] - 2024-08-22

### Changed

- Update parent from 25.1.0 to 25.4.0

## [3.15.0] - 2024-07-16

### Changed

- Update parent from 24.5.0 to 25.1.0

## [3.14.0] - 2024-07-16

### Changed

- Update parent from 23.20.0 to 24.5.0, which includes upgrade to Spring Boot 3.3.1

## [3.13.0] - 2024-06-10

### Changed

- Remove spring MVC views listing all contracts/deployments (only for debugging & they might use too much memory)
- Avoid loading avro schema column from database when not necessary

## [3.12.2] - 2024-06-03

### Fixed

- Fix unique constraint violation due to missing flush after delete / before insert

## [3.12.1] - 2024-04-04

### Changed

- Update parent from 23.12.0 to 23.13.0
- Users with the role 'messagecontract-contract-upload' can also register deployments

## [3.12.0] - 2024-03-28

### Changed

- Update parent from 23.10.4 to 23.12.0

## [3.11.0] - 2024-03-20

### Changed

- It is now possible to configure multiple users with the role 'messagecontract-contract-upload' 
- Breaking Change: updated configuration of users in WebSecurityConfig

## [3.10.0] - 2024-03-14

### Changed

- Update parent from 23.0.0 to 23.10.4

## [3.9.0] - 2024-02-05

### Changed

- Update parent from 22.5.0 to 23.0.0

## [3.8.1] - 2024-02-01

### Changed

- Increased logged information on errors in RestControllerExceptionHandler

## [3.8.0] - 2024-01-25

### Changed

- Update parent from 22.2.3 to 22.5.0

## [3.7.0] - 2024-01-23

### Changed

- Update parent from 22.1.0 to 22.2.3

## [3.6.0] - 2024-01-16

### Changed

- Update parent from 22.0.0 to 22.1.0

## [3.5.0] - 2024-01-09

### Changed

- Update parent from 21.2.0 to 22.0.0

## [3.4.0] - 2023-12-15

### Changed

- Update parent from 21.0.0 to 21.2.0

## [3.3.0] - 2023-11-22

### Changed

- Update parent from 20.6.0 to 21.0.0

## [3.2.0] - 2023-10-30

### Changed

- Updated links and information in OpenApi configuration
 
## [3.1.0] - 2023-09-22

### Changed

- Update parent from 20.0.3 to 20.6.0
- Added new delete deployment endpoint

## [3.0.2] - 2023-09-01

### Changed

- Return incompatible schema fragments in compatibility error message

## [3.0.1] - 2023-08-25

### Changed

- Set spring.jpa.properties.hibernate.timezone.default_storage=NORMALIZE

## [3.0.0] - 2023-08-23

### Changed

- Update parent from 19.17.0 to 20.0.0
- Spring Boot 3 migration

## [2.13.0] - 2023-08-09

### Changed

- Update parent from 19.16.1 to 19.17.0

## [2.12.0] - 2023-08-08

### Changed

- Update parent from 19.12.1 to 19.16.1

## [2.11.0] - 2023-05-30

### Changed

- Update parent from 19.10.1 to 19.12.1

## [2.10.0] - 2023-05-02

### Changed

- Added encryption key id field to message contracts.

## [2.9.0] - 2023-04-21

### Changed

- Update parent from 19.2.0 to 19.10.1

## [2.8.0] - 2023-02-21

### Changed

- Update parent from 19.0.0 to 19.2.0

## [2.7.0] - 2023-02-07

### Changed

- Update parent to 19.0.0
- The deleted flag of the message contract added in all requests (deleted message contracts are no longer valid)

## [2.6.0] - 2022-12-23

### Added

- Query parameter for retrieving contracts by environment 

## [2.5.1] - 2022-12-15

### Changed

- Improved error message in case of incompatibilities

## [2.5.0] - 2022-11-17

### Added

- View showing latest deployments per environment

### Fixed

- Clone message type repository only once when multiple contracts are uploaded

## [2.4.0] - 2022-11-10

### Added

- Compatibility check API (can-i-deploy, based on consumer/producer schema compatibility)

## [2.3.0] - 2022-11-04

### Added

- Message type schema import

## [2.2.0] - 2022-10-31

### Changed

- Update parent from 18.0.2 to 18.2.0

## [2.1.0] - 2022-10-13

### Changed

- Update parent from 18.0.0 to 18.0.2 
- Refactoring rest apis (returns 201 instead 200)
- Save deployments only when both appName and appVersion are known

## [2.0.0] - 2022-10-07

### Changed

- Update parent from 17.3.0 to 18.0.0 (spring boot 2.7)

### Added

- Add new Deployment entity to store deployment information

## [1.3.0] - 2022-09-21

### Changed

- Update parent from 17.2.2 to 17.3.0

## [1.2.0] - 2022-09-13

### Changed

- Update parent from 17.2.0 to 17.2.2

## [1.1.0] - 2022-09-01

### Added

- HTML listing of contracts
- Use PUT for contract upload

## [1.0.0] - 2022-08-31

### Added

- Initial revision
