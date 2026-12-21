## 0.1.16
- Update Jackson to 2.23.1. It fixes CVE-2026-91776 and CVE-2026-91777 in jackson-databind and GHSA-7hhh-6rmp-j9qf and GHSA-p6pp-m3f8-5c89 in jackson-core (all in 2.22.2, which 0.1.15 ships with), plus CVE-2026-142546, GHSA-268j-6pjg-73vh and CVE-2026-142547 (fixed in 2.23.1)
- Update Kotlin to 2.5.0, kotlinx-coroutines to 1.11.0, OkHttp to 5.5.1 and other dependencies

## 0.1.15
- Support Git worktrees
- Make the Develocity plugin optional
- Handle Maven metadata without a release version
- Authenticate repository reads when a bearer token is configured
- Declare configuration cache and Isolated Projects support

## 0.1.14
- Allow configuring Spotlight in settings scripts while Artifact Swap defers plugin application
- Update Spotlight to 1.8.0

## 0.1.13
- Support Gradle Isolated Projects and configuration cache during module selection
- Update to Gradle 9.7.1 and Kotlin 2.4.20
- Remove protos downloader integration
- Update spotlight

## 0.1.12
- Allow configuring maven local directory via gradle.properties
- Expose mavenLocalDirectory through tooling model to IDE plugin
- Add a local publishing option for BOM for easier debugging/testing
- Fix uncommitted change detection missing untracked files
- Add end-to-end functional tests
- Update spotlight

## 0.1.11
- Add GradleBuildFileInspectionSuppressor to hide IDE warnings about unknown project accessors caused by swapping their project references
- Update spotlight
- Require spotlight be present, use compileOnly dependency on it

## 0.1.10
- Add IDE plugin to support navigation in projects with swapped artifacts
- Require local protos to be explicitly enabled
- Add Develocity integration

## 0.1.9
- More aggressive timeouts and retries in artifactory client
- Update spotlight version

## 0.1.8
- Move publish plugin to a new artifact to support projects with classpath issues
- Add SocketTimeoutException retries with a backoff

## 0.1.7
- Force configure spotlight to work around Gradle nested callback issue
- Fix finding project to swap from artifact id (allprojects scope issue)
- Improve ProjectAccessorDelegate to handle missing property and method calls

## 0.1.6
- Add DSL handler for enabling/disabling artifact swapping

## 0.1.5
- Add support for KTS buildscripts with project() override handling
- Add support for generated project accessors in Groovy buildscripts
- Fix registration of BOM service
- Fix origin/ prefix being applied incorrectly when comparing shared commits
- Read artifact group from config in LocalArtifactRepository
- Add default logger for eventstream

## 0.1.4
- Add module selection via Spotlight and/or `ArtifactSwapModuleSelector`
- Improve handling of android library publishing by considering flavors
- Make branch name for publishing/reading BOM versions a configuration option
- Add support for reading artifactory password from token file
- Migrate publish configs from `square.*` to `artifactswap.*` naming
- Add replacement property names for publish plugin
- Support publishing to localhost without https

## 0.1.3
- Update plugins to support module selection based on present artifacts
- Additional cleanup of configuration names from old internal values

## 0.1.2
* Fix secondary repo configuration value was unused

## 0.1.1
* Fix publication of android libraries

## 0.1.0
* Prototype release
