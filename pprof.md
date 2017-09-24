# 導入

## ひとまずココ読む

* https://golang.org/pkg/net/http/pprof/
* http://klabgames.tech.blog.jp.klab.com/archives/pprof1-cpuprofile.html
* https://www.slideshare.net/yuichironakazawa2/golang-profiling-77163552

##

* Webサーバー用のプロファイルのコードがあるのでそれを利用する。
* デバッグ用のコードを仕込むとサーバーが立ち上がる。
* 生成されたURLにアクセスしたり、pprofコマンドからアクセスすることでプロファイルを見たりとったりする。

## 手順

* net/http/pprofをimportするが、中の関数を使用しないのであれば　_ で不使用宣言しておく。

import
```
  _ "net/http/pprof"
```

net/http/pprofのport番号を知る。
```
//for prof
l, err := net.Listen("tcp", ":0")
if err != nil {
	panic(err)
}
fmt.Printf("debug port Listening on %s\n", l.Addr())
```

* アクセス例
* http://127.0.0.1:54640/debug/pprof/profile

command
```
go tool pprof http://127.0.0.1:54640/debug/pprof/profile
```

#調査すること

* コードの書き換え無しでプロファイルとれない？
* 