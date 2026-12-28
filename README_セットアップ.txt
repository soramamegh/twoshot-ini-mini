セットアップ
・index.html内のfirebaseConfig 6項目をFirebaseコンソールのConfigに表示された値へ置き換えます。
・静的サイトとして公開後、Firebase Authentication > Settings > Authorized domains に公開先ドメインを追加します。
・公開サイトで管理者Googleログインし、画面に出るUIDを控えます。
・Firestore > ルールに次を設定し、ADMIN_UID_HEREを実際のUIDに置換して公開します。

rules_version = '2';
service cloud.firestore {
 match /databases/{database}/documents {
  match /collections/main {
   allow read: if true;
   allow write: if request.auth != null && request.auth.uid == "ADMIN_UID_HERE";
  }
 }
}

閲覧URLを知る人はデータを見られます。個人情報は保存しないでください。FirebaseはSpark無料プランのままにし、Blazeへのアップグレードや請求先登録はしないでください。公開先サービスの料金・制限は別途確認してください。
