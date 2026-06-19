# Migration Notes

All sites flagged by `scan_usages.py` for distro pair `g94-to-PAPI-20260204` were reviewed against
`migration-reference/distro-pairs/g94-to-PAPI-20260204/migration-data.json` and
`migration-reference/MIGRATION_RULES.md`. **None require a rewrite.** Every hit is either a
Groovy operator that survives migration, or a method-name collision on a non-Gradle receiver type.
No removed setter, no rewrite-requiring accessor, and no `prop = value` against a migrated lazy
property appears in any build script or buildSrc source. `apply_migrations.py` applied 0 rewrites.

The sites are grouped below by the single root cause that makes each group a false positive.

## Group 1 — Groovy `+=` on a `ListProperty` survives migration (Cat-C, all `.gradle`)

`CompileOptions.compilerArgs` and `JavaForkOptions.jvmArgs` are both `kind=list` (now `ListProperty`).
Per **MIGRATION_RULES.md → "Groovy DSL is different — `<<` and `+=` survive on collection
properties; do NOT rewrite them"** and the anti-pattern **"Rewriting Groovy `<<` / `+=` on a
collection property"**, `prop += [...]` keeps compiling and behaving identically in Groovy DSL
(Gradle defines `plus`/`addAll` directly on `ListProperty`/`SetProperty` for Groovy). Rewriting these
to `.addAll(...)` would be the exact churn the change-minimization principle forbids. Left unchanged:

- `android-interop-testing/build.gradle` line 105 — `options.compilerArgs += [...]` (also in a
  `skipAndroid`-gated module; not configured in this build)
- `authz/build.gradle` line 53 — `it.options.compilerArgs += [...]`
- `binder/build.gradle` line 88 — `options.compilerArgs += [...]` (also `skipAndroid`-gated)
- `build.gradle` lines 50, 61, 211, 215, 229 — `it.options.compilerArgs += [...]` / `+= ["-Werror"]`
- `buildSrc/build.gradle` line 2 — `it.options.compilerArgs += [...]`
- `compiler/build.gradle` line 169 — `options.compilerArgs += [...]`
- `gae-interop-testing/gae-jdk8/build.gradle` line 54 — `options.compilerArgs += ["-Xlint:-processing"]`
  (also in the `skipAndroid`-gated GAE module; not configured in this build)
- `gcp-observability/build.gradle` line 12 — `it.options.compilerArgs += [...]`
- `opentelemetry/build.gradle` line 47 — `it.options.compilerArgs += [...]`
- `protobuf-lite/build.gradle` line 39 — `options.compilerArgs += [...]`
- `rls/build.gradle` line 40 — `it.options.compilerArgs += [...]`
- `services/build.gradle` line 14 — `it.options.compilerArgs += [...]`
- `servlet/build.gradle` line 104 — `jvmArgs += [...]` on a `Test` task's `JavaForkOptions.jvmArgs`
- `xds/build.gradle` lines 129, 140 — `options.compilerArgs += [...]`

## Group 2 — `classpath += files(android.getBootClasspath())` (Cat-B, `.gradle`)

The scanner mapped `getBootClasspath()` to `MinimalJavadocOptions.bootClasspath`, but the receiver
`android` is the Android Gradle Plugin's `com.android` extension (`android.getBootClasspath()` returns
a plain `List`/`FileCollection` from AGP, not a Gradle `MinimalJavadocOptions`). The surrounding
`classpath += files(...)` is also a Groovy `+=` append (see Group 1). All three sites are additionally
inside `skipAndroid`-gated modules that are not configured in this build:

- `android/build.gradle` line 49
- `binder/build.gradle` line 102
- `cronet/build.gradle` line 61

## Group 3 — `setIncludes(...)` on an Android source set, not Jacoco (Cat-A, `.gradle`)

- `android-interop-testing/build.gradle` line 18 — `setIncludes([...])` is called on the
  `android { sourceSets { main { java { ... } } } }` source-directory-set (AGP `AndroidSourceSet`'s
  filterable `java` block), not on `JacocoTaskExtension`. The scanner matched purely on the method
  name `setIncludes`. The module is also `skipAndroid`-gated and not configured in this build.

## Group 4 — `getName()` / `getVersion()` / `getModule()` / `getPath()` on non-Gradle-property types (Cat-B, buildSrc Java)

These getters resolve to JDK types, dependency-model value objects, or `Task`/`Project` methods whose
return types did **not** migrate to providers — they are name collisions with migrated publishing
properties (`IvyArtifact.name`, `MavenPublication.version`, `IvyPublication.module`, `EarModule.path`),
none of which is the actual receiver here.

`buildSrc/src/main/java/io/grpc/gradle/CheckForUpdatesTask.java`:
- lines 79, 88 — `dep.getName()` on `org.gradle.api.artifacts.MinimalExternalModuleDependency` (returns `String`)
- line 121 — `lib.getName()` on the file-local `Library` class
- line 141 — `newId.getModule()` / `oldId.getVersion()` / `newId.getVersion()` on
  `org.gradle.api.artifacts.ModuleVersionIdentifier` (returns `ModuleIdentifier` / `String`)

`buildSrc/src/main/java/io/grpc/gradle/CheckPackageLeakageTask.java`:
- line 36 — bare `getName()` is `org.gradle.api.Task.getName()` (returns `String`)
- lines 53, 54, 56 — `entry.getName()` on `java.util.jar.JarEntry` (JDK API)

`buildSrc/src/main/java/io/grpc/gradle/RequireUpperBoundDepsMatchTask.java`:
- line 50 — `getProject().getPath()` is `org.gradle.api.Project.getPath()` (returns `String`)
- lines 51, 99, 101 — `getProject().getVersion()` is `Project.getVersion()` (returns `Object`);
  `((ModuleComponentSelector) result.getRequested()).getVersion()` and `id.getVersion()` are
  `org.gradle.api.artifacts.component.ModuleComponentSelector` / `ModuleVersionIdentifier` (return `String`)
- line 54 — bare `getName()` is `org.gradle.api.Task.getName()` (returns `String`)
- line 58 — `conf.getName()` on `org.gradle.api.artifacts.Configuration` (returns `String`)
- line 90 — `id.getName()` on `org.gradle.api.artifacts.ModuleVersionIdentifier` (returns `String`)
