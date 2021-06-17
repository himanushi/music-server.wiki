# 事前準備
```
docker-compose run web bash
```

# 本番DB dump
```
rails db:dump RAILS_ENV=production
```

# 開発DB全リセット
```
rails db:migrate:reset
rails db:restore
```
