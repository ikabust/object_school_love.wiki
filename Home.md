# Gitの使い方メモ

## 基本操作

### init取り消し
```
$ rm -rf .git
```
### add 取り消し
```
$ git reset HEAD 任意のファイル名
```


## 新規リポジトリの操作方法
```
git init 
git add 任意のファイル名
git commit -m "first commit"
git remote add origin 新規のリポジトリURL
git push -u origin master
```