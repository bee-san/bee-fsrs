# bee-fsrs

[![Discord](https://img.shields.io/discord/754001738184392704?logo=discord&label=Discord)](https://characterdictionary.tokyo/discord)

FSRS spaced-repetition memory mathematics for the JVM, in Kotlin.

Dependency-free apart from the Kotlin stdlib, with no clock and no I/O. Elapsed time is
an input, so every result is deterministic and reproducible — which is what makes a
stored schedule auditable years later.

```kotlin
val engine = Fsrs7Engine.latestDefault()

val first = engine.initialState(FsrsRating.GOOD)

val result = engine.review(
    Fsrs7ReviewInput(
        previousState = first,
        rating = FsrsRating.GOOD,
        elapsedDays = 3.0,           // fractional: ten minutes is 0.00694
        desiredRetention = 0.9,
        maximumIntervalDays = 36_500.0,
    ),
)

result.nextIntervalDays   // fractional days until it is due again
result.nextState          // stability and difficulty to store
result.retrievability     // probability of recall at review time
```

For the older 21-parameter revision, `FsrsEngine` has the same shape with whole-day
`elapsedDays` and an `Int` interval. Both are supported; see below for which to pick.

## Which algorithms this is

**Two of them, side by side.**

| | `FsrsEngine` | `Fsrs7Engine` |
|---|---|---|
| Revision | FSRS-6.x | FSRS-7 |
| Parameters | 21 | 35 |
| Intervals | integer days | **fractional days** |
| Forgetting curve | single power law | **two power laws**, blended by stability |
| Same-day reviews | separate branch below one day | **continuous blend** |
| Ported from | [`py-fsrs`](https://github.com/open-spaced-repetition/py-fsrs) `v6.3.1` | [`srs-benchmark`](https://github.com/open-spaced-repetition/srs-benchmark) `models/fsrs_v7.py` |

FSRS-7 is the newer and more accurate revision — it beats FSRS-6 on log loss on
upstream's benchmark, and it is the only revision that gives realistic predictions for
same-day reviews. It ships in no other scheduler library: not py-fsrs, not fsrs-rs, not
ts-fsrs, not Anki. Upstream defines it as PyTorch research code, so this is a port of
that model rather than of a released artifact, and it is pinned to a commit and a blob
because a research repository's `main` moves.

**FSRS-6 is kept, not deprecated.** A schedule stored under 21 parameters cannot be
reinterpreted under 35 — stability and difficulty do not mean the same thing — so
deleting the older engine would make every existing row unexplainable. Both are here so
that a consumer can migrate deliberately, and so an old row stays replayable under the
engine that produced it.

Each engine's identity is asserted in code (`FsrsAlgorithmInfo`, `Fsrs7AlgorithmInfo`)
and verified by a test, so a silent swap fails the build rather than quietly
rescheduling every learner's queue.

Full chain of custody for both, including the exact upstream commits and blobs, is in
[PROVENANCE.md](PROVENANCE.md).

## Install

```kotlin
repositories {
    maven {
        url = uri("https://maven.pkg.github.com/bee-san/bee-fsrs")
        credentials {
            username = providers.gradleProperty("gpr.user").orNull
            password = providers.gradleProperty("gpr.token").orNull
        }
    }
}

dependencies {
    implementation("dev.bee:bee-fsrs:0.2.0")
}
```

Requires JVM 17 or later.

Published to GitHub Packages, which requires a token with `read:packages` even for a
public package — that is a GitHub restriction, not a choice made here. Maven Central
publication is not done yet, so a consumer that wants no credentials should vendor the
released sources, as [BeeCode](https://github.com/bee-san/BeeCode) does.

## What this library does and does not do

It owns the memory mathematics:

- initial state from a first rating;
- retrievability given elapsed time;
- next difficulty and stability;
- next interval for a target retention;
- one complete review calculation.

It deliberately does **not** own scheduling policy. Which ratings your app permits,
how it decides a review happened, due-queue ordering, daily limits, persistence, and
timezone handling are all yours. That separation is why the engine can be pinned as a
tested artifact: it has no opinions to disagree with.

## Design rules

These are enforced, not aspirational — see [PROVENANCE.md](PROVENANCE.md):

1. **No dependencies** beyond the Kotlin stdlib. No coroutines, serialization,
   datetime, or logging, so a consumer inherits nothing transitively.
2. **No clock and no I/O.** Elapsed time is an input, never read from a clock.
3. **Pure and total.** Every function is deterministic and either returns a value or
   throws on invalid input.
4. **Additive API changes only** within a major version, because consumers record the
   package version in stored schedule transitions and must be able to interpret old
   rows.

## Verification

- **38 FSRS-6 reference vectors and 384 FSRS-7 ones** in [`testdata/`](testdata/),
  which act as the engines' oracle: if the mathematics ever drifts during a refactor,
  the fixtures are what notices.

  The FSRS-7 vectors are **generated by running upstream's own `models/fsrs_v7.py`
  under PyTorch**, and the generator is committed beside them. That matters more than
  the count: a fixture written by re-deriving the equations agrees with the port exactly
  when both make the same misreading. Driving upstream's real code caught two such
  traps — FSRS-7 feeds the *previous* difficulty into its stability update where FSRS-6
  uses the next one, and upstream's Newton interval solver floors at one second in a way
  that is right for its training penalty and wrong for a scheduler.
- **A clean-consumer smoke test** in [`consumer-smoke/`](consumer-smoke/) — a separate
  Gradle build resolving this library the way an unrelated project would. It catches
  an undeclared dependency or a leaked `internal` type, which the engine's own tests
  cannot.
- **A published-artifact resolution test** in
  [`artifact-resolution/`](artifact-resolution/) — resolves `dev.bee:bee-fsrs:0.2.0`
  by *coordinate*, with no composite build and no `dependencySubstitution`.

The last two look similar and are not. `consumer-smoke` substitutes the sibling project
for the coordinate, so it proves the **API** is self-sufficient but never reads the POM;
a malformed POM or a missing transitive dependency is invisible to it.
`artifact-resolution` resolves the real published artifact, so it proves the **artifact**
is usable. Both are cheap, and they fail for different reasons.

```bash
./gradlew check                       # engine (30) + real artifact resolution (4)
cd consumer-smoke && ../gradlew test  # API self-sufficiency, 10 tests
```

`check` publishes to the local repository and runs the resolution build itself, so the
gate holds on a laptop and not only on a CI runner. `consumer-smoke` stays a separate
invocation because it `includeBuild`s this build, and Gradle cannot nest a composite
build inside a `GradleBuild` task.

## Which engine to use

**New consumers should use `Fsrs7Engine`.** It is the more accurate revision, and it is
the only one that schedules same-day reviews meaningfully.

**Existing FSRS-6 consumers should treat the move as a migration, not a bump.** Three
things change shape on your side:

1. **Intervals become fractional.** An integer `interval_days` column silently floors
   every sub-day interval — the case FSRS-7 exists to schedule — so widen it *before*
   switching.
2. **Elapsed time becomes fractional.** Flooring elapsed days to whole numbers gets you
   FSRS-6 behaviour out of an FSRS-7 engine.
3. **Stored memory state does not transfer.** Stability and difficulty under 21
   parameters do not mean the same thing under 35. Old rows stay *interpretable* — the
   algorithm label and parameter hash recorded per transition make a replay under the
   original engine possible — but they are not *reinterpretable* under the new one.

## Upgrade policy

Changing the engine revision or the default parameters is not a routine dependency
bump: it silently rewrites future due dates for every existing learner. The reference
fixtures must pass, and a consumer should record `Fsrs7AlgorithmInfo` (or
`FsrsAlgorithmInfo`) and the parameter set alongside each stored schedule so an old row
remains interpretable.

## Used by

- [BeeCode](https://github.com/bee-san/BeeCode) — offline spaced-repetition practice
  for algorithm problems.
- [kanji_anki](https://github.com/bee-san/kanji_anki) — the original home of this
  implementation.

## License

MIT. The upstream algorithms are from py-fsrs and srs-benchmark, both also MIT.
