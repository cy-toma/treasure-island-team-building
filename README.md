# TREASURE ISLAND v0.1

## ローカル練習
このフォルダで `python3 -m http.server 8000` を実行し、http://localhost:8000 を開く。ローカル練習ボタンで3人を切り替えて遊べる。

## Firebase
1. https://console.firebase.google.com/ でプロジェクトを作成（Spark、Analytics不要）。
2. ウェブアプリを登録し、SDK設定オブジェクトを firebase-config.js の null と置換。
3. Authentication > Sign-in method > 匿名 を有効化。
4. Realtime Database をロックモードで作成。databaseURL を設定オブジェクトに含める。
5. Rules タブに database.rules.json の内容を貼り付け公開。
6. GitHub Pages でフォルダ内のファイルを公開。3人が別ブラウザでアクセスし、1人が作成、残り2人がコードで参加。

## 制約
初期版は3人専用、固定財宝、役割能力・協力イベント・水没なし。ホストの画面を開いたままにする。ホスト引き継ぎ、再参加、ルーム削除、参加人数の厳密な制限、秘密情報の保護は未実装。ルームコードを信頼できる参加者だけに共有すること。Firebase実環境でのルール検証・通信試験は未実施。公開前に検証すること。
