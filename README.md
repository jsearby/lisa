# LISA - Lightweight metrics helper

This library (LISA) inspects `Counter` metrics in a `MeterRegistry` and registers per-label gauges named `<metric>_lisa` containing the per-label ratio of observed increases once a configurable total increase threshold is reached.

This README snippet shows how to use LISA in Quarkus and WildFly (JBoss) applications and how to ensure a `MeterRegistry` bean is available.

## Quarkus

- Add this library as a dependency to your Quarkus application (e.g., via Maven).
- Ensure Micrometer extension is enabled in your Quarkus project (`quarkus-micrometer-registry-prometheus` or other registry extension).

Typical steps:

1. Add Micrometer extension to your `pom.xml` (example Prometheus):

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-micrometer-registry-prometheus</artifactId>
</dependency>
```

2. Add this library as a dependency (the `LISAAutoInit` CDI bean will run automatically in Quarkus):

```xml
<dependency>
  <groupId>com.example</groupId>
  <artifactId>lisa</artifactId>
  <version>1.0-SNAPSHOT</version>
</dependency>
```

3. Quarkus will provide a `MeterRegistry` bean; the `LISAAutoInit` bean will detect it and start LISA automatically. No additional configuration is required.

4. (Optional) To customize period/threshold, call `LISA.init(registry, periodSeconds, threshold, schedule)` from your own CDI bean during startup instead of relying on the auto-init.

## WildFly / JBoss EAP (Jakarta EE)

LISA supports running in a Jakarta EE container. To make it robust there:

- The library uses CDI `@ApplicationScoped` and optional injection of `MeterRegistry` so it will not fail deployment if Micrometer is not present.
- If your application provides Micrometer integration (for example via a Micrometer WildFly subsystem or by registering a `MeterRegistry` producer), LISA will find the `MeterRegistry` and start.
- The `LISAAutoInit` bean attempts to schedule periodic work on the container-managed default scheduled executor (`java:comp/DefaultManagedScheduledExecutorService`) when available; if not, the library falls back to its internal scheduler.

How to ensure a `MeterRegistry` bean in WildFly:

1. Provide a CDI producer that creates a `MeterRegistry` and makes it available as an injectable bean. Example producer (application code):

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.inject.Produces;
import io.micrometer.core.instrument.MeterRegistry;
import io.micrometer.core.instrument.simple.SimpleMeterRegistry;

@ApplicationScoped
public class MicrometerProducer {
    @Produces
    @ApplicationScoped
    public MeterRegistry meterRegistry() {
        // In production use a proper registry (Prometheus, etc.)
        return new SimpleMeterRegistry();
    }
}
```

2. Alternatively, if you integrate a Micrometer WildFly subsystem or use a library that registers `MeterRegistry` for you, confirm the bean is available by injecting `MeterRegistry` in a CDI bean in your application.

## Notes

- The library's CDI auto-init is provided as a convenience. If you prefer full control, disable auto-init and call `LISA.init(registry, periodSeconds, threshold, schedule)` from your application startup code.
- The library declares Jakarta APIs as `provided` in `pom.xml` so it compiles without bundling a CDI implementation. The runtime CDI implementation (Quarkus, WildFly, etc.) will provide the actual behavior.
- For application servers, prefer container-managed executors for scheduling; LISA prefers a container executor when available and falls back to an internal `ScheduledExecutorService` only if necessary.

If you want a short sample Quarkus or WildFly project demonstrating the integration, I can add a minimal example project or a README example showing full configuration.

## Configuration

LISA supports configuration via a properties file, environment variables, or programmatic defaults. Precedence is:

1. `lisa.properties` (on the classpath or in the working directory)
2. Environment variables
3. Values passed to `LISA.init(...)` (or library defaults when using `LISA.init(registry)`)

Property names (recommended, Quarkus-style):
- `lisa.period` — polling period in seconds
- `lisa.threshold` — threshold (double) for total increase before gauges are computed

Environment variables (recommended):
- `LISA_PERIOD` — polling period in seconds
- `LISA_THRESHOLD` — threshold (double)


Example `lisa.properties` (place on classpath or in working directory):

```
lisa.period=10
lisa.threshold=500
```

Environment example (PowerShell):

```powershell
$env:LISA_PERIOD='10'; $env:LISA_THRESHOLD='500'; java -jar myapp.jar
```

Notes:
- The library logs which configuration source was used (properties vs env) at DEBUG/INFO level.
- The defaults are 30 seconds and threshold 1000.0 when no configuration is provided.
