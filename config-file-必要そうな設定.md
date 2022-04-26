# config file 必要そうな設定

```
server {
	listen 80;
	// もしHostがserver_nameと一致しないときリクエストはデフォルトのサーバーにルーティングされる。
	// webservでは、同じlistenディレクティブを持つserverがあるとき、一番最初のserverがデフォルトになる。
}

server {
	listen 127.0.0.1:80;
	// IPとportを指定。portのみでも可。IPが省略されたときサーバーはすべてのアドレスをlistenする。
	
	server_name example.com;
	// httpリクエストのHostヘッダーと比較する
	// 現状複数設定を許可しない方向で。
        // もし空の場合、server_nameは空になる。"_"はcatch_all。wildcardなしで想定

	client_max_body_size 10m;
	// clientのボディサイズの制限


	error_page 404 /404.html;
	location = /404.html {
		internal;
	}
	//　デフォルトのエラーページの指定。indexと同様にlocationのマッチングから処理を再開する（内部リダイレクト）

	location /hoge {
	//  リクエストのURIに基づいて、ファイルを返したり、CGIを実行する。正規表現はなし
	//　上記の場合、example.com/hoge/index.htmlやuri/hoge/impg.pngなどがマッチする。
	//　ロケーションの優先順位は実装しないといけなさそう。(=修飾子)
		
		limit_except  GET POST HEAD {
		// リクエストを受け入れるmethodを指定する。
		// 以下の場合192~からのGET,POST,HEADのみを受け入れ、他のリクエストはすべて制限する。
    			allow  192.168.0.0/16;
    			deny   all;
		}
		root /tmp/www;
		// 提供するファイルの指定。uri/hoge/index.htmlは/tmp/www/index.htmlになる。

		index index.php index.html;
		// locationのuri(/hoge/のみ)でのリクエストに応答するファイルを指定する。リストの最後は絶対パスも可。

		autoindex on;
		// indexの指定がないときディレクトリの内容をレスポンスとして返す。

		file upload関連;
		upload_store;?
		// 出力ファイルが保存されるディレクトリを指定する。
	}
	
	location .php {
			cgi ....
	}
		
}

// 複数のサーバーが設定できる
server {
	return 301 http;//~~;
	// リダイレクト　server, location のコンテクスト？
　// https://qiita.com/keitean/items/a973b70fe2896926c836
}

```

location優先順位
1. すべてのプレフィックス文字列に対してURIをテスト、最長一致のプレフィックス文字列が使用される。
2. （`=`等号）修飾子は、URIとプレフィックス文字列の完全一致を定義します。完全一致が見つかった場合、検索は停止します。

[Configuring NGINX and NGINX Plus as a Web Server](https://docs.nginx.com/nginx/admin-guide/web-server/web-server/#nginx-location-priority)

error_page, return, root, indexはserver, location両方のコンテクストにするべきかも。
