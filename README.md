# susuplus-mobile

susuplus mobile is an application containing JavaScript, Java. The checked-in dependency manifests use React, React Native. Source modules cover `account-screen`, `change-password-screen`, `settings-screen`, `forgot-password-screen`, `forgot-password-success-screen`, `reset-password-screen`, `sign-in-screen`, `sign-up-screen`, `verify-otp-screen`, `dashboard-screen`.

## Repository layout

- `__tests__/` — 1 tracked file(s).
- `android/` — 109 tracked file(s); source examples: `android/app/src/debug/java/com/susuplus/ReactNativeFlipper.java`, `android/app/src/main/java/com/susuplus/MainActivity.java`.
- `ios/` — 12 tracked file(s).
- `src/` — 198 tracked file(s); source examples: `src/components/contribution.js`, `src/components/create-group-summary.js`.

## Local setup

Run each package setup block from the repository root. For workspace repositories, install dependencies at the root before running application-specific scripts.

Clone this repository and enter its directory:

```sh
git clone https://github.com/stanleyHayes/susuplus-mobile.git
cd susuplus-mobile
```

### Node package: `package.json`

Use Node.js and yarn.

```sh
yarn install
```

- `yarn run start` — runs the declared `start` script (`react-native start`).
- `yarn run lint` — runs the declared `lint` script (`eslint .`).
- `yarn run test` — runs the declared `test` script (`jest`).

## Source entry points

- [.eslintrc.js](.eslintrc.js)
- [.prettierrc.js](.prettierrc.js)
- [App.js](App.js)
- [android/app/src/debug/java/com/susuplus/ReactNativeFlipper.java](android/app/src/debug/java/com/susuplus/ReactNativeFlipper.java)
- [android/app/src/main/java/com/susuplus/MainActivity.java](android/app/src/main/java/com/susuplus/MainActivity.java)
- [android/app/src/main/java/com/susuplus/MainApplication.java](android/app/src/main/java/com/susuplus/MainApplication.java)
- [babel.config.js](babel.config.js)
- [index.js](index.js)

## Development notes

Commands above come from the tracked manifests and source layout. External services and runtime configuration may be required. Documentation updates do not establish that the application is deployed or that its tests pass.
