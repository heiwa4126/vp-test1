# vp-test1

Vite+のサンプル。フレームワークなしの SPA。

のはずが VSCode Copilot (新ハーネス)の sandbox の実験になってしまったもの。`vp`が動くような例外設定が
[.vscode/settings.json](.vscode/settings.json)
に追加してある。

## 実行

```sh
vp i
vp dev
vp build && vp preview
```

## Copilot Sandbox まわりのメモ

`chat.agent.sandbox.fileSystem.userConfiguredPaths`
で指定したパス以下で、PATH 環境変数にあるものが追加されるしくみらしい。

確認はスラッシュコマンド
`/sandbox policy`
で。

参照:
[Sandbox Copilot agent sessions](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_choose-the-scope-of-a-path-approval)

で、指定していない

- ~/.bun/bin
- ~/.bun/install/global
- ~/.cargo/bin
- ~/.local/bin

のようなパスが Dev tools の Read-only paths に入ってるのはなぜか?
それは
[Limit developer\-tool access](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_limit-developer-tool-access)
を参照。
