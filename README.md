# Zenith Lite — Fabric 1.21.4

Requirements: Java 21, Fabric Loader 0.16.9, Fabric API 0.110.5+1.21.4.

## Build locally

```bash
gradle build --no-daemon
```

The output JAR is placed in `build/libs/`. GitHub Actions also builds on pushes to `main` and can be started manually from the Actions tab.

Note: this is a project packaging of the supplied 23 source files. Compilation has not yet been verified; the first Actions run may report source/API errors that need fixing.
