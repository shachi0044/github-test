# Git コマンド集

## リポジトリ作成
```sh
gh repo create <branch name> --private --source=. --remote=origin --push
```

## git reset

Gitリポジトリ→ステージングエリア
```sh
git reset --soft <commit ID>
```

Gitリポジトリ→作業ディレクトリ
```sh
git reset --mixed <commit ID>
```

Gitリポジトリ→変更全て取り消し
```sh
git reset --hard HEAD~1
```

ローカルの履歴参照
```sh
git reflog # reference log
```

特定のコミットまで取り消し
```sh
git reset --hard <commit ID>
```

## git revert

リモートリポジトリの最新のコミット内容を取り消す
※`git push`しないとリモートリポジトリには反映されない
```sh
git revert HEAD
```
