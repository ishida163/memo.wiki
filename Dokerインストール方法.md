## Windowsにdockerインストールする方法

### 1.WSLインストール
https://learn.microsoft.com/ja-jp/windows/wsl/install

### 2.doker desk top インストール
https://docs.docker.com/desktop/install/windows-install/

## [【Docker超入門 #5】アプリを作成・実行しよう](https://www.youtube.com/watch?v=ZxwHVaq7FJo)メモ
1.下記のファイルをVScodeで作成

Dockerfile
```ruby
FROM ruby:2.7

RUN mkdir /var/wwww
COPY main.rb /var/wwww

CMD ["ruby","/var/www/main.rb"]
```

main.rb
```ruby
require 'webrick'

server = webrick::HTTPServer.new(
    DocumentRoot: './',
    BindAddres: '0.0.0.0',
    Prot: 8000
)

server.mount_proc('/') do |req, res|
    res.body = 'hello'
end

server.start
```

2.dockerイメージ作成
```
 docker image build -t sample/webrick:latest .
```

3.コンテナ実行
```
docker container run -p 8000:8000 --name webrick sample/webrick:latest
```

4.[http://localhost:8000/](http://localhost:8000/)にアクセス