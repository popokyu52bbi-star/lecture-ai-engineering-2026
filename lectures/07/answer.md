# 第7回 解答

# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E2U8PZRGVNH57J`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T09:02:12.757000+00:00 2026/12/05/[$LATEST]1823dd3093f74c52a3e437c5e812b501 Using model: us.amazon.nova-lite-v1:0
2026-12-05T09:02:13.463000+00:00 2026/12/05/[$LATEST]1823dd3093f74c52a3e437c5e812b501 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？質問や話したいことがあれば、どうぞお知らせください。元気に過ごせていますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 34, "totalTokens": 36, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T09:02:13.478000+00:00 2026/12/05/[$LATEST]1823dd3093f74c52a3e437c5e812b501 REPORT RequestId: 9cdbaae0-c0e0-402f-8a3b-bc824434f74f    Duration: 2292.58 ms    Billed Duration: 2558 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 265.26 ms
```

- 気づき・疑問：Terraform で 36 個の AWS リソースをまとめて構築でき、Cognito 認証によって未認証の API リクエストが 401 で遮断されることを確認できた。また、CloudWatch Logs から使用モデル・トークン数・実行時間（Duration）を把握できる点が運用面で重要だと感じた。招待メールが届かない場合でも Cognito の CLI（`admin-set-user-password`）でパスワードを設定してログインできた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：

-以下に記す。
## 宿題

- どこまで進んだか：基礎
- やったこと：
  デプロイしたチャットアプリ（simplechat）について、実際の動作・公開範囲・AWS 構成を確認し、STEP 5 で取得した Lambda ログ（トークン数・実行時間）と Amazon Nova Lite の単価をもとに月額コストを試算した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

  1. **動作**
     - ブラウザから CloudFront の URL にアクセスし、Cognito ユーザー（メールアドレスとパスワード）でログインするとチャット画面が表示される。
     - チャット欄から「こんにちは」と送信すると、API Gateway（`/prod/chat`）経由で Lambda（`simplechat-chat`）が起動し、Amazon Bedrock（`us.amazon.nova-lite-v1:0`）からの返答が画面に表示された。
     - ログ（STEP 5）では、入力 2 トークン・出力 34 トークン・実行時間 2292.58 ms（課金時間 2558 ms、使用メモリ 90 MB / 128 MB）だった。

  2. **公開範囲**
     - **フロントエンド（画面）**：CloudFront 経由でインターネット上に公開されており、URL を知っていればログイン画面までは到達できる。ただし S3 バケット自体はパブリックアクセスをすべてブロックしており、CloudFront の OAC（Origin Access Control）経由でのみ読み取り可能。
     - **認証（Cognito）**：`allow_admin_create_user_only = true` のためセルフサインアップは不可。管理者が作成したユーザー（自分のメールアドレスのみ）だけがログインできる。
     - **バックエンド API（API Gateway）**：`/chat` の `POST` に Cognito Authorizer を設定しているため、有効な認証トークンがないリクエストは `401 Unauthorized` で遮断され、Lambda や Bedrock は呼ばれない。

  3. **構成（処理の流れ）**
     - `ブラウザ` → `CloudFront` → `S3（静的ファイル：index.html / JS / CSS / config.js）`
     - `ブラウザ` → `Cognito User Pool`（認証・JWT トークン取得）
     - `ブラウザ` → `API Gateway（REST API / Cognito Authorizer）` → `Lambda（Python 3.14 / 128 MB / タイムアウト 30 秒）` → `IAM（STS AssumeRole で共有 Bedrock ロールを引き受け）` → `Amazon Bedrock（us.amazon.nova-lite-v1:0）`
     - 実行ログは `CloudWatch Logs`（保持期間 7 日）に出力される。

  4. **月額試算（us-east-1・サーバーレス構成）**
     - **前提（例）**：1 人利用、1 日 10 回 × 30 日 ＝ **月 300 リクエスト**。1 回あたりのトークン数は実測（入力 2 / 出力 34）をベースに、会話履歴が増える分も見込んで **平均 入力 500 トークン / 出力 300 トークン** と仮定。
     - **Amazon Bedrock（Nova Lite）**：入力 $0.06 / 1M トークン、出力 $0.24 / 1M トークン
       - 入力：`300 回 × 500 = 150,000 トークン` → `$0.009`
       - 出力：`300 回 × 300 = 90,000 トークン` → `$0.0216`
       - 小計：**約 $0.03 / 月**（実測の 2 / 34 トークンそのままなら約 $0.0025 / 月）
     - **AWS Lambda**：128 MB × 約 2.6 秒 × 300 回 ＝ 約 98 GB-秒（無料枠：月 100 万リクエスト・40 万 GB-秒の範囲内で **$0**）
     - **API Gateway（REST API）**：300 リクエスト × $3.50 / 100 万リクエスト ＝ **約 $0.001**
     - **CloudFront / S3 / Cognito / CloudWatch Logs**：個人利用の小規模トラフィック・1 ユーザー・ログ保持 7 日のため、いずれも無料枠内または **$0.01 未満**
     - **合計**：**約 $0.03 〜 $0.05 / 月（数円程度）**。完全サーバーレス構成のため、使わない間の固定費がほぼ発生しない点が特徴。

- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツール：Terraform コマンドの確認、Cognito のパスワード設定手順、月額試算の単価整理と文章構成に利用した。
  - 自分で確かめた範囲：`terraform plan` の出力、ブラウザでのログイン・チャット応答、`curl` による 401 遮断、`aws logs tail` による実測トークン数・実行時間を自分の環境で直接確認した。
- 気づき・疑問：
  - サーバーレス構成（CloudFront + S3 + Cognito + API Gateway + Lambda + Bedrock）にすることで、認証と HTTPS を備えたチャットアプリを月額数円レベルで運用できることが分かった。一方で、会話履歴が長くなると毎回の入力トークン数が増えるため、利用人数や履歴の持ち方次第で Bedrock 料金が支配的になる点に注意が必要だと感じた。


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

- 片付けの状況：済
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：（ここに控えた最後の行を貼り付け、アカウント ID を `<ACCOUNT_ID>` に置換）
<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->
