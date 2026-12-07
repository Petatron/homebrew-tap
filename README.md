# Petatron Homebrew tap

Homebrew formulae for [Petatron](https://github.com/Petatron) tools, on macOS and Linux.

```bash
brew install petatron/tap/hydra
```

**Always use the full name.** A bare `brew install hydra` installs homebrew-core's `hydra`, an
unrelated tool (THC-Hydra). Upgrade with `brew upgrade petatron/tap/hydra`.

## Formulae

| Formula | What it is |
|---|---|
| `hydra` | The [hydra CLI](https://github.com/Petatron/hydra): Kubernetes clusters on libvirt with Cluster API. Installs the release binary and bash, zsh and fish completions. |

## How it is updated

`Formula/hydra.rb` is **generated; do not edit it by hand.** Each hydra release's workflow renders it
with `hack/brew-formula.sh` in Petatron/hydra and commits it here as `hydra X.Y.Z`, using the GitHub
App `hydra-homebrew-tap`. See "The Homebrew tap" in
[hydra's docs/releasing.md](https://github.com/Petatron/hydra/blob/main/docs/releasing.md).
