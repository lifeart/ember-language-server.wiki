Welcome to the ember-language-server wiki!

[Addon-API](./Addon-API)

## How to test with vscode?

1. Clone [lifeart/vscode-ember](https://github.com/lifeart/vscode-ember)
1. Edit `vscode-ember/package.json` to specify correct repo in `dependencies: @emberwatch/ember-language-server`.
1. Run `yarn` to install deps
1. Run `yarn build:langserver` to build language server (ts errors - ok)
1. Run `yarn compile` to compile VSCode addon
1. Run `./start-vscode.sh` to start VS Code with compiled langserver

## How to debug?

