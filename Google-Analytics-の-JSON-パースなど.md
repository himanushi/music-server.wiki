### JSON を環境変数へ変換

```ruby
JSON.dump File.open("#{Rails.root}/tmp/key/google-auth-cred.json").read
```