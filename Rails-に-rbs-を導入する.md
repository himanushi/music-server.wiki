雑にメモ

rbs 追加
今の所 rbs 検証するのは steep しかない(sorbet もいつか対応するらしい)
```ruby
  gem "rbs"
  gem 'rbs_rails'
  gem "steep"
```

rails 基礎 rbs コピー&作成
```
rake copy_signature_files
rake generate_rbs_for_model
```

個別にメソッド追加
```
rbs prototype rb app/models/album.rb
```

rbs　検証
```
// 全て検証
steep check
// 特定のクラスのみ検証
steep check app/models/album.rb
```

## 参考
* https://github.com/ruby/rbs
* https://github.com/pocke/rbs_rails
* https://github.com/himanushi/music-server/pull/32
* https://developer.squareup.com/blog/the-state-of-ruby-3-typing/