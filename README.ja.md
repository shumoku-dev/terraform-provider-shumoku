# Terraform で Shumoku を管理する

[English](README.md) · [リソース一覧](docs/resources/) · [設定例](examples/)

この手順では、検証用の Shumoku Server に空のトポロジーを1つ作り、変更がないことを確認してから削除します。ネットワーク図の中身は、データソースの接続や Editor での編集で追加します。

## 1. Server で API トークンを発行する

API トークンに対応した Shumoku Server が必要です。Server v0.3.0 は未対応です。動作確認には [Server の f8df84d0](https://github.com/konoe-akitoshi/shumoku/commit/f8df84d0) と Terraform CLI 1.17.2 を使いました。

管理者で設定画面の **API Tokens** を開き、名前と有効期限を決めて **Issue token** を押します。今回の例には `user` 権限で十分です。データソース、機器の認証情報、トポロジーへの紐付けを管理する場合は `admin` を選びます。発行時に表示されるトークンはパスワード管理ツールに保存してください。

新しい空のディレクトリで作業します。以下は macOS の zsh 用です。接続先には末尾の `/api` を付けません。

```zsh
mkdir shumoku-demo && cd shumoku-demo
export SHUMOKU_ENDPOINT=https://shumoku.example.com
read -rs 'SHUMOKU_TOKEN?API token: '
echo
export SHUMOKU_TOKEN
```

## 2. Provider を選ぶ

[Terraform Registry](https://registry.terraform.io/providers/shumoku-dev/shumoku/latest) に 0.1.0 が掲載されていれば、次の内容を `main.tf` に保存します。未掲載の場合は下の「β版を使う場合」も実施してください。

```hcl
terraform {
  required_providers {
    shumoku = {
      source  = "shumoku-dev/shumoku"
      version = "= 0.1.0"
    }
  }
}

provider "shumoku" {}

resource "shumoku_topology" "demo" {
  name = "Terraform demo"
}

output "topology_id" {
  value = shumoku_topology.demo.id
}
```

### β版を使う場合

`main.tf` のバージョンを `= 0.1.0-beta.1` に変更します。[GitHub のβ版](https://github.com/shumoku-dev/terraform-provider-shumoku/releases/tag/preview-0.1.0-beta.1) は未署名です。検証環境でのみ使用してください。

次は Apple Silicon 搭載 Mac 用です。GitHub CLI で ZIP とチェックサムを取得し、照合に成功したら ZIP を展開せずにローカルミラーから読み込みます。他の環境では `darwin_arm64` を `terraform version` の表示に合わせます。

```zsh
platform=darwin_arm64
mirror="$PWD/mirror"
dest="$mirror/registry.terraform.io/shumoku-dev/shumoku"
mkdir -p "$dest"
gh release download preview-0.1.0-beta.1 \
  --repo shumoku-dev/terraform-provider-shumoku \
  --pattern "*_${platform}.zip" --pattern '*_SHA256SUMS' --dir "$dest"
(cd "$dest" && grep "_${platform}.zip$" *_SHA256SUMS | shasum -a 256 -c -)
```

`OK` が表示されたら、同じシェルで次を実行します。

```zsh
cat > preview.tfrc <<CONFIG
provider_installation {
  filesystem_mirror {
    path    = "$mirror"
    include = ["shumoku-dev/shumoku"]
  }
  direct {
    exclude = ["shumoku-dev/shumoku"]
  }
}
CONFIG
export TF_CLI_CONFIG_FILE="$PWD/preview.tfrc"
```

## 3. 作成と確認

```sh
terraform init
terraform validate
terraform plan
terraform apply
terraform output topology_id
terraform plan
```

初回の計画で作成対象が1件だけであることを確認し、適用時に `yes` を入力します。Server の一覧に **Terraform demo** が現れ、2回目の計画が `No changes` なら成功です。名前を変更して再度適用すると、同じ ID のまま更新できます。

## 4. 後片付け

この例だけを管理するディレクトリで `terraform destroy` を実行し、削除対象を確認してから承認します。終了後は `unset SHUMOKU_TOKEN` を実行し、検証用トークンを設定画面で失効させます。β版用に設定した `TF_CLI_CONFIG_FILE` も元に戻します。

## 次にできること

| やりたいこと | 設定例 | 注意点 |
| --- | --- | --- |
| [既存のトポロジーを参照](examples/data-sources/shumoku_topology/data-source.tf) | `data "shumoku_topology"` | ID または名前を指定 |
| [監視サービスを登録](examples/resources/shumoku_data_source/resource.tf) | `shumoku_data_source` | プラグイン別の設定を JSON で指定 |
| [監視データを紐付け](examples/resources/shumoku_topology_source/resource.tf) | `shumoku_topology_source` | トポロジーとデータソースの ID が必要 |
| [機器の認証情報を管理](examples/resources/shumoku_credential/resource.tf) | `shumoku_credential` | 秘密値を含む state のアクセス権を制限 |
| [ダッシュボードを作成](examples/resources/shumoku_dashboard/resource.tf) | `shumoku_dashboard` | レイアウトを JSON で指定 |

認証に失敗した場合は、接続先、トークンの有効期限、ロールを確認します。Terraform の state や保存した plan には秘密値が残ることがあります。Git に追加しないでください。
