# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：

```text
Plan: 36 to add, 0 to change, 0 to destroy.
```

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：

```text
Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
```

- STEP 4 の `cloudfront_distribution_id`：`E3931BGT6VIVPV`

- STEP 5 のログイン前の API の結果：

```text
HTTP/2 401
```

- STEP 5 の Lambda のログ：

```text
2026-12-07T16:49:29.808000+00:00 2026/12/07/[$LATEST]d9a2bf80c78d432f92652000bb4b8642 Using model: us.amazon.nova-lite-v1:0
2026-12-07T16:49:31.606000+00:00 2026/12/07/[$LATEST]d9a2bf80c78d432f92652000bb4b8642 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！私には以下のようなことができます：\n\n1. **情報提供**: 多様なトピックに関する質問に答えます。\n2. **アドバイス**: 一般的なアドバイスを様々な分野で提供します（健康、テクノロジー、教育など）。\n3. **文章作成**: メール、エッセイ、レポート、ブログ記事などの作成を支援します。\n4. **言語翻訳**: 日本語と他の言語（英語、スペイン語、フランス語など）の間で翻訳します。\n5. **学習支援**: 勉強のヒントや資源の紹介、問題解決のサポートを行います。\n6. **クリエイティブなアイデア**: アイデア出しや問題解決のための創造的な提案をします。\n7. **時事問題**: 最新のニュースやトレンドに関する情報を提供します（提供可能な範囲内で）。\n\nその他にも様々な質問やリクエストにお応えできるかもしれません。何か具体的なニーズがあれば教えてください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 15, "outputTokens": 221, "totalTokens": 236, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T16:49:31.608000+00:00 2026/12/07/[$LATEST]d9a2bf80c78d432f92652000bb4b8642 REPORT RequestId: 16a4fd31-5918-4ad9-ba28-4b3b1ea1a9bb Duration: 3572.92 ms Billed Duration: 3911 ms Memory Size: 128 MB Max Memory Used: 90 MB Init Duration: 337.99 ms
```

- 気づき・疑問：
  - Terraformのplanで作成対象と権限を確認してから、保存した計画をapplyできた。
  - 画面用のCloudFront URLとAPI用のURLを取り違えたが、用途の違いを確認して解決した。
  - 画面で回答が返ることに加え、認証情報なしのAPIアクセスが401になることも確認できた。

## 宿題

- どこまで進んだか：基礎
- やったこと：
  - 講座用AWSアカウントにSSOで接続し、Studentロールと実行先を確認した。
  - state用S3バケットを作成し、フロントエンドをビルドした。
  - Terraformで36件のリソースを作成した。
  - 招待メールを使ってログインし、日本語の質問に回答が返ることを確認した。
  - 認証なしのAPIアクセスと、CloudWatch Logsの記録を確認した。
  - 課題の記録後、Terraformのリソース36件とstate用S3バケットを削除した。

- 基礎の記録：

### 動作

- 確認した質問：「こんにちは。あなたにできることを簡潔に教えてください。」
- 情報提供・文章作成・翻訳などを挙げた日本語の回答が返った。
- ログの開始時刻：2026-12-07 16:49:29 UTC（日本時間2026-12-08 01:49:29）
- モデル：`us.amazon.nova-lite-v1:0`
- 入力15トークン、出力221トークン、合計236トークン。
- 終了理由：`end_turn`
- Lambda実行時間：3,572.92ms。初期化時間：337.99ms。
- メモリ設定128MB、最大使用量90MB。

### 公開範囲

以下は、削除前に確認した構成と動作である。

- CloudFrontの画面はURLを知っていればアクセスできるが、チャットを利用するにはログインが必要。
- チャットのPOST APIにはCognito認証が設定されている。
- 認証情報なしのPOSTリクエストは401で拒否された。
- 許可したメールアドレスのユーザーを管理側で作成する構成で、自由なサインアップはできない。
- 画面保存用S3バケットは一般公開を禁止し、CloudFront経由で配信する。

### 構成

削除前に、`terraform state list`で以下のリソースを確認した。

| 役割 | 主なリソース |
|---|---|
| 画面の配信 | `aws_cloudfront_distribution.website` |
| 画面ファイルの保存 | `aws_s3_bucket.website`、`aws_s3_object.frontend`、`aws_s3_object.index_html` |
| 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
| APIの入口と認証 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_method.chat_post` |
| アプリの処理 | `aws_lambda_function.chat` |
| Bedrockの呼び出し権限 | `aws_iam_role_policy.chat_lambda_bedrock` |
| ログ | `aws_cloudwatch_log_group.chat_lambda` |

回答生成にはAmazon BedrockのNova Liteを使用した。Terraformのstateは、アプリ用とは別のS3バケットに保存した。

### 月額試算

無料利用枠を引く前の推論料金を試算した。

- 仮定：100人 × 1日10回 × 月20日＝月20,000回。
- 1回の入力／出力：今回の実測値15／221トークンを使用。
- Nova Liteの単価：100万トークン当たり入力0.06 USD、出力0.24 USD。
- 料金の参考：
  - https://aws.amazon.com/bedrock/pricing/
  - https://aws.amazon.com/blogs/machine-learning/prompting-for-the-best-price-performance/
- 確認日：2026-12-08。

```text
入力料金＝20,000 × 15 × 0.06 ÷ 1,000,000
        ＝0.018 USD

出力料金＝20,000 × 221 × 0.24 ÷ 1,000,000
        ＝1.0608 USD

推論料金合計＝1.0788 USD／月（約1.08 USD）
```

短い質問1回の実測を全質問に当てはめた概算であり、平均値の測定ではない。会話履歴や質問・回答が長くなると、トークン数と料金は増える。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs・Cognitoなどの料金は、この推論料金に含めていない。

- AI ツールを使った箇所と、自分で確かめた範囲：
  - AIにはコマンドの説明、エラーの確認、実行結果の整理、月額試算と記録文の作成を支援してもらった。
  - コマンドの実行、実行先の確認、planの確認、画面へのログイン、質問への回答、401応答とログの確認、リソースの削除は自分で行った。

- 気づき・疑問：
  - デプロイ成功だけではなく、認証・回答・ログまで確かめる必要があると分かった。
  - stateをS3に保存することで、Codespacesを作り直してもリソースを管理できる。
  - ログのトークン数を使って料金を試算できるが、実際の利用を見積もるには、複数の質問や会話履歴を含めた測定が必要だと感じた。
  - Codespacesを停止してもAWSのリソースは残るため、アプリの削除とstate用バケットの削除を別に行った。

### 実装 の記録

未実施。

### 発展1 の記録

未実施。

### 発展2 の記録

未実施。

## 片付け

- 片付けの状況：済
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state用バケットの削除：管理中のリソースがないことを確認し、Versions 9件・DeleteMarkers 4件を削除した後、`simplechat-tfstate-<ACCOUNT_ID>-us-east-1`を削除した。
- AWSコンソールでの削除漏れ確認：未確認。