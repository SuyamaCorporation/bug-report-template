# バグレポート テンプレート ビルダー

フォーム入力からMarkdownバグレポートをリアルタイム生成し、GitHub/Jira/Linear向けの3バリアントに対応するツール。重要度と優先度からSeverityスコアを自動算出してトリアージを支援する。

## 主な機能
- タイトル・重要度(1-5)・優先度・環境情報・再現手順・期待値/実際値をフォーム入力してMarkdownをリアルタイムプレビュー
- GitHub / Jira / Linear向け3テンプレートバリアントをワンクリック切替
- 重要度×優先度のSeverityスコア自動算出（15段階→Critical/High/Medium/Low分類）
- コピーボタンでMarkdownをクリップボードへコピー、保存済みレポート一覧管理

## 技術スタック
- Vanilla JS / Clipboard API / Tailwind CSS CDN / localStorage
