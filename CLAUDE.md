# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

OpenEMS is an Open Source Energy Management System with a modular platform for monitoring, controlling, and integrating energy storage systems with renewable energy sources. The system consists of three main components:

- **OpenEMS Edge**: Runs on-site, communicates with devices/services, collects data, and executes control algorithms (OSGi/Felix framework)
- **OpenEMS UI**: Real-time Angular/Ionic web and mobile user interface
- **OpenEMS Backend**: Cloud server component that connects decentralized Edge systems for aggregation, monitoring and control

The project uses:
- **Java 21** with OSGi (Apache Felix) for Edge/Backend components
- **Bnd/Gradle** for build and dependency management
- **Angular 20** with Ionic for the UI
- Dual licenses: EPL-2.0 (Edge/Backend), AGPL-3.0 (UI)

## Build Commands

### Java Backend/Edge

```bash
# Build Edge fat-jar (outputs to build/openems-edge.jar)
./gradlew buildEdge

# Build Backend fat-jar (outputs to build/openems-backend.jar)
./gradlew buildBackend

# Run Edge application locally
./gradlew run.EdgeApp

# Run Backend application locally
./gradlew run.BackendApp

# Assemble all Edge bundles (without fat-jar packaging)
./gradlew assembleEdge

# Assemble all Backend bundles (without fat-jar packaging)
./gradlew assembleBackend

# Clean builds
./gradlew cleanEdge
./gradlew cleanBackend
```

### Testing

```bash
# Run all Edge unit tests
./gradlew testEdge

# Run all Backend unit tests
./gradlew testBackend

# Run checkstyle for Edge bundles
./gradlew checkstyleEdge

# Run checkstyle for Backend bundles
./gradlew checkstyleBackend

# Run all checkstyle tasks
./gradlew checkstyleAll

# Test a specific bundle (example)
./gradlew :io.openems.edge.common:test

# Run single test class (use --tests flag)
./gradlew :io.openems.edge.common:test --tests 'SomeTestClass'
```

### OSGi/Bnd Commands

```bash
# Resolve bundle dependencies for Edge
./gradlew resolve.EdgeApp

# Resolve bundle dependencies for Backend
./gradlew resolve.BackendApp

# Export runnable distributions
./gradlew export.EdgeApp
./gradlew export.BackendApp

# Run OSGi tests in framework
./gradlew testOSGi
./gradlew testrun.EdgeApp
./gradlew testrun.BackendApp
```

### UI Development

```bash
cd ui

# Install dependencies
npm install

# Serve Edge UI (port 4200, connects to Edge on port 8085)
ng serve
ng serve -o -c openems-edge-dev

# Serve Backend UI (port 4200, connects to Backend on port 8082)
ng serve -o -c openems-backend-dev

# Build Edge UI for development
ng build -c "openems,openems-edge-dev"

# Build Edge UI for production
ng build -c "openems,openems-edge-prod,prod"

# Build Backend UI for production
ng build -c "openems,openems-backend-prod,prod"

# Run tests
ng test

# Run tests with Karma UI
ng test -c "local"
```

### Documentation

```bash
# Build Antora documentation (outputs to build/www)
./gradlew buildAntoraDocs

# Copy bundle readme files to documentation
./gradlew copyBundleReadmes

# Build aggregated Javadocs
./gradlew buildAggregatedJavadocs
```

## Architecture Overview

### OSGi Bundle Structure

OpenEMS Edge and Backend are built as OSGi bundles managed by Apache Felix (v7.0.5). Each bundle follows the naming convention:

- `io.openems.edge.*` - Edge bundles (run on-site)
- `io.openems.backend.*` - Backend bundles (run on server)
- `io.openems.common.*` - Shared code between Edge and Backend

**Key bundle types:**

- `.api` - API/Nature definitions (interfaces that define component capabilities)
- `.controller.*` - Control algorithms (ESS charging, peak shaving, EVCS control, etc.)
- `.scheduler.*` - Task scheduling implementations
- `.bridge.*` - Communication protocol implementations (Modbus, HTTP, MQTT, etc.)
- `.meter.*` - Energy meter device implementations
- `.ess.*` - Energy Storage System implementations
- `.evcs.*` - Electric Vehicle Charging Station implementations
- `.core` - Core services and component management

### Component Model

OpenEMS uses a **Nature/Component** architecture:

1. **Natures** (defined in `.api` bundles): Interfaces that define capabilities
   - Examples: `OpenemsComponent`, `ManagedSymmetricEss`, `Meter`, `EvcsController`
   - Natures define **Channels** (data points with type, access mode, and listeners)

2. **Components**: Concrete implementations that implement one or more Natures
   - Registered as OSGi Declarative Services (`@Component` annotation)
   - Configured via Felix ConfigAdmin (properties in `EdgeApp.bndrun` or config files)

3. **Channels**: Typed data points that components expose
   - Read/Write channels with type safety
   - Support for listeners and calculated values
   - Accessed via ComponentManager

4. **Controllers**: Special components that execute control logic in scheduled cycles
   - Must implement `Controller` nature
   - Executed by Scheduler in defined order
   - Read channels, execute logic, write to writable channels

### Configuration Files

- `EdgeApp.bndrun` / `BackendApp.bndrun`: OSGi runtime configuration
  - Defines runbundles (which bundles to include)
  - Sets runtime properties (ports, data directories)
  - Configures Felix framework settings

- `bnd.bnd` (in each bundle): Bundle metadata
  - Bundle name, vendor, version
  - Build path dependencies
  - Test path dependencies
  - OSGi package imports/exports

- `cnf/build.bnd`: Global build configuration for all bundles
  - Common buildpath dependencies (OSGi, Guava, Gson, etc.)
  - Common testpath dependencies (JUnit, Mockito)
  - Java version settings (source/target 21)

### JSON-RPC Protocol

OpenEMS Edge and Backend communicate via JSON-RPC over WebSocket:

- Edge WebSocket API: Port 8085 (default) - for UI and external clients
- Backend WebSocket API: Port 8082 (default) - for UI
- Edge-to-Backend WebSocket: Connects Edge systems to Backend
- JSON-RPC requests/responses for: component configuration, channel reads/writes, system control

### Data Flow

1. **Edge Device Protocols** → Bridge bundles (Modbus, HTTP, etc.)
2. **Bridge bundles** → Device-specific bundles (meters, ESS, EVCS)
3. **Device bundles** → Expose channels via Natures
4. **Controllers** → Read channels, execute logic, write to channels
5. **Schedulers** → Execute controllers in defined order every cycle
6. **Edge Core** → Aggregates data, manages component lifecycle
7. **Edge WebSocket/Backend** → Expose data to UI and Backend services

### UI Architecture

Angular 20 + Ionic single-page application with:

- **Service-based architecture**: Websocket, Dataservice, ComponentManager services
- **Shared components**: Reusable widgets for charts, modals, forms
- **Theme system**: Support for multiple themes/brands (in `src/themes/`)
- **i18n**: ngx-translate for internationalization
- **Chart.js**: For data visualization
- **Formly**: Dynamic form generation
- **Capacitor**: For native mobile apps (Android/iOS)

Edge UI connects to Edge WebSocket API, Backend UI connects to Backend WebSocket API.

## Development Workflow

### Creating a New Bundle

1. Use BndTools templates or copy an existing similar bundle
2. Create `bnd.bnd` file with bundle metadata
3. Implement Nature interfaces from `.api` bundles
4. Add OSGi Declarative Services annotations (`@Component`, `@Reference`, etc.)
5. Add bundle to `EdgeApp.bndrun` or `BackendApp.bndrun` in `-runbundles` section
6. Run `./gradlew resolve.EdgeApp` to resolve dependencies
7. Build and test

### Adding a Controller

Controllers execute in cycles (typically 1 second) to implement control logic:

1. Implement `io.openems.edge.controller.api.Controller` interface
2. Use `@Reference` to inject required components/services
3. Implement control logic in `run()` method
4. Controllers are ordered by Scheduler - ensure correct execution order
5. Test with unit tests and integration tests

### Working with Channels

```java
// Define channel in Nature interface
public static enum ChannelId implements io.openems.edge.common.channel.ChannelId {
    STATE_MACHINE(Doc.of(State.values()));
    // ...
}

// Read channel value
Optional<Integer> value = component.channel(ChannelId.VOLTAGE).value().asOptional();

// Write to channel
component.channel(ChannelId.SET_POWER).setNextWriteValue(1000);

// Add listener
component.channel(ChannelId.STATE).onChange(value -> {
    // Handle change
});
```

### Testing Guidelines

- Unit tests for business logic (use Mockito for dependencies)
- OSGi integration tests run in Felix framework via `testOSGi` task
- Test utilities in `io.openems.edge.common.test` and `io.openems.common.test`
- Follow existing test patterns in similar bundles
- Checkstyle enforces coding standards (config in `cnf/checkstyle.xml`)

## Important Notes

- **Gradle parallel builds**: Enabled by default in `gradle.properties`
- **Java module system**: Some bundles have `module-info.java` (Java Platform Module System)
- **Configuration persistence**: Edge stores config in `felix.cm.dir`, Backend in separate dir
- **Data storage**: Time-series data in InfluxDB or RRD4j, configured via timedata bundles
- **Code style**: Eclipse formatter config in `cnf/clean-up.xml`
- **Checkstyle**: Violations will fail the build (maxWarnings = 0)
- **Default ports**: Edge HTTP=8080, Edge WS=8085; Backend HTTP=8079, Backend WS=8082

## Common Issues

### OSGi Bundle Resolution Failures

- Run `./gradlew resolve.EdgeApp` to check bundle dependencies
- Check `bnd.bnd` buildpath for missing dependencies
- Ensure API versions match between bundles

### UI WebSocket Connection Issues

- Verify Edge/Backend is running on expected port
- Check CORS configuration if accessing from different origin
- Verify WebSocket endpoint in Angular environment files

### Build Performance

- Gradle daemon improves subsequent builds (auto-enabled)
- Use `./gradlew --parallel` for faster parallel builds (default)
- Use `./gradlew assembleEdge` instead of `buildEdge` if fat-jar not needed

### Checkstyle Violations

- Use Eclipse formatter with `cnf/clean-up.xml` config
- Common issues: imports, line length, missing Javadoc
- Run `./gradlew checkstyleEdge` to check before committing
