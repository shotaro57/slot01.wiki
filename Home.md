Welcome to the slot01 wiki!

## gitでのプルリクエストまでの流れ

・新しいブランチをつくる

```
slot01 $ git checkout master
slot01 $ git pull
slot01 $ git branch -b [ブランチ名]
```

・ブランチの移動

```
slot01 $ git checkout [ブランチ名]
```

・ブランチを消す

```
slot01 $ git branch --delete [ブランチ名]

強制的に消す場合は

slot01 $ git  branch -D

```

・確認作業（※やらなくてもいい）

```
slot01 $ git branch  ( <-- 現在のブランチを確認 )
slot01 $ git status  ( <-- 変更したファイルを確認 )
```

・現在のブランチの変更点をaddする

```
slot01 $ git add .
```

・変更をコミットする

```
slot01 $ git commit -m "コメント"
```

・pushする

```
slot01 $ git push origin [ブランチ名]
```

・web(github)を開いてCodeに移動

・プルリクエストのやつが来ているのでcreate pull requestをクリック

・概要やらレビューやらいろいろ編集する

・Reviewersを設定

・Assigneesを自分に設定


