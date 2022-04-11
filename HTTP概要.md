参考までにnotionのまとめたやつ貼っておきます。 [ネットワークはなぜ繋がるのか](https://cultured-cesium-f95.notion.site/341ca7306ad844a3b2367aadbb81dc46)

```
message format
syntax notation: ABNF
説明が抜けている単語や記法はABNFのwikipediaか, RFC7230内で該当単語を検索するとヒットするはずです.


- HTTP メッセージ全体の文法
HTTP-message	= start-line *( header-field CRLF ) CRLF [ message-body ]


- start-line
start-line		= request-line / status-line

- start-line: request
request-line	= method SP request-target SP HTTP-version CRLF
method			= token
token			= 1*tchar
tchar			= "!" / "#" / "$" / "%" / "&" / "'" / "*" / "+" / "-" / "." / "^" / "_" / "`" / "|" / "~" / DIGIT / ALPHA ; any VCHAR, except delimiters

- start-line: response
status-line		= HTTP-version SP status-code SP reason-phrase CRLF
status-code 	= 3DIGIT
reason-phrase	= *( HTAB / SP / VCHAR / obs-text )
obs-text		= %x80-FF


-  header-field ※行頭に空白を挟むことで行の拡張ができるという話がありましたが, message/httpメディアタイプ(content-type?)を除いて, 新仕様からは廃止されていました
header-field	= field-name ":" OWS field-value OWS
field-name		= token
field-value		= *( field-content / obs-fold )
field-content	= field-vchar [ 1*( SP / HTAB ) field-vchar ]
field-vchar		= VCHAR / obs-text
obs-fold		= CRLF 1*( SP / HTAB ) ; obsolete line folding ; see Section 3.2.4
OWS				= *( SP / HTAB ) ; optional whitespace


- message-body
message-body = *OCTET
```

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