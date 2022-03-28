### エラー内容
```console
本番15:29:02|music-server[master]$ git push dokku master
dokku@himacloud.app: Permission denied (publickey).
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
```

### 追加対応
```console
# ローカルで rsa 作成
ssh-keygen -t rsa
# 登録
ssh-add -k ~/.ssh/id_rsa
# 確認
ssh-add -l
# conoha に飛んで
ssh conoha -A
# dokku に登録
echo "id_rsa.pubの内容" | dokku ssh-keys:add admin3
```

### 追加済みの場合
```
# 確認
ssh-add -l
# 追加
ssh-add ~/.ssh/dokku_push_rsa
# conoha に飛んで
ssh conoha -A
```