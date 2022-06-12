# **開発手順**

1. **issueを作成する**
    - issueにはラベルを付ける。
2. **ローカルで作業ブランチを切る**
    - ブランチ名の末尾に`_#issue`番号を付与する。
    - `git checkout -b 新規ブランチ名_#issue番号`
3. **適宜コミットする**
    - コミットメッセージの先頭にはprefixを付与する
        - feat: 新しい機能
        - fix: バグの修正
        - docs: ドキュメントのみの変更
        - style: 空白、フォーマット、セミコロン追加など
        - refactor: 仕様に影響がないコード改善(リファクタ)
        - perf: パフォーマンス向上関連
        - test: テスト関連
        - chore: ビルド、補助ツール、ライブラリ関連
    - コミットメッセージの末尾には`#issue番号`を付与する
    - `git commit -m "コミットメッセージ #issue番号"`
4. **pushする**
5. **プルリクエストを作成する**
    - 詳細に関してはコスト削減のためissueに記載して参照する形を取る
    - コメント欄に`close #issue番号`と書いて、merge時に対応するissueをクローズさせる
    - merge時には、リモートの作業ブランチは削除する
6. **ローカルでpullする**
    - `git checkout main` → `git pull`
7. **ローカルで作業ブランチを削除する**
    - git branch -d 作業ブランチ名
8. **herokuへpushする**
    - `git push heroku main`
9. **2~8の手順を繰り返す**

**参考**
- https://github.com/kohei-yamamoto1012/jojo-pose-exam/wiki
- [GitHub Issueを用いた開発手順](https://zenn.dev/ogakuzuko/articles/2250f7c7331106)
- [僕が考える最強のコミットメッセージの書き方 - Qiita](https://qiita.com/konatsu_p/items/dfe199ebe3a7d2010b3e?utm_source=Qiita%E3%83%8B%E3%83%A5%E3%83%BC%E3%82%B9&utm_campaign=1b94df5c7b-Qiita_newsletter_442_12_23_2020&utm_medium=email&utm_term=0_e44feaa081-1b94df5c7b-34690649)
- [タスク管理に使えるIssueラベルおすすめ一覧（ベストプラクティス） – Penguin's CoffeeBreak](https://penguin-coffeebreak.com/archives/444)
