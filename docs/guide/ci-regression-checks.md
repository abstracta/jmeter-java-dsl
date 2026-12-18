## Performance regression checks in CI

A load test tells you how the system behaves under load. A regression check answers a narrower question on every change: *is this user journey slower than it was?* For that you need small tests, a stored baseline, and a gate with explicit tolerances.

[dagger-perf](https://github.com/abstracta/dagger-perf) is a set of [Dagger](https://dagger.io) modules that turns each JMeter DSL script in your repository into its own pipeline check, running against an ephemeral instance of your service:

- **run**: the script's own thresholds, as a generous unit-level SLA.
- **regression**: current statistics compared with a baseline committed next to the script.

Scripts are single files run with [jbang](https://www.jbang.dev/), so no Maven project is needed:

```java
///usr/bin/env jbang "$0" "$@" ; exit $?
//DEPS us.abstracta.jmeter:jmeter-java-dsl:2.3
//SOURCES lib/Perf.java
//JAVA 17

import static us.abstracta.jmeter.javadsl.JmeterDsl.*;

import java.io.IOException;
import us.abstracta.jmeter.javadsl.core.TestPlanStats;

public class HomePerf {

  public static void main(String[] args) throws IOException {
    TestPlanStats stats = Perf.run("HomePerf", 2, 200,
        httpSampler(Perf.target() + "/")
    );
    Perf.assertNoErrors(stats.overall());
    Perf.assertP95Under("home", stats.overall(), 500);
  }
}
```

`Perf` is a small helper shipped with the module examples. It discards a warm-up, applies the thread and duration overrides sent by the pipeline, and writes the statistics the gate compares.

With the module installed, every script shows up as a check:

```bash
dagger module install github.com/abstracta/dagger-perf/jmeter-dsl
dagger module settings jmeter-dsl target "dag://#Myapp.serve"
dagger check
dagger api call jmeter-dsl update-baseline -y
```

Some things to keep in mind:

- **Measurements on shared CI hardware are noisy.** The module compares the median of several runs and re-measures a suspected regression before failing, but these checks are for relative regressions at small load, not for validating production SLAs.
- **The same script can run at higher load** by overriding threads and duration from the pipeline configuration, keeping a separate baseline for each load.
- **For real load tests** keep using the engines described in [Run test at scale](#run-test-at-scale).

Check the [dagger-perf repository](https://github.com/abstracta/dagger-perf) for setup instructions, a complete walkthrough and the design notes behind the gate.
