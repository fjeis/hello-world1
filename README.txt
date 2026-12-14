「こんにちは、世界」展示サイト

■ ファイル
- index.html : ページの内容
- style.css  : デザイン・レイアウト・スマートフォン対応
- script.js : スマートフォン用メニュー
- assets/    : 画像を入れるフォルダ（現時点では空）

■ 画像の差し替え方法
現在の画像枠はレイアウト確認用のプレースホルダーです。
画像を追加するときは index.html 内の「image-slot」と書かれた部分を探し、
例：
<div class="character-art image-slot accent-lime">...</div>
を次のように置き換えます。
<div class="character-art"><img src="assets/character01.png" alt="キャラクター01"></div>

その後、style.css の末尾に次を追加してください。
.character-art img, .profile-visual img, .gallery-item img, .hero-image img {
  width: 100%; height: 100%; object-fit: contain; display: block;
}

画像ファイルは assets フォルダに入れ、src のファイル名を合わせてください。
キャラクター名・プロフィール文は index.html の CHARACTER 01〜07 と説明文を編集してください。

■ 表示
index.html をブラウザで開くと確認できます。GitHub Pages / Netlify に3ファイルと assets フォルダをまとめてアップロードすると公開できます。

角色详情页：character-01.html ～ character-07.html，与 index.html 同级上传。
