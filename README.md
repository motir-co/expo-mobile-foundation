# expo-mobile-foundation

A **Motir foundation template** for the **mobile** role: an **Expo** (SDK 58,
React Native, TypeScript) app, exactly as `create-expo-app` generates it.
Motir seeds a project's mobile repository from this template through
"Use this template" (registry key `expo-mobile-foundation`).

## What this is

A bare floor, on purpose. It holds the scaffold's output and nothing else: no
auth, no design system, no backend wiring, no infrastructure. Those are built
by the project's own plan, so no project inherits choices nobody planned.
Motir does not host mobile apps, so this repository carries no
`motir.hosting.json`.

Generated with:

```sh
npx create-expo-app@latest --template default@sdk-58 expo-mobile-foundation
```

## Get started

```sh
npm install
npx expo start
```

Then open the app in a development build, an Android emulator, an iOS
simulator or Expo Go. See the [Expo documentation](https://docs.expo.dev/).

## Licence

[MIT](LICENSE)
