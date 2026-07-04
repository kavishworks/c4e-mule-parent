# c4e-mule-parent

**C4E-governed parent POM** for MuleSoft applications. Defines the org-wide
testing standard **once**; every Mule app inherits it — no app copies the
coverage config.

## What it owns
- The `munit-maven-plugin` + coverage gate (inherited by all child apps)
- `dev` / `prod` profiles that make the coverage gate **environment-aware**
- Standard toolchain versions (Java 17, Mule 4.9.x, MUnit 3.7.x)
- Shared MUnit test dependencies and repositories

## How apps use it
```xml
<parent>
    <groupId>b427a410-6d5a-46ee-b765-cf8b0e67b394</groupId>
    <artifactId>c4e-mule-parent</artifactId>
    <version>1.0.0</version>
</parent>
```

## The environment-aware gate
```bash
mvn clean test -Pdev    # runs tests, reports coverage, NEVER blocks the build
mvn clean test -Pprod   # 80% coverage mandatory — build FAILS below it
```

Raise the bar? Change it here, publish a new version, apps adopt it by bumping
the `<parent>` version. No touching individual app POMs.

## Where this lives
This is **build infrastructure**, so it belongs in a Maven artifact repository
(Nexus / Artifactory / GitHub Packages) — **not** Anypoint Exchange, which is
for reusable *runtime* assets (APIs, connectors, fragments).
