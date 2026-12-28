# PRAXO-CORE for Kotlin

PRAXO-CORE (also written praxocore) is an embeddable, MIT-licensed agent framework. Kotlin consumes the Java Core classes. This is a sample, not an independent contract implementation. Sample source version `0.11.0` is bound to `SPEC_VERSION` `0.4.0` and `java/v0.28.0`; no separate package is published.

## At a glance

| Field | Value |
| --- | --- |
| Type | Sample (JVM) (sample only; no independent Core) |
| Host Framework Implementation | [Java Core](https://github.com/axisvela/praxo-core-java) |
| Host package | `com.axisvela:praxo-core` |
| Host install/use | `Maven: com.axisvela:praxo-core` |
| Host Gradle | `implementation("com.axisvela:praxo-core:0.20.0")` |
| Host documentation | https://axisvela.github.io/praxo-core/languages/java/ |
| Sample source tag | [`kotlin/v0.11.0`](https://github.com/axisvela/praxo-core/tree/kotlin/v0.11.0) |
| Current sample version | `0.11.0` |
| Contract | `SPEC_VERSION` `0.4.0` |
| Registry publication | not published (sample only) |
| Documentation | https://axisvela.github.io/praxo-core/languages/kotlin/ |
| License | MIT |

## Highlights

- Host Core: [Java repository](https://github.com/axisvela/praxo-core-java) · [Java documentation](https://axisvela.github.io/praxo-core/languages/java/) · package `com.axisvela:praxo-core`
- Sample mirror: [axisvela/praxo-core-kotlin](https://github.com/axisvela/praxo-core-kotlin) (tutorials, examples, and reference applications)
- [`examples/`](https://github.com/axisvela/praxo-core/blob/main/language/kotlin/examples/): runnable sample and README.

## Quick start

This repository contains sample tutorials, examples, and reference applications for **Kotlin** over the [Java Core](https://github.com/axisvela/praxo-core-java). The host Core is not vendored here; install or check out the host package/repository first:

- Host package: `com.axisvela:praxo-core`
- Host install/use: `Maven: com.axisvela:praxo-core`
- Host repository: https://github.com/axisvela/praxo-core-java
- Host documentation: https://axisvela.github.io/praxo-core/languages/java/
- Host Gradle (Kotlin DSL): `implementation("com.axisvela:praxo-core:0.20.0")`
- Host Gradle (Groovy DSL): `implementation 'com.axisvela:praxo-core:0.20.0'`
- Host built source release JAR before Maven Central publication: [`praxo-core-0.27.0.jar`](https://github.com/axisvela/praxo-core/releases/tag/java/v0.27.0) (`implementation(files("libs/praxo-core-0.27.0.jar"))`)

Sample instructions live in [`language/kotlin/README.md`](language/kotlin/README.md) and [`language/kotlin/examples/README.md`](language/kotlin/examples/README.md). Those commands use canonical monorepo paths; in this standalone sample mirror, use the host Core checkout or package and adapt the import/classpath as documented by the host Core.

Canonical sample command (from a monorepo checkout):

```bash
# Compile the Java Core first.
find language/java/src/main/java -name '*.java' > java-sources.txt
javac -d language/java/build/classes @java-sources.txt

# Then compile and run the Kotlin sample.
kotlinc -cp language/java/build/classes -include-runtime -d language/kotlin/examples/sample.jar language/kotlin/examples/sample.kt
java -cp language/kotlin/examples/sample.jar:language/java/build/classes SampleKt
```

## Examples

Examples live under [`language/kotlin/examples`](language/kotlin/examples).

| Entry | What it shows |
| --- | --- |
| [examples guide](language/kotlin/examples/README.md) | Kotlin consumes the Java Core; it is a sample, not a second contract implementation. The sample runs on the JVM. |
| [sample.kt](language/kotlin/examples/sample.kt) | Runnable governed allow/deny sample source. |

## Scenario Tutorials

No language-specific `Tutorial/` slices are recorded for Kotlin yet. Use the host Core examples and the shared tutorial catalog:

- [Java representative chain](https://github.com/axisvela/praxo-core-java/tree/main/language/java/examples/representative-chain)
- [Java advanced delegation](https://github.com/axisvela/praxo-core-java/tree/main/language/java/examples/advanced-delegation)
- [Host Core examples](https://github.com/axisvela/praxo-core-java/tree/main/language/java/examples)
- [Tutorial Plan](https://axisvela.github.io/praxo-core/getting-started/tutorial-plan/)
- [100 candidate agent scenarios](https://axisvela.github.io/praxo-core/getting-started/agent-scenarios/)
- [Tutorial Catalog](https://axisvela.github.io/praxo-core/getting-started/tutorial-catalog/)

## Reference Applications

Reference application sources live under `language/kotlin/application`. See each README for implementation scope and validation status.

| Path | What it shows |
| --- | --- |
| [application](language/kotlin/application) | - [field-service-review](https://github.com/axisvela/praxo-core/blob/main/language/kotlin/application/field-service-review): review-only field service inspection Q&A and action drafts; dispatch denied. |
| [field-service-review](language/kotlin/application/field-service-review) | A Kotlin/JVM Android host example over the Java Core. The agent reads an application-owned inspection, answers a technician question, and drafts a review-only field action. Dispatch and work-order execution stay outside the agent path. |

## Boundaries

Reference application source is not end-to-end portfolio acceptance; follow each README's scope and evidence.
Kotlin is a sample-only usage of the Java Core, not an independent Core implementation or separate package. Policy, tool-scope, approval, and execution controls are inherited from the host Core.
PRAXO-CORE is not a hosted model, workflow engine, identity provider, or safety controller. Do not infer exactly-once execution, complete sandbox isolation, production security certification, live-provider behavior, or physical safety from this sample.

## Community

- X: <https://x.com/axisvela>
- Weibo: <https://weibo.com/u/1936025761>
- LinkedIn: <https://www.linkedin.com/company/axisvela/>
- Facebook: <https://www.facebook.com/profile.php?id=61596905732406>
- YouTube: <https://www.youtube.com/@axisvela>
- Discord: <https://discord.com/channels/1575163993767809064/1575164343148875977>
- GitHub Discussions: <https://github.com/axisvela/praxo-core/discussions>
- GitHub Issues: <https://github.com/axisvela/praxo-core/issues>
- Documentation: <https://axisvela.github.io/praxo-core/>
- Architect: <https://axisvela.architect.pub>

## Repository layout

- `language/kotlin/README.md` - sample overview and host boundary
- `language/kotlin/examples/` - runnable sample sources and examples README
- `language/kotlin/application/` - reference application sources when recorded
- `LICENSE` - MIT license
- Host Core source is linked, not vendored here

## Canonical source

- Canonical source: https://github.com/axisvela/praxo-core/tree/main/language/kotlin
- Host Framework Implementation: https://github.com/axisvela/praxo-core-java
- Host documentation: https://axisvela.github.io/praxo-core/languages/java/
- Mirror repository: https://github.com/axisvela/praxo-core-kotlin
- Release index: https://axisvela.github.io/praxo-core/languages/registry-status/

This repository is a sample-only discovery mirror of the canonical Kotlin tutorials, examples, and reference applications. The monorepo remains the canonical source of truth; the host Core source remains in its dedicated repository. The mirror's `main` branch tracks current source, not a release snapshot. Source tags refer to the canonical monorepo and are not necessarily present in this mirror; syncing the branch does not publish mirror tags or registry packages.

MIT licensed.
