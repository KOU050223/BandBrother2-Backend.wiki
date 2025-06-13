# GCP Rails Cloud Run + Cloud SQL デプロイ手順

## 1. 必要なAPIを有効化

- [Artifact Registry API](https://console.cloud.google.com/apis/api/artifactregistry.googleapis.com/metrics)
- [Cloud Run Admin API](https://console.cloud.google.com/apis/api/run.googleapis.com/metrics)
- [Cloud SQL Admin API](https://console.cloud.google.com/apis/api/sqladmin.googleapis.com/overview)

## 2. terraform.tfvars の作成

`terraform.tfvars.example` をコピーして `terraform.tfvars` を作成し、各値を編集してください。

```bash
cp terraform.tfvars.example terraform.tfvars
# エディタで値を編集
```

## 3. RailsアプリのDockerイメージをビルド＆プッシュ

初回のみ認証:

```bash
gcloud auth configure-docker asia-northeast1-docker.pkg.dev
```

```bash
# 1. rails-server ディレクトリに移動
cd ../rails-server

# 2. ビルド
DOCKER_BUILDKIT=1 docker buildx build --platform linux/amd64 \
  -t asia-northeast1-docker.pkg.dev/bandbrother2/rails-server/rails-server:latest \
  --push .
```

## 4. Terraformでインフラ構築

```bash
cd ../infra
terraform init
terraform plan
terraform apply
```

## 5. Cloud Run/Cloud SQLの接続情報

- `terraform apply` 完了後、Cloud RunのURLやCloud SQLの接続名が出力されます。
- Railsの `config/database.yml` 例:

```yaml
production:
  adapter: postgresql
  encoding: unicode
  database: <%= ENV['DB_NAME'] %>
  username: <%= ENV['DB_USER'] %>
  password: <%= ENV['DB_PASSWORD'] %>
  host: /cloudsql/<YOUR_CLOUDSQL_CONNECTION_NAME>
  pool: 5
```

`<YOUR_CLOUDSQL_CONNECTION_NAME>` はTerraform出力やGCPコンソールで確認できます。

## 6. 注意事項

- Cloud SQLのPublic IPを有効化しています。必要に応じて `authorized_networks` でアクセス制限してください。
- サービスアカウントや権限は `variables.tf` でパラメータ化されています。
- 追加のAPI有効化や権限設定が必要な場合はGCPコンソールで対応してください。

---
