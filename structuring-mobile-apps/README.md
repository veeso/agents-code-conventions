# Structuring mobile apps

This skill helps agents decide where code belongs in native SwiftUI and
Jetpack Compose apps. It groups screens by feature and keeps reusable rules
independent of platform APIs.

## Installation

```sh
npx skills add veeso/agents-code-conventions@structuring-mobile-apps
```

## Usage

Ask the agent to add a feature, review dependencies or plan a refactor. For
example: “Our app and widget both calculate the next departure. Where should
that rule live, and how can we test it without a device?”

The [skill](./structuring-mobile-apps/SKILL.md) uses the
[architecture guidelines](./structuring-mobile-apps/architecture-guidelines.txt)
to distinguish feature folders from Swift Package Manager or Gradle modules.
It does not require a new framework or a module for every screen.

## License

[MIT](./LICENSE)
