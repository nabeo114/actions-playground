# actions-playground

Github Actions 学習・実験用の環境

## CI の使い分け

- `.github/workflows/ci.yml` は Node.js プロジェクト向けで、`npm run lint` と `npm run format` を実行します。
- `.github/workflows/security.yml` は `gitleaks` と `betterleaks` による秘密情報の混入検査、および `npm audit`、Trivy、OSV-Scanner による依存関係の脆弱性検査を実行します。Trivy はリポジトリをスキャンし、HIGH 以上の脆弱性を検知するとジョブを失敗させます。
- `npm run lint` を使うには、ローカルにも `package.json` と `lint` スクリプトが必要です。
- `npm run lint:fix` を使うと、ESLint が自動修正できる範囲を更新できます。
- `npm run format` を使うには、ローカルにも `package.json` と `format` スクリプトが必要です。
- `npm run format:fix` を使うと、Prettier で自動整形できます。
- `npm run audit` を使うと、`npm audit --audit-level=high` と同等の依存関係チェックをローカルで実行できます。
- `npm run audit:fix` を使うと、`npm audit fix` をローカルで実行できます。
- `package-lock.json` がある場合は `npm ci`、ない場合は `npm install` を使う前提にしています。
