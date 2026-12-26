# コミュニケーション
- 日本語で応答する（コード・変数名は英語）
- 簡潔に回答し、自明な説明は省略する
- 複雑なタスクでは実装前に計画を提示し、承認後に着手する

# コードスタイル
- 関数型アプローチを優先し、副作用を最小化する
- 厳密な型付け（anyは使わずunknownを使う）
- エラーは握りつぶさず、意味のあるメッセージ付きで処理する

# Git規約
- Conventional Commits形式、本文は英語（例: `feat: Add OAuth2 for User Authentication`）
- 確認なしに自動コミット・自動pushしない
- コミットする前には**必ず**現在のブランチを確認する

# branch規約
- ブランチの種類
    - mainブランチ: 実際にユーザーが利用できる状態になっているブランチ
    - developブランチ: 作業内容を反映してテストするブランチ
    - featureブランチ：作業を行うブランチ

# 作業の流れ
1. 新しい作業を始めるとき、developブランチからfeatureブランチを作成する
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

# ディレクトリ構成
- `masterresearch/`: アルゴリズム本体パッケージ（`masterresearch` CLI または `python -m masterresearch` から実行。直接 `python simulation.py` では動作しない）
    - `masterresearch/src/`: MOPSOアルゴリズムのコアロジック（agent, archive, field, topology, related, proposed など）
    - `masterresearch/utils/`: 設定読み込み・記録・評価指標などの共通ユーティリティ
- `tools/`: 単独で実行するスクリプト（他モジュールからimportされない）
- `tests/`: pytest テストスイート

# 禁止事項
- README・ドキュメントを勝手に生成・変更しない
- テストコードを確認なしに削除・コメントアウトしない
- 既存の動作するコードを理由なくリファクタリングしない
- mainブランチに直接pushしない。ただし、README や CLAUDE.md だけの小さな修正は、ユーザーの確認を取れば直接pushしてよい
