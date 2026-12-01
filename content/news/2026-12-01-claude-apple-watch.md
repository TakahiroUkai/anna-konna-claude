---
title: Claude for Apple Watchが登場。手首から声でClaudeと会話できます(2026年12月1日、全プラン)
date: 2026-12-01
summary: Apple Watchから、Claudeと音声で会話できるようになりました。公式のリリースノートとヘルプによると、対象は全プラン(Enterpriseは初期設定でオフ)で、watchOS 26以降と、ペアリングしたiPhoneの最新のClaudeアプリが必要です。地域の制限とベータかどうかは、公式のページに書かれていませんでした。
features: chat
added: 2026-12-02
updated: 2026-12-02
next: voice-think-aloud-memo
sources:
- Claude ヘルプセンター「リリースノート」(2026年12月1日の項目「Claude for Apple Watch」。発表の内容、対象プラン、Enterpriseの初期設定の確認。2026年12月2日に確認) | https://support.claude.com/en/articles/12138966-release-notes
- Claude ヘルプセンター「Use Claude for Apple Watch」(必要な条件、設定の手順、承認の操作、制限、サインアウトとトラブルの対処の確認。2026年12月2日に確認) | https://support.claude.com/en/articles/18637277-use-claude-for-apple-watch
---

要点は3つです。Apple Watchから、Claudeと声で会話できるようになりました。対象は全プランで、Apple WatchはwatchOS 26以降、iPhoneは最新のClaudeアプリが必要です。カレンダーやリマインダーの読み取りはできますが、作成や変更はWatchからはできません。

「歩きながら、ちょっと確認したいことがある」「両手がふさがっているときに、メモを頼みたい」という人に、関係のある話です。

## 何が発表されたか

公式のリリースノートの2026年12月1日の項目に、Apple Watchから、Claudeと音声で会話できるようになった、と書かれています。

- **対象のプラン**: Free、Pro、Max、Ultra、Team、Enterpriseの全プランです。Enterpriseでは、初期設定でオフです。オーナーがオンにできます。
- **使えない組織**: 公式のヘルプには、Claude for Intuneを使う組織、HIPAAが有効な組織、CMEKを使う組織、FERPAの対象の組織、Chatをオフにしている組織、Claude Mobileをブロックしている組織では使えない、と書かれています。
- **地域**: 公式のページに、地域の制限は書かれていませんでした。
- **ベータかどうか**: 公式のページに、ベータという表記は見つかりませんでした。

## できるようになること

公式のヘルプ「Use Claude for Apple Watch」には、次のことが書かれています。

- 手首から、声でClaudeと会話できます。新しい会話を始めることも、最近のチャットを続けることもできます。
- 会話の途中で、ミュート、音量の変更、終了ができます。設定で、声、言語、話す速さ、モデルを変えられます。
- Claudeが、つないだツールを使いたいときに、許可カードが出ます。「Allow once」「Always allow」「Decline」から選べます。位置情報、カレンダー、リマインダーは、「Allow once」と「Decline」だけです。
- iPhoneが近くになくても、Wi-Fiかモバイル通信があれば動くと書かれています。
- 必要な条件は、watchOS 26以降のApple Watchと、ペアリングしたiPhoneの、最新のClaude for iOSです。

## 活用方法

使い始める前に、公式のヘルプに書かれている流れを、順に確かめます。

:::flow 図: Apple Watchで使い始めるまで
iPhoneのアプリを更新 | 最新のClaude for iOSにして、サインイン
Watchにアプリを入れる | 無いときは、iPhoneのWatchアプリから入れる
iPhoneを近くに置く | Watchで、Claudeを開く
自動でサインイン | 「新しいApple Watchが追加された」メールが届く
話しかける | 「New session」か、最近のチャットを選ぶ
:::

:::prompt Watchで話しかける内容の例(買い物の前に、声で確認する)
今日の帰りに寄るスーパーで買うものを、一緒に確認したいです。
私が思いつく順に言うので、言い終わったら、「重複」と「抜けていそうなもの」を、30秒で伝えてください。
抜けていそうなものは、私が言った料理に必要なものだけにしてください。
:::

Watchの小さな画面では、長い文章は読みにくくなります。声で短くやりとりして、細かい整理は、あとでiPhoneやパソコンのチャットで続けるのが、使いやすい分け方です。

## 注意すること

- **再サインイン**: 公式のヘルプによると、約14日ごとに、iPhoneを近くに置いて、再サインインが必要です。
- **新しいWatchのメール**: サインインのたびに「新しいApple Watchが追加された」というメールが届きます。場所が「Unknown location」と出るのは、想定内と書かれています。心当たりがないときは、claude.aiの「Settings > Account」で、「Log out of all devices」を選ぶように、と案内されています。
- **カレンダーとリマインダー**: 読み取りは、iPhoneの「Settings > Connectors」の設定で決まります。カレンダーは、すべてのカレンダーを選ばないと、Watchでは読めません。作成や変更は、Watchからはできません。
- **位置情報**: TeamとEnterpriseでは使えません。
- **チャットが「Auto」のとき**: 承認なしで実行される操作があると書かれています。承認が必要な操作は、事前に確かめておきます。
- **なくしたとき**: claude.aiの「Settings > Account」から、そのWatchのセッションを終了できます。パスコードと手首検出の設定が、勧められています。
- **データの扱い**: 録音の保存期間や、学習への利用については、このヘルプ記事には書かれていませんでした。音声モード全般の扱いは、別の公式記事に書かれています。
- **サインアウト**: iPhoneのClaudeからサインアウトすると、Watchも同時にサインアウトされます。Watchだけ止めるなら、WatchアプリからClaudeを削除します。
