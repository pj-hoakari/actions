# actions

pj-hoakari の各リポジトリの GitHub Actions ワークフローで共有する composite action

| action | 内容 |
| --- | --- |
| `detect-changes` | 指定したパスが pull request や push で変わったかを調べる |
| `dispatch-preview` | manifest のリポジトリに、プレビュー環境の起動・更新・停止を依頼する |
| `go/generate-check` | `go generate` を実行し、差分が出たら失敗にする |
| `go/lint` | golangci-lint を `--fix` 付きで実行し、修正を autofix.ci に渡す |
| `proto-check` | proto の lint とコード生成を実行し、コミット済みの生成コードが古ければ失敗にする |
| `publish-client-es` | connect-es のクライアントを生成し、GitHub Packages に公開する |
| `publish-image` | コンテナイメージをビルドし、GitHub Container Registry に公開する |
| `publish-proto` | `.proto` を OCI アーティファクトとして GitHub Container Registry に公開する |
| `pull-request-head` | pull request の先頭のコミットと、そのイメージのタグを求める |
| `python/check` | ruff、basedpyright、pytest を実行する |
| `resolve-version` | 公開するバージョンを検証し、付けるタグを求める |

入力、出力、呼び出し側に必要な準備は、各ディレクトリの `action.yml` に書いてある

## 使い方

コミットの SHA で固定し、リリースのタグをコメントで添える

```yaml
- uses: pj-hoakari/actions/detect-changes@<コミットの SHA> # vYYYYMMDD.0.N
  with:
      paths: |
          proto
```

## リリース

`task release` は、main から `vYYYYMMDD.0.N` のタグで GitHub のリリースを作る  
`N` は同じ日（日本時間）のリリースの通し番号で、0 から始まる  
`DRY_RUN=1 task release` は、タグの名前を表示するだけで終わる
