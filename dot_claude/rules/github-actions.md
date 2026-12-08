---
paths:
  - "**/.github/workflows/*.{yml,yaml}"
---

# GitHub Actions Workflow Style

- workflow ファイルを作成・編集した後は、必ず `actionlint` を実行して構文エラーがないことを確認すること
- `actionlint` 実行後、`gh actions-lock <workflow-path>...` で GitHub Actions workflow lockfile（`.github/workflows/actions.lock`）を生成・更新し、`gh actions-lock --verify` が exit 0 になることを確認すること。`pinact` は使わない
- 新しいリポジトリに CI を構築する場合は、actionlint を実行する job を必ず含めること。以下のパターンを使う:

```yaml
actionlint:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@vX
    - name: Install actionlint
      run: bash <(curl -s https://raw.githubusercontent.com/rhysd/actionlint/main/scripts/download-actionlint.bash)
    - name: Run actionlint
      run: ./actionlint
```

- action の参照は最新リリースのタグ（`gh release view --repo <owner>/<repo> --json tagName --jq .tagName`）に更新すること。commit SHA は lockfile が記録するので、workflow ファイル内で SHA ピンにしない
- `uses: ./...` のローカル action と reusable workflow（`jobs.<id>.uses`）は lockfile の対象外。reusable workflow は full commit SHA で固定すること
- extension が無ければ `gh extension install github/gh-actions-lock` で導入すること。`--accept-moved` はユーザの承認なしに使わない
