参考までにnotionのまとめたやつ貼っておきます。 [ネットワークはなぜ繋がるのか](https://cultured-cesium-f95.notion.site/341ca7306ad844a3b2367aadbb81dc46)

下記の内容は後々コードに移すかもです〜

## やり取りされるデータの中身

### クライアント → サーバ

- データ形式概要
    
    ```bash
    メソッド URI HTTPバージョン            <リクエストライン>
    フィールド名: フィールド値              <メッセージヘッダー>
    フィールド名: フィールド値
    .
    .
    .
    
    メッセージボディ                       <メッセージボディ>
    ```
    
- RFCで定義されたデータ形式(まだ確定で調べられてはない)
    - CRLF: 一般的な改行と同じ
    - SP: スペース
    - HT: 水平タブ
    - LWS: CRLFの後ろにSPまたはHTが一つ以上続く
    
    ```bash
    メソッド [SP] URI [SP] HTTPバージョン [CRLF]
    フィールド名 [:] [LWS] フィールド値 [CRLF]
    [CRLF]
    メッセージボディ
    ```
    
    - メッセージヘッダーに関して
        - フィールド値の後にまだ続くかも`Content-Type:text/html; charset=UTF-8`
        - フィールド値は大文字小文字区別しない
        - フィールド値の前のLWSは任意の数でよいがSP一つが望ましい
        - フィールドを複数の行に渡って拡張する場合は, 行の前にSPまたはHPが必要
            
            ```bash
            # この場合2~3行目もX-Some-Headerという単一のフィールドの一部と見なされる
            X-Some-Header: aaaaa[CRLF]
            [SP]bbbb:2[CRLF]
            [SP]ccc:3[CRLF]
            ```
            
- データの例
    
    ```bash
    GET / HTTP/1.1
    Host: example.com
    User-Agent: curl/7.79.1
    Accept: */*
    ```
    
- データ内各要素
    - リクエストライン
        - メソッド
            
            GET, POST, DELETE
            
        - URI
            - 対象とするファイルへのパス
            POSTの場合, データを渡すファイルへのパス
            - 追加データ(メッセージボディ以外にもここで情報が渡される場合がある)
            例: `/account/create.cgi?username=khokubo` の `username=khokubo` の部分
        - HTTPバージョン
    - メッセージヘッダー
        - フィールド名
            
            Host, Content-type, ...
            
        - フィールド値
            
            example.com, text/html...
            
    - メッセージボディ
        - メッセージボディ
            
            POSTで対象のファイルへ渡すデータ
            

### サーバ → クライアント

- データ形式概要
    
    ```bash
    HTTPバージョン ステータスコード レスポンスフレーズ       <ステータスライン>
    フィールド名:フィールド値                            <メッセージヘッダー>
    .
    .
    .
    
    メッセージボディ                                    <メッセージボディ>
    ```
    
- RFCで定義されたデータ形式
    
    ```bash
    HTTPバージョン [SP] ステータスコード [SP] レスポンスフレーズ [CRLF]
    フィールド名 [:] [(おそらく)LWS] フィールド値 [CRLF]
    [CRLF]
    メッセージボディ
    ```
    
- データの例
    
    ```bash
    HTTP/1.1 200 OK
    Content-Encoding: gzip
    Accept-Ranges: bytes
    Age: 149023
    Cache-Control: max-age=604800
    Content-Type: text/html; charset=UTF-8
    Date: Thu, 07 Apr 2022 01:25:26 GMT
    Etag: "3147526947+ident"
    Expires: Thu, 14 Apr 2022 01:25:26 GMT
    Last-Modified: Thu, 17 Oct 2019 07:18:26 GMT
    Server: ECS (sab/5799)
    X-Cache: HIT
    Content-Length: 648
    ```
    
- 各要素
    - ステータスライン
        - HTTPバージョン
        - ステータスコード
        - レスポンスフレーズ
    - メッセージヘッダー
        - フィールド名
        - フィールド値
    - メッセージボディ
        - メッセージボディ(バイナリデータとして扱う?)
            - GETで指定されたファイルから読み出したデータ
            - POSTで指定されたCGIアプリなどが出力したデータ