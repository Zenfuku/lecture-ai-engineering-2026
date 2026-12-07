# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック：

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

- STEP 3 の plan の最後の行：
  `Plan: 36 to add, 0 to change, 0 to destroy.`

- STEP 4 の `cloudfront_distribution_id`：
  （E10TPHX5DYQZ4Y）

- STEP 4 の apply の最後の行：
  `Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`

- STEP 5 のログイン前の API の結果：
  `HTTP/2 401`

- STEP 5 の Lambda のログ：

　Using model: us.amazon.nova-lite-v1:0
　
　Bedrock response: {"output": {"message": {"content": [{"text": "もちろんです！次回の講義で活かせそうな内容をいくつかご紹介します。これらのトピックは幅広い分野にまたがっており、興味に合わせて選択してください。\n\n### 1. **データ分析とビジュアライゼーション**\n- **概要**: データ分析の基礎と実践的なスキル、データをビジュアライゼーションする手法。\n- **活用**: ビジネスや科学研究におけるデータ駆動の意思決定プロセスを紹介。\n\n### 2. **人工知能と機械学習の基礎**\n- **概要**: 人工知能と機械学習の基本的な概念とアルゴリズム。\n- **活用**: 最新の研究動向や実践的な応用例を用いて、AIの可能性と限界を理解。\n\n### 3. **プログラミング言語の比較**\n- **概要**: 異なるプログラミング言語（例：Python、JavaScript、Java）の特徴と用途。\n- **活用**: それぞれの言語が適しているシナリオやプロジェクトタイプを解説。\n\n### 4. **サイバーセキュリティの基礎**\n- **概要**: サイバーセキュリティの基本的な概念、脅威、対策。\n- **活用**: 実際のセキュリティインシデントとその対応方法について学習。\n\n### 5. **デジタルマーケティングのトレンド**\n- **概要**: 最新のデジタルマーケティング戦略とツール。\n- **活用**: SEO、ソーシャルメディアマーケティング、コンテンツマーケティングの活用例。\n\n### 6. **サステナビリティとグリーンテクノロジー**\n- **概要**: 持続可能な開発目標（SDGs）とグリーンテクノロジーの重要性。\n- **活用**: 企業や個人が環境に配慮した取り組みを実施するためのヒント。\n\n### 7. **ユーザーエクスペリエンス（UX）デザイン**\n- **概要**: UXデザインの基礎と実践的なアプローチ。\n- **活用**: ユーザーフレンドリーな製品やサービスを設計するための方法。\n\n### 8. **クラウドコンピューティングの基礎**\n- **概要**: クラウドコンピューティングの基本概念"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 3753, "outputTokens": 512, "totalTokens": 4265, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}

REPORT RequestId: 5ee78a60-3741-4afb-b058-826b45bed489    Duration: 3229.92 ms      Billed Duration: 3230 ms        Memory Size: 128 MB     Max Memory Used: 91 MB


- 気づき・疑問：
  AWS上にチャットアプリをデプロイし、ログイン認証と日本語での会話が正常に動作することを確認した。AIは自身を別の名称で説明したが、Lambdaのログから実際の使用モデルがAmazon Nova Liteであると確認できた。AIの回答をうのみにせず、実行ログで事実を検証する重要性を学んだ。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎

- やったこと：
  Terraformを用いてAWS上にチャットアプリをデプロイした。planで36件の新規作成と既存リソースの変更・削除がないことを確認してからapplyを実行した。公開画面へのログイン、日本語でのAI応答、未認証APIへのアクセス拒否、Lambdaの実行ログを検証した。

- 基礎の記録（動作・公開範囲・構成・月額試算）：
  - 動作：Amazon Nova Lite（us.amazon.nova-lite-v1:0）による日本語の応答を確認した。実測例では入力5トークン、出力53トークン、Lambda実行時間3229.92ms、最大メモリ使用量91MBだった。
  - 公開範囲：CloudFrontでログイン画面を配信し、Cognitoで登録済み利用者を認証する。画面の配信自体は公開されているが、チャット機能は認証済み利用者に限定される。未認証のAPI呼び出しはHTTP 401で拒否された。利用者の自由なサインアップは無効化されている。
  - 構成：CloudFront（画面配信）、S3（画面ファイル保存）、Cognito（認証）、API Gateway（API入口）、Lambda（アプリ処理）、Amazon Bedrock（回答生成）、CloudWatch Logs（ログ管理）を使用した。Terraformのstateは別のS3バケットに保存した。
  - 月額試算：月間20,000回の質問を仮定し、入力5・出力53トークン／回、入力単価$0.06・出力単価$0.24／100万トークンで計算した結果、推論費用は約$0.26／月となった。これは短い質問に基づく概算であり、実際には会話履歴によるトークン増加やLambda・API Gateway・CloudFront・S3・ログ等の費用を別途考慮する必要がある。

- AI ツールを使った箇所と、自分で確かめた範囲：
  ChatGPTを利用して演習手順の理解、コマンドの確認、検証結果の整理、提出文の作成を補助した。AWSの認証設定、Terraformのplan確認とapply、実際のログイン・質問送信、HTTP 401およびLambdaログの確認は自分で実施した。

- 気づき・疑問：
  AIアプリは回答を生成できるだけでなく、認証や権限管理、実行ログ、運用費用まで考えて公開する必要があると理解した。また、モデルが自身を別のAIと説明したことから、生成された文章だけでは実際のシステム構成を判断できず、ログなどの客観的な記録で確認する重要性を学んだ。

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

## 片付け

- 片付けの状況：済
- `terraform destroy` の最後の行：
  `Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除：
  `Versions: 9 件を削除しました。`
  `DeleteMarkers: 4 件を削除しました。`
  `state 用S3バケットを削除しました。`
- AWS管理画面での残存確認：
  Lambda、S3、CloudFront、API Gateway、Cognito、CloudWatch Logsの6サービスについて、今回作成した関連リソースが残っていないことを確認した。
