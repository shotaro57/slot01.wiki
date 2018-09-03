Welcome to the slot01 wiki!

## gitでのプルリクエストまでの流れ

・確認作業（※やらなくてもいい）

```
game_center $ git branch  ( <-- 現在のブランチを確認 )
game_center $ git status  ( <-- 変更したファイルを確認 )
```

・現在のブランチの変更点をaddする

```
game_center $ git add .
```

・変更をコミットする

```
game_center $ git commit -m "コメント"
```

・pushする

```
gama_center $ git push origin [ブランチ名]
```

・web(github)を開いてCodeに移動

・プルリクエストのやつが来ているのでcreate pull requestをクリック

・概要やらレビューやらいろいろ編集する

・Reviewersを設定

・Assigneesを自分に設定


