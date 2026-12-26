# コードスタイル
- 関数型アプローチを優先し、副作用を最小化する
- 厳密な型付け
- エラーは握りつぶさず、意味のあるメッセージ付きで処理する

# Git規約
- Conventional Commits形式、本文は英語（例: `feat: Add OAuth2 for User Authentication`）
- 確認なしに自動コミット・自動pushしない
- コミットする前に、現在のブランチを確認する

# branch規約
- mainブランチ: 実際にユーザーが利用できる状態になっているブランチ。直接pushせず、developからのPRでだけ変更を取り込む
- developブランチ: 作業内容を反映してテストするブランチ。動作が変わらない修正（README・CLAUDE.md・誤字脱字・コメントなど）は、featureブランチを切らずに直接pushしてよい
- featureブランチ: 機能追加・バグ修正・リファクタリングなど、コードの動作が変わる作業をするブランチ
- developからmainへのPRのタイトルはConventional Commits形式にする。READMEやCLAUDE.mdの変更だけなら`chore:`で始める

# 作業の流れ
1. コードの動作が変わる作業を始めるとき、developブランチからfeatureブランチを作成する
2. featureブランチの名前は以下のルールに沿って命名する
    - 新機能作成: feature/<概要>
        - 例: feature/visualize-results
    - バグ修正: fix/<概要>
        - 例: fix/score-overflow
    - リファクタリング: refactor/<概要>
        - 例: refactor/add-type-hints
3. featureブランチで作業する
4. 作業が終わったら、テストを実施する
5. テストが全件成功したら、使用したテストはそのfeatureブランチにコミットする
6. テストが終わったら、レビューを受ける
7. レビューが通ったら、developブランチにmergeする。mergeした後は、そのfeatureブランチを削除する
8. developブランチからmainブランチに向けて、pull requestを作成する
9. 問題なければpull requestを承認して、mainブランチに変更を取り込む

# 実行とテスト
- アルゴリズム本体は `masterresearch` CLI または `python -m masterresearch` から実行する。直接 `python simulation.py` では動作しない
- テストは `pytest tests/` で実行する

# 禁止事項
- README・ドキュメントを勝手に生成・変更しない
- テストコードを確認なしに削除・コメントアウトしない
- 既存の動作するコードを理由なくリファクタリングしない
- mainブランチに直接pushしない
