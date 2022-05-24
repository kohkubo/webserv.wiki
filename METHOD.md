# GET
The GET method requests transfer of a current selected representation for the target resource.
GETメソッドは、ターゲットリソースに対して現在選択されている表現の転送を要求します。

GET is the primary mechanism of information retrieval and the focus of almost all performance optimizations.
GETは、情報検索の主要なメカニズムであり、ほとんどすべてのパフォーマンス最適化の焦点です。

Hence, when people speak of retrieving some identifiable information via HTTP, they are generally referring to making a GET request.
したがって、人々がHTTPを介していくつかの識別可能な情報を取得することについて話すとき、彼らは一般的にGET要求を行うことを指します。

It is tempting to think of resource identifiers as remote file system pathnames and of representations as being a copy of the contents of such files.
リソース識別子をリモートファイルシステムのパス名と見なし、表現をそのようなファイルの内容のコピーと見なすのは魅力的です。

In fact, that is how many resources are implemented (see Section 9.1 for related security considerations).
実際、これは実装されているリソースの数です（関連するセキュリティの考慮事項についてはセクション9.1を参照してください）。

However, there are no such limitations in practice.
ただし、実際にはそのような制限はありません。

The HTTP interface for a resource is just as likely to be implemented as a tree of content objects, a programmatic view on various database records, or a gateway to other information systems.
リソースのHTTPインターフェイスは、コンテンツオブジェクトのツリー、さまざまなデータベースレコードのプログラムビュー、または他の情報システムへのゲートウェイとして実装される可能性があります。

Even when the URI mapping mechanism is tied to a file system, an origin server might be configured to execute the files with the request as input and send the output as the representation rather than transfer the files directly.
URIマッピングメカニズムがファイルシステムに関連付けられている場合でも、オリジンサーバーは、ファイルを直接転送するのではなく、要求を入力としてファイルを実行し、出力を表現として送信するように構成されている場合があります。

Regardless, only the origin server needs to know how each of its resource identifiers corresponds to an implementation and how each implementation manages to select and send a current representation of the target resource in a response to GET.
とにかく、オリジンサーバーだけが、その各リソース識別子が実装にどのように対応するか、および各実装がGETへの応答でターゲットリソースの現在の表現を選択して送信する方法を知る必要があります。

A client can alter the semantics of GET to be a "range request", requesting transfer of only some part(s) of the selected representation, by sending a Range header field in the request ([RFC7233]).
クライアントは、リクエストでRangeヘッダーフィールドを送信することにより、GETのセマンティクスを「範囲リクエスト」に変更し、選択した表現の一部のみの転送をリクエストできます（[RFC7233]）。

A payload within a GET request message has no defined semantics;
GET要求メッセージ内のペイロードには定義されたセマンティクスがありません。

sending a payload body on a GET request might cause some existing implementations to reject the request.
GETリクエストでペイロード本体を送信すると、一部の既存の実装がリクエストを拒否する可能性があります。

The response to a GET request is cacheable;
GETリクエストへの応答はキャッシュ可能です。

a cache MAY use it to satisfy subsequent GET and HEAD requests unless otherwise indicated by the Cache-Control header field (Section 5.2 of [RFC7234]).
キャッシュは、Cache-Controlヘッダーフィールド（[RFC7234]のセクション5.2）で特に示されていない限り、後続のGETおよびHEAD要求を満たすために使用できます（MAY）。

# POST
## [mdn](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/POST)
クライアントは, HTMLフォームを介して3種類のcontent-typeでボディを送る  
HTMLフォーム以外にもXMLHttpRequestを介したリクエストがあるらしいが詳細不明
- `application/x-www-form-urlencoded`  
データをURLエンコード(`key=value&key=value`形式)して送信  
英数字以外は%でエンコードされる, そのためバイナリデータには向かないとか(?)  
htmlの<enctype>でcontent-typeを指定しなければデフォルトでこのtype  
<method>でGETを指定して送信するとターゲットURLの末尾に連結して(`URL?key=value&key=value`)リクエストされる
- `multipart/form-data`  
データを境界線(boundary)で区切ったマルチパートで送信  
各パートは`Content-Disposition`でkeyとvalueが指定される
```
// フィールド
Content-Type: multipart/form-data; boundary=----WebKitFormBoundaryO5quBRiT4G7Vm3R7
```
```
// ボディ
------WebKitFormBoundaryO5quBRiT4G7Vm3R7
Content-Disposition: form-data; name="message"

Hello
------WebKitFormBoundaryO5quBRiT4G7Vm3R7
Content-Disposition: form-data; name="file"; filename="a.txt"
Content-Type: text/plain

aaa
------WebKitFormBoundaryO5quBRiT4G7Vm3R7--
```
- `text/plain`  
データをプレーンテキストで送信

## [RFC 7231: Semantics and Content](https://tex2e.github.io/rfc-translater/html/rfc7231.html) 
### 4.3.3. POST
The POST method requests that the target resource process the representation enclosed in the request according to the resource's own specific semantics. For example, POST is used for the following functions (among others):

POSTメソッドは、リソース自体の特定のセマンティクスに従って、ターゲットリソースがリクエストに含まれる表現を処理することをリクエストします。たとえば、POSTは（特に）次の機能に使用されます。

o Providing a block of data, such as the fields entered into an HTML form, to a data-handling process;

o HTMLフォームに入力されたフィールドなどのデータのブロックをデータ処理プロセスに提供します。

o Posting a message to a bulletin board, newsgroup, mailing list, blog, or similar group of articles;

o 掲示板、ニュースグループ、メーリングリスト、ブログ、または同様の記事グループにメッセージを投稿する。

o Creating a new resource that has yet to be identified by the origin server; and

o オリジンサーバーによってまだ識別されていない新しいリソースを作成します。そして

o Appending data to a resource's existing representation(s).

o リソースの既存の表現にデータを追加します。

An origin server indicates response semantics by choosing an appropriate status code depending on the result of processing the POST request; almost all of the status codes defined by this specification might be received in a response to POST (the exceptions being 206 (Partial Content), 304 (Not Modified), and 416 (Range Not Satisfiable)).

オリジンサーバーは、POSTリクエストの処理結果に応じて適切なステータスコードを選択することにより、応答セマンティクスを示します。この仕様で定義されているほとんどすべてのステータスコードは、POSTへの応答で受信される可能性があります（例外は206（部分的なコンテンツ）、304（変更されていない）、および416（範囲が満たされていません））。

If one or more resources has been created on the origin server as a result of successfully processing a POST request, the origin server SHOULD send a 201 (Created) response containing a Location header field that provides an identifier for the primary resource created (Section 7.1.2) and a representation that describes the status of the request while referring to the new resource(s).

POSTリクエストを正常に処理した結果、1つ以上のリソースがオリジンサーバーで作成された場合、オリジンサーバーは、作成されたプライマリリソースの識別子を提供するLocationヘッダーフィールドを含む201（Created）応答を送信する必要があります（セクション7.1）。 .2）および新しいリソースを参照しながらリクエストのステータスを説明する表現。

Responses to POST requests are only cacheable when they include explicit freshness information (see Section 4.2.1 of [RFC7234]). However, POST caching is not widely implemented. For cases where an origin server wishes the client to be able to cache the result of a POST in a way that can be reused by a later GET, the origin server MAY send a 200 (OK) response containing the result and a Content-Location header field that has the same value as the POST's effective request URI (Section 3.1.4.2).

POSTリクエストへの応答は、明示的な鮮度情報が含まれている場合にのみキャッシュできます（[RFC7234]のセクション4.2.1を参照）。ただし、POSTキャッシングは広く実装されていません。オリジンサーバーがクライアントがPOSTの結果を後のGETで再利用できる方法でキャッシュできるようにしたい場合、オリジンサーバーは結果とContent-Locationを含む200（OK）応答を送信できます（MAY）。 POSTの有効なリクエストURIと同じ値を持つヘッダーフィールド（セクション3.1.4.2）。

If the result of processing a POST would be equivalent to a representation of an existing resource, an origin server MAY redirect the user agent to that resource by sending a 303 (See Other) response with the existing resource's identifier in the Location field. This has the benefits of providing the user agent a resource identifier and transferring the representation via a method more amenable to shared caching, though at the cost of an extra request if the user agent does not already have the representation cached.

POSTの処理結果が既存のリソースの表現と同等である場合、オリジンサーバーは、Locationフィールドに既存のリソースの識別子を含む303（その他を参照）応答を送信することにより、ユーザーエージェントをそのリソースにリダイレクトできます（MAY）。これには、ユーザーエージェントにリソース識別子を提供し、共有キャッシュに適した方法で表現を転送するという利点がありますが、ユーザーエージェントが表現をまだキャッシュしていない場合は追加の要求が発生します。

### 3.1.1. Processing Representation Data
    - 3.1.1.5. Content-Type