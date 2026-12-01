# 麻雀の基礎

初心者向けの日本式4人リーチ麻雀の基礎教材です。対面で教える際の補足や予習・復習を想定しています。HTML・CSSによる静的サイトで、ビルドや外部サービスは不要です。

## ローカルで確認

`index.html` をブラウザーで開きます。必要であれば、このフォルダーで `python -m http.server 8000` を実行し、`http://localhost:8000/` を開いてください。

## GitHub Pages

1. このフォルダーのファイルをリポジトリのルートに配置します。
2. GitHub の Settings → Pages → Build and deployment で、Source に「Deploy from a branch」を選びます。
3. 公開するブランチと `/ (root)` を選んで保存します。

Cloudflare Pages でも、フレームワーク指定なし・ビルドコマンドなしで、リポジトリのルートを公開対象にできます。

## 牌画像

`assets/tiles/` の34種類のSVGは本プロジェクト用に自作したものです。外部画像素材は使用していません。
