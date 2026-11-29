# SAMの選定理由
### 1. なぜ「サーバーレス主体構成」にSAMが向いているのか？

#### ① サーバーレス特有のリソースを「直感的」に記述できる

通常のCloudFormationやTerraformでは、API GatewayとLambdaを連携させるために「APIの定義」「メソッドの定義」「統合（Integration）の設定」「Lambda側の実行権限（`AWS::Lambda::Permission`）」など、煩雑なボイラープレート（定型文）を大量に書く必要があります。
SAMはサーバーレスに特化しているため、`Transform: AWS::Serverless-2016-10-31` を宣言し、Lambdaのプロパティに `Events` を数行書くだけで、これらを**裏側で自動的に一括構築・配線**してくれます。

#### ② サーバーレスのライフサイクルに最適化されたビルド・デプロイ

* **`sam build`**: TypeScriptやPythonなどの依存関係（`node_modules` や pipパッケージ）を自動でパッケージングしやすい形にビルドしてくれます。
* **`sam local`**: ローカルのDocker環境を使って、API Gateway ＋ Lambda の挙動をそのままエミュレート実行・デバッグできます。サーバーレス特有の「デプロイしないと動作確認できない」というストレスを大幅に軽減できます。

---

### 2. コスト面でのメリット・特徴

* **SAM自体の利用料は「無料」**
* SAMはあくまで開発・デプロイを補助するツール（CloudFormationの拡張）であるため、SAMを使うこと自体に追加コストは一切かかりません。


* **完全な従量課金によるコスト最適化**
* LambdaもAPI Gatewayも、**「リクエストが処理された時間・回数」にしか費用が発生しない完全な従量課金制**です。
* 開発環境や、アクセスが少ない社内ツール、夜間に使われないAPIなどであれば、維持費（サーバー代）が「0円」になります。


* **複数API構成時のコスト管理のしやすさ**
* SAMテンプレート内で関数ごとにリソースが明確に分かれるため、どのエンドポイント（Lambda）にどれだけのメモリやタイムアウトを設定しているかが一目でわかり、コストの無駄（オーバースペックなメモリ割り当てなど）を最適化しやすくなります。



---

### 3. セキュリティ面のメリット・注意点

#### 【メリット】

* **最小権限の原則（Least Privilege）を自動化しやすい**
* SAMでは、Lambda関数ごとに個別のIAMロールを暗黙的（Implicit）または明示的に簡単に割り当てることができます。「このAPIのLambdaには、特定のDynamoDBテーブルへの読み書き権限だけを与える」といった制御を関数単位でクリーンに分離できます。


* **セキュリティ設定のテンプレート化・コードレビュー**
* API Gatewayの認可設定（CognitoオーソライザーやIAM認証、Lambdaオーソライザーなど）をコードとしてGit管理できるため、意図しない公開設定を防ぎ、チームでのセキュリティレビューが容易になります。



#### 【注意すべきポイント】

* **暗黙的なIAMロールの生成に注意する**
* SAMは非常に便利で、設定を省略するとLambdaに必要な最小限のIAMロールを自動生成してくれますが、複雑なポリシー（別サービスの別リソースへのアクセスなど）が絡む場合は、自動生成に頼らず明示的に `Policies` プロパティやカスタムIAMロールを定義する必要があります。


* **APIのエンドポイント露出管理**
* デフォルトのAPI Gateway作成ではパブリックなエンドポイントになるため、社内向けや特定クライアント向けのAPIであれば、リソースポリシーによるアクセス元IPの制限や、WAF（AWS WAF）の連携をSAMテンプレート側で適宜追加・設定する意識が必要です。

---

### 4. 実際に動かす最小デモ

`AWS/SAM/demo` 配下に、Lambda + API Gateway の最小構成を作成しました。

#### 1) デモプロジェクトを確認する

```bash
cd AWS/SAM/demo
ls -R
```

#### 2) テンプレートの検証

```bash
sam validate
```

#### 3) ビルド

```bash
sam build
```

#### 4) ローカル関数を実行

```bash
sam local invoke HelloApiFunction --event events/event.json
```

#### 5) ローカルAPIを起動してブラウザ / curl で確認

Docker が入っている環境で実行します。

```bash
sam local start-api
```

別ターミナルで:

```bash
curl "http://127.0.0.1:3000/hello?name=SAM"
```

#### 6) AWSへデプロイ

```bash
sam deploy --guided
```

このデモでは、`/hello` に対して `GET` を受け、`name` クエリを使って応答を返すだけの最小構成です。実際にSAMでAPI GatewayとLambdaが自動で繋がる様子を、数ファイルで体験できます。

---

### 5. 既存のAPI Gateway + Lambda を SAM 化する一般的な流れ

コンソールで手動作成した既存の構成からSAMテンプレートを起こす場合、大まかに以下の手順で行います。

1. **APIのOpenAPI定義をエクスポートする**
   * API Gateway のコンソールから「OpenAPI 3.0（API Gateway拡張付き）」を選択してYAMLファイルをダウンロードします。
2. **Lambdaのコードをダウンロードする**
   * Lambda のコンソールからコードのZIPをダウンロードします。
3. **SAMテンプレート（`template.yaml`）を新規作成し、組み込む**
   * 新規に `sam init` などでベースのテンプレートを作り、そこにエクスポートしたOpenAPI定義を組み込む（`AWS::Serverless::Api` や `AWS::Serverless::HttpApi` の `DefinitionBody` もしくは `DefinitionUri` に指定する）か、手動で `Events` 定義を書き起こします。

完全なワンクリックでのSAMエクスポート機能はAWSコンソールには備わっていないため、APIのルーティング定義（OpenAPI）をエクスポートし、それをベースにSAMテンプレートを記述・整理していくのが一般的なアプローチとなります。

この流れは、既存のAPI GatewayとLambdaを「コードとして再構成し、Git管理可能な形に変換する」ための実務上の標準的な進め方です。

---

### 6. develop環境とprod環境の管理・デプロイ

#### `template.yaml` と `samconfig.toml` の役割

* **`template.yaml`**: Lambda、API Gateway、IAMロールなど、AWSに作成するリソースとその構成を定義します。環境変数やIAM権限もここで宣言します。
* **`samconfig.toml`**: `sam build` や `sam deploy` で使うSAM CLIの設定を保存します。リージョン、CloudFormationスタック名、デプロイ用S3設定、テンプレートのParameterに渡す環境別の値などを記載します。AWSリソースそのものを定義するファイルではありません。

#### 同じテンプレートを使う理由

developとprodでテンプレートを複製すると、片方だけ修正されて構成に差が生じる「環境ドリフト」が起きやすくなります。原則として、**同じ `template.yaml` とアプリケーションコードを使い、環境差分はParameterや環境別設定で切り替えます**。

これにより、developで検証した同じ変更をprodへ昇格でき、環境ごとのコード差分や手作業による設定漏れを抑えられます。CloudFormationスタックは `myapp-dev` と `myapp-prod` のように分け、可能であればAWSアカウントも分離します。

例として、テンプレートに環境名とParameter Storeのパラメーター名を渡すParameterを定義できます。以下は既存テンプレートに追加する部分の抜粋です。

```yaml
Parameters:
  Environment:
    Type: String
    AllowedValues:
      - dev
      - prod
  NotificationEmailParameterName:
    Type: String

Resources:
  HelloApiFunction:
    Type: AWS::Serverless::Function
    Properties:
      Environment:
        Variables:
          APP_ENV: !Ref Environment
          NOTIFICATION_EMAIL_PARAMETER_NAME: !Ref NotificationEmailParameterName
```

`samconfig.toml`には、環境ごとのデプロイ先とParameter値を設定します。ここには秘密の値ではなく、Parameter Storeの名前やSecrets ManagerのARNを指定します。

```toml
version = 0.1

[default.global.parameters]
region = "ap-northeast-1"

[dev.deploy.parameters]
stack_name = "myapp-dev"
resolve_s3 = true
s3_prefix = "myapp-dev"
capabilities = "CAPABILITY_IAM"
confirm_changeset = true
parameter_overrides = "Environment=\"dev\" NotificationEmailParameterName=\"/myapp/dev/notification-email\""

[prod.deploy.parameters]
stack_name = "myapp-prod"
resolve_s3 = true
s3_prefix = "myapp-prod"
capabilities = "CAPABILITY_IAM"
confirm_changeset = true
parameter_overrides = "Environment=\"prod\" NotificationEmailParameterName=\"/myapp/prod/notification-email\""
```

環境を指定してデプロイします。

```bash
sam deploy --config-env dev
sam deploy --config-env prod
```

#### 機密情報をGit管理しない

チーム共有する `template.yaml` や `samconfig.toml` に、パスワード、APIキー、SMTP認証情報などの**機密情報そのものを記載しない**でください。これらはSecrets Manager、またはSSM Parameter Storeの`SecureString`に保存します。Lambdaの環境変数には値そのものではなく、SecretのARNやParameter名を設定し、Lambda実行時にAWS SDKから取得します。Lambdaの実行ロールには、対象のSecretまたはParameterだけを読み取れる最小権限を付与してください。取得した値をログに出さず、必要に応じてLambda実行環境内でキャッシュします。

通知先メールアドレスのような設定値は、必ずしもSecrets Managerに入れる必要はありません。公開しても問題のない設定なら環境変数、環境別に集中管理したい値ならSSM Parameter Storeの`String`が候補です。個人情報として扱う場合は、保存先に加えてアクセス権限やログへの出力も確認します。

| 観点 | SSM Parameter Store | AWS Secrets Manager |
|---|---|---|
| 主な用途 | 環境設定、接続先、通知先など | パスワード、APIキー、認証情報などの秘密 |
| 暗号化 | `SecureString`を利用可能 | 保存されたシークレットを暗号化 |
| ローテーション | 値の更新は可能。自動ローテーションは主目的ではない | 自動ローテーション機能があり、対応するサービスと連携しやすい |
| コストの目安 | StandardパラメーターはStandard throughputで追加料金なし。Advancedは保存数やAPI利用に応じて課金 | シークレットの保存数とAPI利用に応じて課金 |

料金はリージョンや利用形態によって異なります。最新の料金は[Parameter Storeの料金](https://aws.amazon.com/systems-manager/pricing/#Parameter_Store)と[Secrets Managerの料金](https://aws.amazon.com/secrets-manager/pricing/)を確認してください。暗号化にカスタマー管理KMSキーを使う場合は、KMSの料金も別途確認します。

#### GitHub Actionsでのデプロイ

チーム運用では、GitHub Actionsで`sam validate --lint`、ビルド、テストを実行し、developへのマージでdevへデプロイ、prodへのデプロイは承認後に行う構成が一般的です。GitHub ActionsからAWSへの認証にはOIDCを使い、長期利用するAWSアクセスキーをGitHubに保存しないようにします。

なお、このリポジトリのルート`.gitignore`では`samconfig.toml`を無視しています。環境別のスタック名やParameter名など、機密情報を含まない設定をチーム共有する場合は、追跡対象にできるよう`.gitignore`を見直してください。`.aws-sam/`はビルド生成物なので、引き続きGit管理対象外にします。

このデモの[`template.yaml`](demo/template.yaml)では`APP_ENV: dev`が固定され、`FunctionName: HelloApiFunction`も固定されています。環境を分ける際は`APP_ENV`を上記のようにParameter化し、FunctionNameは省略してスタックごとにSAMが生成する名前を使うか、環境名を含む一意な名前にします。

#### 今後の作業手順

1. **環境変数を棚卸しする**: Lambda関数ごとに値を確認し、通常設定・個人情報・認証情報などに分類して、不要な値を特定します。
2. **保存先を決める**: 通常設定は環境変数またはParameter Storeの`String`、暗号化して扱う値は`SecureString`、自動ローテーションが必要な認証情報はSecrets Managerを候補にします。
3. **環境ごとに値を登録する**: dev/prodそれぞれのAWS環境にParameterやSecretを作成します。値そのものはGitやチケット、ログに記載しません。
4. **テンプレートとアプリを更新する**: `template.yaml`にはParameter名やSecret ARNを渡す設定と、対象だけを読める最小権限を定義します。
5. **デプロイ設定を更新する**: `samconfig.toml`に環境別のスタック名やParameter名・Secret ARNを設定します。値そのものは記載しません。
6. **devで検証してからprodへ反映する**: `sam validate --lint`、ビルド、テストを実行し、devで動作確認した同じ変更を承認後にprodへデプロイします。問題ないことを確認してから、Lambdaに残っている旧環境変数を削除します。