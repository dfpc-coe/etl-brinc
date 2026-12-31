# CHANGELOG

## Emoji Cheatsheet
- :pencil2: doc updates
- :bug: when fixing a bug
- :rocket: when making general improvements
- :white_check_mark: when adding tests
- :arrow_up: when upgrading dependencies
- :tada: when adding new features

## Version History

### Pending Release

### v1.12.0

- :bug: The feature height was the altitude above mean sea level - it is now converted to the height above the WGS84 ellipsoid that CoT expects

### v1.11.0

- :rocket: Make requests through the `@tak-ps/etl` `fetch`, which checks every redirect and applies a request timeout
- :bug: Encode `BRINC_OPAQUE_ID` when it is placed in a request path
- :arrow_up: Update `@tak-ps/node-safeurl` to v1.11.0 - guards the connect address against DNS rebinding and drops credential headers on a cross-origin redirect
- :rocket: Pass the tag name to the release workflow through the environment & add a `.dockerignore`

### v1.10.0

- :arrow_up: Update Core Dependencies

### v1.9.0 - 2026-11-17

- :arrow_up: Migrate to TS7 for blazing build times
- :arrow_up: Migrate off ESLint onto OXLint for blazing lint times
- :bug: Fix numerous small bugs in the codebase surfaced by OXLint

### v1.8.0

- :arrow_up: Update `@tak-ps/etl` to 11.x - Output schemas are published as named schemas, as required by CloudTAK v14

### v1.7.0

- :arrow_up: Update Core Dependencies

### v1.6.0

- :arrow_up: Update Core Dependencies

### v1.5.0

- :rocket: Add Capabilities document
- :arrow_up: Update GH Actions

### v1.4.0

- :arrow_up: Update Core Dependencies

### v1.3.0

- :rocket: Update GH Workflows

### v1.2.0

- :arrow_up: Update Core Deps

### v1.1.0

- :tada: Implement Brinc UAS drone telemetry integration
- :rocket: Fetch drone list and telemetry from Brinc LiveOps API
- :rocket: Convert drone locations to GeoJSON features for TAK
- :arrow_up: Update to Node 24
- :arrow_up: Update Core Dependencies

### v1.0.1

- :arrow_up: Update Core Deps

### v1.0.0

- :rocket: Initial Approach
