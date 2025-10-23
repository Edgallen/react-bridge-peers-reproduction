# Reproduction: peer dependency requires react-router v7

### Description
This repository reproduces an npm install failure after upgrading `@module-federation/enhanced` and `@module-federation/bridge-react` to `0.21.1`. The new packages require a peer dependency of `react-router` v7 while the project uses `react-router` v6.

### Steps to reproduce
Run:
```bash
npm install
```

### Example expected error

```bash
npm error code ERESOLVE
npm error ERESOLVE could not resolve
npm error
npm error While resolving: @module-federation/bridge-react@0.21.1
npm error Found: react-router@6.23.1
npm error node_modules/react-router
npm error   react-router@"6.23.1" from the root project
npm error   react-router@"6.23.1" from react-router-dom@6.23.1
npm error   node_modules/react-router-dom
npm error     react-router-dom@"6.23.1" from the root project
npm error     peerOptional react-router-dom@"^4 || ^5 || ^6 || ^7" from @module-federation/bridge-react@0.21.1
npm error     node_modules/@module-federation/bridge-react
npm error       dev @module-federation/bridge-react@"0.21.1" from the root project
npm error
npm error Could not resolve dependency:
npm error peerOptional react-router@"^7" from @module-federation/bridge-react@0.21.1
npm error node_modules/@module-federation/bridge-react
npm error   dev @module-federation/bridge-react@"0.21.1" from the root project
npm error
npm error Conflicting peer dependency: react-router@7.9.4
npm error node_modules/react-router
npm error   peerOptional react-router@"^7" from @module-federation/bridge-react@0.21.1
npm error   node_modules/@module-federation/bridge-react
npm error     dev @module-federation/bridge-react@"0.21.1" from the root project

```

