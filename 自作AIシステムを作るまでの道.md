# 目標
自作AIシステムを作る

# AI
## AIのお勉強の流れ
1. kaggleを通してAIを使ってみる
2. 既存のAIを丸パクリで作る
3. 既存のAIを参考に作る
4. 自分でアルゴリズムを考案して作る 

## kaggle
- kaggleを通してAIを使ってみる
- [このへん](https://qiita.com/Yuki_Kaggler/items/8ffe2ffa6f020e09cfd3)を参考

### 目標
- テーブルコンペに参加（Titanicコンペ ・ House Price コンペ）
- 画像コンペに参加
- 1bronze
- expert(2bronze)
- ここで一旦打ち止め。まだイケそうだったら1silverを目指す。
   - 最終的に目指しているのはデータサイエンティストではなく
   - AIエンジニア（AIも作れる、システムも構築できる、総合的にサービスを構築できる）なので、まずはここ。
   - 正直、AIの研究者になりたい。でも、R&Dにも携わりたい。
- https://qiita.com/Falcon__0904/items/ed13171372d3043e42aa
- https://qiita.com/upura/items/3c10ff6fed4e7c3d70f0

## AIの理論の勉強
### 目標
- 論文を読んで理解
- 論文にあるアルゴリズムを実装
- 自分でアルゴリズムを試行錯誤→kaggleか、自作AIシステムをベースに考える

### やること
- ゼロ作る：1カ月
- ゼロ作る2：1カ月
- ゼロ作る3：1カ月
- https://note.com/hanaori/n/na4a7cb2563ad
　
### 数学統計の勉強
- https://note.com/hanaori/n/nc96ae86a4e2f
- https://qiita.com/1024_1024_1024/items/a78a43bc73d2d66172e1

# システム開発
## 作るもの

### 流れ
- djangoのチュートリアルでpollsを作る
- 既存のコードを参考に作る
- 自分で考案したアイデアをもとに作る

### 1. djangoのチュートリアルでpollsを作る
- [チュートリアル](https://docs.djangoproject.com/ja/4.1/intro/tutorial01/)を参考に作る
- 作ったものをアレンジして次のシステムを作る

### 2. 既存のコードを参考にして作る
- アレンジしてみる
- 1週間程度で済むレベルのもの
- 図書管理システムをアレンジして、自分の書籍管理システム
- Google Books API,openBD
- このあたりでgit、dockerを導入したい
    - [[クィックスタート: Compose と Django - Docker ドキュメント](https://docs.docker.jp/compose/django.html)]
    - [VS Code+Dockerで簡単構築](https://chigusa-web.com/blog/django-vscode-docker/)
- 参考になりそうなサイト
    1. [Djangoで書籍管理アプリ作成](https://qiita.com/kaki_k/items/7b178ad39394a031b50d)
    2. [Djangoで顧客管理アプリ作成](https://yurupro.cloud/576/)
    3. [Djangoで図書館システムを作成](https://blog1.mammb.com/entry/2021/12/31/090000)
    4. [Djangoで日記アプリ](https://blog.narito.ninja/detail/165)

### 3. 自分で考案して作る
- サービス公開までやる
- 1カ月程度かかるレベルのもの
- とりあえず実用性はそこまで意識しない、あくまで自分のアイデアを形にすることが一番の目的
- 最終的にドキュメントもできれば作る、先に実装してもよい
- 例）「こういうアプリが欲しい×何か作るための題材が欲しい」をマッチングするアプリ
    - ユーザー登録、欲しいアプリの登録画面、通知、入力画面、一覧画面、評価
    - 一般向けでもいいけど、自分管理用も想定
    - kaggleやsignateも「このデータを解析してほしい×データ解析するための題材が欲しい」なので参考にする
- 例）麻雀の点数計算
- 例）自分用の開発日記
    - ドキュメント、ノート、メモ、ツイート
    - 表紙、目次、文書内リンク、文書間リンク
    - ブックマーク機能
    - markdown記法で表示？
    - ハッシュタグでフィルタできるように
    - モーメントを作れるように
    - ツイートっぽくもできるように
    - ドキュメントとドキュメントを関連付けて構造化できるようにする
    - 文書の種類によって色を変える
    - elasticsearchを使った検索ができるようにする
    - キーワード抽出で文章の主題を抽出し、ハッシュタグ候補を提示する（AI）
- 例）試験計画書、手順書管理ツール
    - 試験IDの管理

## 勉強したいこと
- Webサービスを作る
- java?python?vue?React?Django?
- DB設計
- HTML,CSS扱う
- Webサービスを公開する
- git：使い慣れる
- docker：使い捨ての環境を作れるようにする
- UML扱う
- できればドキュメント整備もしたい
- astah扱う
- DDDを意識して作りたい
- API作る
- 共通フレーム
- RDRA2.0
- kubernetes
- vmware
- javaでサーブレット作る（[リンク](https://ksuap.github.io/2016spring/library/index.html)）

# 英語
## 目標
- 英語の技術書を読みたい→リーディング？
- 海外留学/海外転勤したい→TOEFL勉強
- 日常会話ができるようになりたい→英会話

# 次のフェーズ
## テスト
- テストコードを体系的に学ぶ

## Web系
- ECサイト
- 全球の画面を作る
    - WebGISを構築。QGISサーバーを構築。[参考](https://qiita.com/smiler5617/items/1560ef74367e3eac4891)
    - 衛星画像プロバイダと連携して、最新の衛星画像をマップ上に表示できるようにする。
    - 自作画像解析ツールで衛星画像を解析できるようにする。
- 宇宙、衛星関連のシステムを作る（森さん参考）
- AIを絡めてシステムを作る
- インテリジェンスシステム
- ゲーム対戦（森さん参考）
- 開発日記アプリ
- 完売状況確認アプリ

## AI
- 研究者への道を考える
- kaggleでexpertを目指す（1gold,2silver）

## アルゴリズム系
- トランプゲーム
- オセロ
- 麻雀