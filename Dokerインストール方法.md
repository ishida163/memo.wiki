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
[Dockerのコンテナ名がコンフリクトしたの対処法](https://medium.com/@rukurx/docker%E3%81%AE%E3%82%B3%E3%83%B3%E3%83%86%E3%83%8A%E5%90%8D%E3%81%8C%E3%82%B3%E3%83%B3%E3%83%95%E3%83%AA%E3%82%AF%E3%83%88%E3%81%97%E3%81%9F-1ae48a8a722c)：docker rm -f コンテナ名で起動中のコンテナ停止</br>

4.[http://localhost:8000/](http://localhost:8000/)にアクセス

