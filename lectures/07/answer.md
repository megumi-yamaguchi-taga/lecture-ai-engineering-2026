# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
Plan: 36 to add, 0 to change, 0 to destroy.

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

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
Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：
E1SQLG0EDAQCNZ
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
```text
2026-12-13T09:19:20.304000+00:00 2026/12/13/[$LATEST]65ee014ec62446f386abb937870fc7af Using model: us.amazon.nova-lite-v1:0 2026-12-13T09:19:26.770000+00:00 2026/12/13/[$LATEST]65ee014ec62446f386abb937870fc7af Bedrock response: {"output": {"message": {"content": [{"text": "日本髪（例えば振袖や浴衣に合わせて結う髪型など）につけるものは、その種類と場面によって異なります。一般的な日本髪の髪飾りには以下のようなものがあります：\n\n1. **櫛（こうし）**：古典的な日本髪の基本アイテム。様々なデザインや色があり、着物や場面に合わせて選びます。\n\n2. **簪（かんざし）**：髪を留めるための飾り。様々なデザインがあり、花、動物、伝統的な模様などが描かれています。\n\n3. **髪留め（かみどめ）**：櫛や簪に代わる現代的な髪飾り。簡単に留められ、便利です。\n\n4. **房飾り（ふさかざり）**：結った髪の端に付ける飾り。色やデザインも多様です。\n\n5. **帯締め・帯留め**：帯に合わせて使用する帯締めや帯留めも、日本髪に合わせることがあります。\n\n6. **ヘアバンド**：現代風のアレンジに使用されることもある、柔らかいヘアバンド。\n\n7. **その他小物**：小さなビーズやラインストーンなど、細かい装飾も用いられます。\n\nそれぞれの髪飾りは、以下の要素に注意して選ぶと良いでしょう：\n\n- **場面や機会**：結婚式、お祭り、お茶会など、どのような場面で使用するか。\n- **着物の種類**：振袖、留袖、浴衣、訪問着など、どの着物に合わせるか。\n- **季節**：春夏秋冬、それぞれに合った色やデザインを選ぶ。\n- **個人の好み**：自分らしさを表現する飾りを選ぶ。\n\nまた、日本髪は結う髪の長さや形によっても、必要な髪飾りの種類が変わってくるので、その点も考慮しましょう。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 11, "outputTokens": 430, "totalTokens": 441, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T09:19:26.785000+00:00 2026/12/13/[$LATEST]65ee014ec62446f386abb937870fc7af REPORT RequestId: d5cf94f5-10f1-488c-8c3a-7a7c12560c2c    Duration: 8243.20 ms    Billed Duration: 8574 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 329.87 ms
```

- 気づき・疑問：
コード（Terraform）を実行するだけで、認証（Cognito）、配信（CloudFront / S3）、API（API Gateway）、AI 処理（Lambda / Bedrock）まで全36個のリソースが一括で構築され、未認証アクセスが 401 で確実に遮断される仕組みを実体験できた。また、.gitignore により機密ファイル（terraform.tfvars や day7.tfplan）が Git 管理から除外される一方、ローカルの Terraform 実行時にはそのまま設定値として読み込まれる役割分担が明確になった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
初回デプロイを完了し、ブラウザおよび curl によるログイン前後の動作・認証制御を確認した。CloudWatch Logs から使用モデル・トークン数・実行時間を取得し、terraform state list で構築された全36リソースの構成を整理したうえで、Amazon Bedrock の公式単価に基づく月額利用料の試算を行った。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作： 2026-12-13T09:19:20（UTC）のアクセスで、使用モデル us.amazon.nova-lite-v1:0、入力 11 トークン・出力 430 トークン（合計 441 トークン）、実行時間 8243.20 ms（うちコールドスタート初期化 329.87 ms）、使用メモリ 92 MB / 128 MB をログで確認。

公開範囲： 画面 URL（CloudFront）はインターネット上の誰でもログイン画面までアクセス可能だが、セルフサインアップは無効であり、allowed_emails に事前登録されたユーザーのみログインできる。API（/chat）は Cognito 認証が必須で、未ログインの直接リクエストは 401 Unauthorized で遮断される。

構成（terraform state list より全36リソース）：

画面配信・保管：aws_cloudfront_distribution.website、aws_cloudfront_origin_access_control.website、aws_s3_bucket.website ほかバケット設定・フロントエンド資産（index.html、config.js、CSS/JS）計9リソース

認証：aws_cognito_user_pool.chatbot、aws_cognito_user_pool_client.chatbot、aws_cognito_user.allowed[0]（計3リソース）

API 受付：aws_api_gateway_rest_api.chatbot、aws_api_gateway_authorizer.cognito、aws_api_gateway_resource.chat、aws_api_gateway_method.chat_post、aws_api_gateway_integration.chat_post、aws_api_gateway_stage.prod ほか CORS・デプロイ設定計18リソース

推論実行・権限・ログ：aws_lambda_function.chat、aws_lambda_permission.api_gateway、aws_iam_role.chat_lambda、aws_iam_role_policy.chat_lambda_bedrock、aws_iam_role_policy_attachment.chat_lambda_basic、aws_cloudwatch_log_group.chat_lambda（計6リソース）

月額試算：

前提：利用者 100 人 × 1 日 10 回 × 20 日 ＝ 月間 20,000 回、1 回あたりのトークン数は実測ログと同じく入力 11 トークン・出力 430 トークンと仮定。

単価（Amazon Nova Lite / us-east-1）：入力 $0.06 / 100万トークン、出力 $0.24 / 100万トークン。

計算式：20,000 ×（11 × $0.06/1,000,000 ＋ 430 × $0.24/1,000,000）＝ $0.0132 ＋ $2.064 ＝ 約 $2.08 / 月（約 312 円 ※1ドル150円換算）。

その他：Lambda・API Gateway・CloudFront・S3・CloudWatch Logs にも従量課金が発生するが、月間 20,000 リクエスト規模であれば各サービスの AWS 無料利用枠内にほぼ収まる見込み（ただし会話を続けると過去の履歴が入力に加算されるため、実際の入力トークン数と料金は増加する）。

- AI ツールを使った箇所と、自分で確かめた範囲：
AI ツールを使った箇所：ターミナル操作手順の確認、ログ結果の読み解き、構成リソースの分類と月額試算式の整理。

自分で確かめた範囲：AWS SSO ログインと terraform plan / apply の実行、ブラウザからのログイン・質問送信、未認証 curl での 401 確認、CloudWatch Logs および terraform state list の実出力の確認。

- 気づき・疑問：
推論単価が極めて低いため、1日1,000回（月2万回）規模の社内・限定向けチャットでも Bedrock の月額推論コストは数百円程度に収まることが試算できた。一方で、実際の運用では会話履歴が累積して入力トークン数が増える点や、発展課題の完了まで環境を残す間の固定費・微少課金管理を意識する必要がある。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況： 後で行う（予定の時期：2026年12月20日）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
