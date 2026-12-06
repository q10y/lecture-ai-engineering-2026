# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：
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


- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：cloudfront_distribution_id = "E12F3G6JPWA3OS"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
2026-12-05T23:36:44.666000+00:00 2026/12/05/[$LATEST]990ad35b888f4e069a7e3ee4e465c020 Using model: us.amazon.nova-lite-v1:0
2026-12-05T23:36:47.252000+00:00 2026/12/05/[$LATEST]990ad35b888f4e069a7e3ee4e465c020 Bedrock response: {"output": {"message": {"content": [{"text": "松尾研究所は、日本の東京大学に設置されている研究機関の一つで、主に人工知能（AI）や機械学習などの分野で研究を行っています。具体的な研究項目は、以下の通りです。\n\n1. **人工知能（AI）の基礎研究**\n   - 機械学習\n   - 深層学習\n   - 強化学習\n   - 自然言語処理\n\n2. **AIの応用研究**\n   - コンピュータービジョン\n   - 音声認識\n   - 翻訳技術\n   - 推薦システム\n\n3. **AI倫理と社会影響**\n   - AIの社会的影響\n   - フェアなAI\n   - AIのガバナンス\n\n4. **AIと生物学の融合**\n   - 神経科学とAI\n   - バイオインフォマティクス\n   - 生体認証技術\n\n5. **ロボティクス**\n   - 自動運転\n   - ロボットビジョン\n   - ロボット学習\n\n6. **大規模データ分析**\n   - ビッグデータ解析\n   - データマイニング\n   - データ可視化\n\n7. **AI教育**\n   - AIリテラシーの普及\n   - 教育用AIツールの開発\n\nこれらの研究項目は、AI技術の基礎から応用まで幅広くカバーしており、これらの技術を社会に還元する目的で行われています。具体的な研究内容や進捗状況は、研究所のウェブサイトや研究論文などで確認することができます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 10, "outputTokens": 367, "totalTokens": 377, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T23:36:47.267000+00:00 2026/12/05/[$LATEST]990ad35b888f4e069a7e3ee4e465c020 REPORT RequestId: 5ec86f5d-c7f4-4e83-9aa1-ba2a21b75708    Duration: 4532.09 msBilled Duration: 4862 ms Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 329.37 ms

- 気づき・疑問：
S3に置いたstateを読むため、terraform outputにもAWS認証が必要だと分かった。SSOの期限切れやAWS_PROFILEの未設定で失敗すると関数名が空になり、ロググループがないという別のエラーに見えた。最初に出たエラーから原因を確かめることが大切だと感じました。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：
  - 演習でデプロイしたアプリを使い、宿題の「基礎」として動作・公開範囲・構成・月額試算を確認した
  - 作業前に SSO ログインの期限切れと AWS_PROFILE の未設定で terraform output が失敗したため、
    `aws sso login --use-device-code --profile lecture-practical-ai-engineering` と
    `export AWS_PROFILE=lecture-practical-ai-engineering` で直してから進めた
  - 画面から質問を 3 回送り（2 回目と 3 回目は同じ会話の続き）、Lambda のログを確認した
  - ログインせずに curl で API を呼び、401 になることを確認した
  - `terraform state list` で作成済みのリソースを確認し、役割ごとに整理した
  - ログの usage と Bedrock の単価から、推論の月額を試算した
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  **動作**（`aws logs tail ... --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT ?Switching'` の結果から）

  | # | 時刻（UTC） | モデル | 入力 | 出力 | stopReason | Duration | 備考 |
  |---|---|---|---|---|---|---|---|
  | 1 | 2026-12-05 23:36:44 | us.amazon.nova-lite-v1:0 | 10 | 367 | end_turn | 4532.09 ms | コールドスタート（Init 329.37 ms） |
  | 2 | 2026-12-05 23:45:14 | us.amazon.nova-lite-v1:0 | 15 | 512 | max_tokens | 4956.21 ms | コールドスタート（Init 348.66 ms） |
  | 3 | 2026-12-05 23:46:10 | us.amazon.nova-lite-v1:0 | 552 | 512 | max_tokens | 2558.66 ms | ウォーム（2 と同じ実行環境） |

  - `Switching to the shared Bedrock role` は出ておらず、自分のアカウントの Bedrock で動いた
  - メモリは 128 MB を割り当て、最大使用量は 90 MB
  - 3 回目は入力が 552 トークンに増えた。2 回目の質問（15）と回答（512）が会話の履歴として送られたため
  - 2 回目と 3 回目は出力が 512 で `max_tokens`。maxTokens の上限で回答が途中で切れている
  - 実行時間の大半は Bedrock の応答待ち（Using model から Bedrock response までが約 2.5〜3 秒）
  - 1 回目から約 8 分空いたあとの 2 回目は、新しいログストリームでコールドスタートになった

  **公開範囲**
  - 画面の URL：誰でも開けるが、表示されるのはログイン画面だけ
  - サインアップ：画面に Create Account がなく、できない。ログインできるのは allowed_emails のアドレスだけ
  - API：トークンなしで POST すると `HTTP/2 401`、`x-amzn-errortype: UnauthorizedException`、
    本文は `{"message":"Unauthorized"}`（2026-12-05 23:48:29 UTC）。
    API Gateway の Cognito オーソライザーが拒否しており、この時刻の Lambda のログはない（Lambda も Bedrock も呼ばれない）
  - ログインしないとできないこと：質問の送信と回答の取得（Bedrock の呼び出し）
  - `access-control-allow-origin: *` なので、どのサイトからでも API に届く。ただし認証で止まる

  **構成**（`terraform state list` のうち、管理しているリソースは 36 個。data は読み取りだけ）

  | 役割 | AWS のサービス | リソース |
  |---|---|---|
  | 画面の配信（CDN） | CloudFront | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
  | 画面ファイルの保存 | S3 | `aws_s3_bucket.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend[...]`（js・css） |
  | 利用者の認証 | Cognito | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
  | API の入口 | API Gateway | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`、CORS 用の `options` と `gateway_response` |
  | アプリの処理 | Lambda | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda` |
  | 回答の生成 | Bedrock（Nova Lite） | `aws_iam_role_policy.chat_lambda_bedrock`（InvokeModel の権限。モデル ID は Lambda の環境変数） |
  | ログ | CloudWatch Logs | `aws_cloudwatch_log_group.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic` |

  - Bedrock は Terraform でリソースを作らず、Lambda に呼び出す権限を付けて使っている

  **月額試算**（推論のみ、無料利用枠を引く前）
  - モデル：us.amazon.nova-lite-v1:0（`terraform output model_id`）
  - 単価（100万トークンあたり、US・On-Demand Standard）：入力 $0.06、出力 $0.24（Amazon Bedrock の料金ページで確認、2026-12-06）
  - 質問数の仮定：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回／月
  - 1 回あたりのトークン数（ログの usage から）
    - ケース A（単発の質問）：入力 15、出力 512
      → 20,000 × (15 × 0.06 + 512 × 0.24) ÷ 1,000,000 ≒ **$2.48／月**
    - ケース B（会話を続けた場合、3 回目の値）：入力 552、出力 512
      → 20,000 × (552 × 0.06 + 512 × 0.24) ÷ 1,000,000 ≒ **$3.12／月**
  - 前提と考察
    - 出力は maxTokens の 512 が上限なので、1 回あたりの出力費用には上限がある
    - 入力は会話が続くほど履歴の分だけ増える（2 回目 15 → 3 回目 552）。長い会話が多いと、入力の費用が大きくなる
    - 今回は費用の大部分が出力（ケース A で約 99%、ケース B で約 79%）
    - Lambda（実行回数と GB-秒）、API Gateway（リクエスト数）、CloudFront（転送量とリクエスト数）、S3、
      CloudWatch Logs（取り込みと保存）にも利用量に応じた料金がかかる。無料利用枠の条件は別に確認する

- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI（Claude）を使った箇所：
    - SSO トークンの期限切れ、AWS_PROFILE の未設定、`terraform output -raw` の改行なしの表示について、エラーの原因の説明と対処の提案
    - 基礎の進め方の整理、ログ・curl・state list の読み取り結果の表への整理、月額試算の計算式と Nova Lite の単価の調査、この記録の下書き
  - 自分で確かめた範囲：
    - すべてのコマンドを自分で実行し、出力を目で確認した（ログイン、ログ、curl、state list、model_id）
    - 画面からのログインと質問・回答、サインアップのタブがないこと
    - 単価を Amazon Bedrock の公式料金ページで確認した
    - AI がまとめた表の数値（トークン数、時刻、実行時間）を、元のログと照らし合わせた
- 気づき・疑問：
 - 気づき
    - state を S3 に置いているので、`terraform output` を実行するだけでも AWS の認証が必要だった。SSO の期限切れで関数名が空になり、「ロググループがない」という別のエラーに見えたので、最初に出たエラーから順に原因を確かめることが大切だと分かった
    - 会話を続けると履歴が入力に含まれ、入力トークンが 15 から 552 に増えた。料金は会話の長さに左右される
    - 回答が maxTokens（512）で途中で切れていた。画面では気づきにくく、ログの stopReason を見て初めて分かった
    - 401 は API Gateway で止まり、Lambda も Bedrock も呼ばれない。認証の前で止めれば、不正なアクセスに料金がかからない
    - しばらく使わないとコールドスタートになり、初回の応答が遅くなった
  - 疑問
    - 会話が長くなったときに、入力トークン（費用）の増加をどう抑えるとよいか（履歴の件数の制限や要約など）
    - maxTokens をいくつにすれば、回答の品質と費用の釣り合いが取れるか
  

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

- 片付けの状況：済 
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
