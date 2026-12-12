# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
  - Plan: 36 to add, 0 to change, 0 to destroy.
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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }

```

- STEP 4 の apply の最後の行：
  - Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：
  - cloudfront_distribution_id = "E3O55JUXB5SR1L"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
  - HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-12T08:30:47.756000+00:00 2026/12/12/[$LATEST]c7c943793fc4491c858f316186501cda Using model: us.amazon.nova-lite-v1:0
2026-12-12T08:30:52.679000+00:00 2026/12/12/[$LATEST]c7c943793fc4491c858f316186501cda Bedrock response: {"output": {"message": {"content": [{"text": "第2回講義の内容は、前回の講義の続きから始まり、新しいトピックへと展開していくことが多いでしょう。ただし、具体的な内容は講座やカリキュラムによって大きく異なります。以下は一般的な大学や専門学校での第2回目の講義の例です：\n\n### 一般的な第2回講義の内容\n\n#### 1. **前回の復習**\n   - 前回の講義で取り上げたトピックの復習\n   - 重要なポイントや疑問点の確認\n\n#### 2. **新しいトピックの導入**\n   - 新しい章やセクションの開始\n   - 基礎概念や理論の説明\n\n#### 3. **詳細な解説**\n   - 理論や概念の詳細な説明\n   - 実践的な例やケーススタディの紹介\n\n#### 4. **演習問題**\n   - 理解度を確認するための簡単な問題や演習\n   - グループワークやディスカッション\n\n#### 5. **質問時間**\n   - 学生からの質問に講師が答える時間\n\n#### 6. **宿題の説明**\n   - 次回の講義までに準備すべき課題や宿題の説明\n\n### 具体例\n\n#### 情報科学の講義\n- **復習:** 第1回で学んだコンピュータの基本概念やプログラミング言語の基礎\n- **新しいトピック:** アルゴリズムとデータ構造の基本\n- **詳細な解説:** 配列、リスト、スタック、キューなどのデータ構造の説明とそれぞれの用途\n- **演習問題:** 簡単なアルゴリズムの問題を解く演習\n- **質問時間:** アルゴリズムやデータ構造に関する質問に答える\n- **宿題:** 次の講義までに特定のデータ構造に関する簡単なプログラムを書く\n\n#### 経済学の講義\n- **復習:** 経済学の基本概念や市場メカニズムの概要\n- **新しいトピック:** 需要と供給の法則\n- **詳細な解説:** 需要曲線と供給曲線の説明、市場均�"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 8, "outputTokens": 512, "totalTokens": 520, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-12T08:30:52.697000+00:00 2026/12/12/[$LATEST]c7c943793fc4491c858f316186501cda REPORT RequestId: 4373cdf2-723b-41c6-b85e-a890ef9f6d66    Duration: 6747.92 ms     Billed Duration: 7089 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 340.16 ms

```

- 気づき・疑問：
  - 認証関連をブラウザのみに対して上手く制限できるんだと思った。
  - 昨今のアクセストークン関連も同じようにできるのだろうか

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと： 手順のとおり基礎を実施
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作
    1. モデルが選択される
    2. LLMのサービスであるBedrockから応答が来る
       1. 応答に使用されたトークンが返ってくる

          ```txt
          {"inputTokens": 8, "outputTokens": 512, "totalTokens": 520, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
          ```

       2. 使用されたリソースが記録される
  - 公開範囲
    - URLを知らないとアクセスできない
    - API利用
      - URLは作成されているが、401でサーバーに拒否されている
    - 他のメールアドレス
      - 使用出来なかった
    - ログインしないとチャット画面に進めない
  - 構成
    - CloudFront: aws_cloudfront_distribution.website
      - react-build をアップロードした S3 バケットを配信する。
      - S3 を直接公開せず、OAC を介して CloudFront だけが読み取れる。
    - Cognito: aws_cognito_user_pool.chatbot、aws_cognito_user.allowed
      - allowed_emails に登録したメールアドレスだけが利用できる。
      - 自己サインアップは無効で、ブラウザから新規登録できない。
    - API Gateway: aws_api_gateway_rest_api.chatbot、POST /chat
      - Cognitoトークンのないリクエストは401/403で拒否される。
    - Lambda: aws_lambda_function.chat
      - リクエストと会話履歴を検証し、Bedrock を呼ぶ。
      - モデルIDは環境変数 MODEL_ID に設定される。
    - Bedrock: Amazon Nova Lite
      - terraform output model_id の値をログと照合した。
    - CloudWatch Logs:
      - 使用モデル、応答、トークン数、実行時間を記録する。
  - 月額試算
    - 利用者100人 × 1日10回 × 20日 = 月20,000回と仮定
    - 実測値は入力8トークン、出力512トークン
    - Amazon Nova Liteの単価は入力$0.06、出力$0.24（1百万トークンあたり）
    - 月間入力：20,000 × 8 = 160,000トークン
    - 月間出力：20,000 × 512 = 10,240,000トークン
    - 推論月額：0.16 × $0.06 + 10.24 × $0.24 = 約$2.47
    - Lambda、API Gateway、CloudFront、S3、CloudWatch Logsの料金は含まず、無料利用枠も適用前の推論コスト
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツールを使用
    - 構成についての調査と回答生成
    - 月額試算の実施
  - 自分で確かめた範囲
    - AI ツールを使用していない作業すべて
- 気づき・疑問：
  - ログで見える範囲と見えない範囲があることが分かった。
    - モデルの回答が返ってきているが、どのツールをどのように使ったかなどは分からない。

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
