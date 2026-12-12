タカヒサのチャットルーム（6桁コード版）
========================================

これはGitHub Pagesで公開するHTMLと、Firebase Realtime Databaseでチャット通信する試作品です。
友達は同じURLを開き、同じ6桁ルームコードを入力します。返信コードの交換は不要です。

重要：Firebaseの設定を入れるまでは動きません。GitHubにアップロードするだけでは完成しません。

【1. Firebaseプロジェクトを作る】
1) https://console.firebase.google.com/ を開く
2) Googleアカウントでプロジェクトを作成（プロジェクト名は takahisa-chat など）
3) プロジェクトの概要画面で「ウェブアプリを追加」（</> アイコン）
4) アプリ名を入力して登録
5) 表示された firebaseConfig の値をコピーしておく

【2. Authenticationを有効にする】
1) Firebase左メニュー「Authentication」→「始める」
2) 「Sign-in method」→「匿名（Anonymous）」を有効にする

【3. Realtime Databaseを作る】
1) 左メニュー「Realtime Database」→「データベースを作成」
2) ロケーションを選び、作成する
3) データベースURL（https://....firebasedatabase.app など）を控える
4) 「ルール」タブを開き、以下を貼って「公開」する

{
  "rules": {
    ".read": "auth != null",
    ".write": "auth != null"
  }
}

注意：これは動作確認を簡単にするための最低限ルールです。匿名認証したユーザーならデータベース全体にアクセスできるため、公開運用向けの安全なルールではありません。知らない人が使う公開サイトにはしないでください。試す相手を友達だけにし、個人情報を送らないでください。必要なら次の段階でルールを厳しくします。

【4. index.htmlに設定を入れる】
index.html内の firebaseConfig の各項目を、Firebaseのウェブアプリ設定で表示された値に置き換えます。
databaseURLはRealtime Database画面に表示されたURLを入れます。
「ここを自分の...に置き換える」という日本語の部分を残さないでください。

【5. GitHubにアップロード】
GitHubの Takahsa-chat リポジトリで、古い index.html を新しい index.html に置き換えてアップロード（Upload files）し、Commit changesします。
README_使い方.txtも必要なら一緒にアップロードできます。

【6. GitHub Pages】
すでに Pages が main / (root) なら、通常はCommit後に自動更新されます。
公開URL：
https://takahisaskywalker-dotcom.github.io/Takahsa-chat/

【使い方】
・ホスト：ニックネーム入力 →「新しいルームを作る」→ 6桁コードを友達に伝える
・友達：同じURL → ニックネーム入力 → 6桁コード入力 →「コードで参加する」
・全員が同じルームでリアルタイムにメッセージを送れます。

【注意】
・このコードはチャット内容をFirebaseに保存します。WebRTCのような端末間直接通信ではありません。
・6桁コードは推測される可能性があります。秘密の会話や個人情報は送らないでください。
・現在の簡易ルールは本番向けではありません。公開範囲を広げる前にセキュリティルールを強化してください。
・無料枠や利用制限はFirebaseのプラン・利用量に依存します。料金設定と利用状況を確認してください。
