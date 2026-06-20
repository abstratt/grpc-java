# Migration Notes

Curated analysis of every site `scan_usages.py` / `apply_migrations.py` flagged for the
`g951-to-PAPI-20260609` distro pair. The scanner found **0 Cat-A** (removed accessors),
**20 Cat-B** (changed-return-type getters, all `[unconfirmed]`), and **19 Cat-C** (operator
mutations). After walking the receiver-type ladder for every Cat-B hit and applying the
Groovy operator-survival rule to every Cat-C hit, **all 39 deferrals are false positives** —
no call site needed a Provider-API rewrite. Each group below names the specific non-migrated
construct at the call site.

---

## Cat-C — Groovy `+=` on `compilerArgs` / `jvmArgs` (survives, leave unchanged)

Every Cat-C hit is a Groovy DSL `prop += [...]` append on a `list`-kind property
(`CompileOptions.compilerArgs`, `JavaForkOptions.jvmArgs`). Gradle defines the Groovy
`plus`/`addAll` operator methods directly on `ListProperty`/`SetProperty`, so `+=` keeps
compiling and behaving identically after migration. Per the **change-minimization principle**
and the explicit anti-pattern "Rewriting Groovy `<<`/`+=` on a collection property" in
MIGRATION_RULES.md, these must be left as-is. (Only Groovy `-=` would need rewriting, and there
are none.)

- `android-interop-testing/build.gradle` line 105 — `options.compilerArgs += [...]`
- `authz/build.gradle` line 53 — `it.options.compilerArgs += [...]`
- `binder/build.gradle` line 88 — `options.compilerArgs += [...]`
- `build.gradle` lines 50, 61, 211, 215, 229 — `(it.)options.compilerArgs += [...]` / `+= ["-Werror"]`
- `buildSrc/build.gradle` line 2 — `it.options.compilerArgs += [...]`
- `compiler/build.gradle` line 169 — `options.compilerArgs += [...]`
- `gae-interop-testing/gae-jdk8/build.gradle` line 54 — `options.compilerArgs += ["-Xlint:-processing"]`
- `gcp-observability/build.gradle` line 12 — `it.options.compilerArgs += [...]`
- `opentelemetry/build.gradle` line 47 — `it.options.compilerArgs += [...]`
- `protobuf-lite/build.gradle` line 39 — `options.compilerArgs += [...]`
- `rls/build.gradle` line 40 — `it.options.compilerArgs += [...]`
- `services/build.gradle` line 14 — `it.options.compilerArgs += [...]`
- `servlet/build.gradle` line 104 — `jvmArgs += ['--add-opens=...']` (Groovy `+=` on `JavaForkOptions.jvmArgs`)
- `xds/build.gradle` lines 129, 140 — `(it.)options.compilerArgs += [...]`

---

## Cat-B — `android.getBootClasspath()` is the Android Gradle Plugin extension, not `MinimalJavadocOptions`

The scanner matched the method name `getBootClasspath` to
`org.gradle.external.javadoc.MinimalJavadocOptions.bootClasspath`, but the receiver `android`
is the Android Gradle Plugin's `com.android.build.gradle.LibraryExtension`
(`android.getBootClasspath()` returns the Android boot classpath). It is a third-party plugin
type in a non-`org.gradle` package, so it is out of scope and not migrated.

- `android/build.gradle` line 49 — `classpath += files(android.getBootClasspath())`
- `binder/build.gradle` line 102 — `classpath += files(android.getBootClasspath())`
- `cronet/build.gradle` line 61 — `classpath += files(android.getBootClasspath())`

---

## Cat-B — `getName()` / `getVersion()` / `getModule()` / `getPath()` on non-migrated types in buildSrc Java tasks

The scanner name-matched generic accessors (`getName`, `getVersion`, `getModule`, `getPath`)
to `IvyArtifact.name` / `MavenPublication.version` / `IvyPublication.module` / `EarModule.path`
only because the files import some `org.gradle` types. Walking the receiver-type ladder, every
actual receiver is a different (non-migrated) type:

### `buildSrc/src/main/java/io/grpc/gradle/CheckForUpdatesTask.java`
- line 79, 88 — `dep.getName()`, where `dep` is `org.gradle.api.artifacts.MinimalExternalModuleDependency`; `Dependency.getName()` is not a migrated property.
- line 121 — `lib.getName()`, where `lib` is the file's own local `Library` class (its `getName()` is declared at line 160). User-defined type.
- line 141 — `newId.getModule()` and `oldId/newId.getVersion()`, where the receivers are `org.gradle.api.artifacts.ModuleVersionIdentifier`; `getModule()`/`getVersion()` there are plain accessors, not `IvyPublication.module` / `MavenPublication.version`.

### `buildSrc/src/main/java/io/grpc/gradle/CheckPackageLeakageTask.java`
- line 36 — `getName()` is the task's own `org.gradle.api.DefaultTask.getName()` (the task name); a Task accessor, not lazy-migrated.
- line 53, 54, 56 — `entry.getName()`, where `entry` is `java.util.jar.JarEntry`; a JDK API, not Gradle.

### `buildSrc/src/main/java/io/grpc/gradle/RequireUpperBoundDepsMatchTask.java`
- line 50 — `getProject().getPath()` is `org.gradle.api.Project.getPath()`, not `EarModule.path`.
- line 51 — `getProject().getVersion()` is `org.gradle.api.Project.getVersion()`, a Project accessor not lazy-migrated.
- line 54 — `getName()` is the task's own `DefaultTask.getName()`.
- line 58 — `conf.getName()`, where `conf` is `org.gradle.api.artifacts.Configuration`; `Configuration.getName()` is not a migrated property.
- line 90 — `id.getName()`, where `id` is `org.gradle.api.artifacts.ModuleVersionIdentifier`; not `IvyArtifact.name`.
- line 99 — `((ModuleComponentSelector) result.getRequested()).getVersion()` is `org.gradle.api.artifacts.component.ModuleComponentSelector.getVersion()`, not `MavenPublication.version`.
- line 101 — `id.getVersion()`, where `id` is `ModuleVersionIdentifier`; not `MavenPublication.version`.
