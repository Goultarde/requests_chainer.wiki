# Build and Release

## Build

From the repository root:

```sh
cd chain-extension
./gradlew build
```

The JAR is generated at:

```text
chain-extension/build/libs/burp-request-chain.jar
```

## Test

```sh
cd chain-extension
./gradlew test
```

## Release With GitHub CLI

Example:

```sh
gh release create v0.2.0 chain-extension/build/libs/burp-request-chain.jar \
  --title "v0.2.0" \
  --notes "Release notes here" \
  --target main
```

## Versioning

Suggested convention:

- Patch: bug fixes and compatibility fixes.
- Minor: new user-facing features.
- Major: breaking file format or workflow changes.

