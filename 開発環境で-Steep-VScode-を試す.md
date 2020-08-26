1. Steepfile をプロジェクトディレクトリのルートに置いとく

2. 適当に docker-compose bush 起動する
* その docker 内では bundle exec が起動できること！
```
docker-compose run web bash
```

3. VScode でアタッチするので `Remote-Containers: Attach to Running Container...` から先ほど起動した docker を選択する
* 自動で `bundle exec steep langserver` が起動してるらしい

4. sig 追加しまくりんぐ