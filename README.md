# ココット Instagram 承認用デモ

先方共有用のInstagram投稿プレビュー（承認用デモ版）です。

## 公開方法（Vercel CLI）

このフォルダで以下を実行するだけで公開できます。

    npx vercel --prod

- 初回はブラウザでVercelログインを求められます（GitHubアカウント @nao-1980 でOK）
- 「Set up and deploy?」→ Yes
- プロジェクト名などはEnterで進めて問題ありません
- 完了すると `https://xxxx.vercel.app` のURLが表示されます

このURLを先方に送れば、スマホでもPCでもリンクを開くだけで確認できます。

## 更新したいとき

index.html を差し替えて、もう一度 `npx vercel --prod` を実行するだけです。

## GitHub経由で公開する場合

1. @nao-1980 に新規リポジトリを作成
2. このフォルダの中身（index.html と vercel.json）をアップロード
3. Vercel ダッシュボード → Add New → Project → このリポジトリを Import → Deploy
