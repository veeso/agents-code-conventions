---
name: structuring-mobile-apps
description: Use when building or reorganizing native iOS (Swift, SwiftUI) or Android (Kotlin, Jetpack Compose) apps, adding a feature, deciding where code belongs, or reviewing module dependencies and state ownership. Covers feature structure and shared domain logic. Skip isolated copy, styling and formatting edits.
license: MIT
metadata:
  author: veeso
  version: "1.0.0"
  tags:
    - ios
    - android
    - architecture
---

# Structuring mobile apps

Group screens by feature and reusable business rules by domain. Keep the
app entry point responsible for wiring them together.

Read [the architecture guidelines](./architecture-guidelines.txt) before
choosing files or modules. Apply the shared rules and the section for the
platform being changed.

1. Trace one similar feature from its entry point to its data and tests.
   Check the build configuration for actual module and resource ownership.
2. Identify who owns each state value, which callers need the same rule,
   and which code needs the platform. Use those answers to place the change.
3. Follow existing project boundaries. If the task is a feature change,
   leave unrelated architecture alone. For a migration, move one working
   slice at a time and check every consumer before removing the old path.

For a design request, show the proposed paths, dependency direction and
one concrete call from the feature into the domain. Explain which boundary
the build enforces and which relies on convention.
