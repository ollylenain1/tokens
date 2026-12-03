# Token validation

Run `node tools/validate-tokens.mjs dtcg-tokens` with Node.js 22.12 or newer.

The validator reads the existing JSON files and checks every neutral palette and appearance combination. Files outside the neutral and mode folders form the base layers. Each combination then adds one neutral file and one mode file. Later layers override earlier paths.

Validation covers JSON structure, inherited token types, aliases, cycles, composite values and CSS output. Typography expands to individual CSS properties. Layered shadows retain every layer. Unsupported CSS token types produce an explicit error.

Pass ordered file paths relative to the token folder to check a custom composition.

```sh
node tools/validate-tokens.mjs dtcg-tokens tailwind/default.json neutral/slate.json mode/dark.json
```

The standalone validator is generated from the Tokens Platform application with `npm run build:validator`. Update this file from `dist-tools/validate-workspace.mjs` whenever the platform's token model or export logic changes. The bundled Culori licence appears at the top of the file.

The GitHub Actions workflow runs this command on pushes and pull requests. A repository administrator can make **Validate all token themes** a required check in the repository's branch rules.
