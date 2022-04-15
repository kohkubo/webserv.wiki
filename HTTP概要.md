参考までにnotionのまとめたやつ貼っておきます。 [ネットワークはなぜ繋がるのか](https://cultured-cesium-f95.notion.site/341ca7306ad844a3b2367aadbb81dc46)

# メッセージ形式
参考: [RFC7230](https://tex2e.github.io/rfc-translater/html/rfc7230.html)  
記法: [ABNF](https://ja.wikipedia.org/wiki/ABNF)  

- HTTP メッセージ全体の文法
```
HTTP-message	= start-line *( header-field CRLF ) CRLF [ message-body ]
```

- start-line
```
start-line	= request-line / status-line
```

- リクエストのstart-line
```
request-line	= method SP request-target SP HTTP-version CRLF
method		= token
token		= 1*tchar
tchar		= "!" / "#" / "$" / "%" / "&" / "'" / "*" / "+" / "-" / "." / "^" / "_" / "`" / "|" / "~" / DIGIT / ALPHA ; any VCHAR, except delimiters
```

- レスポンスのstart-line
```
status-line	= HTTP-version SP status-code SP reason-phrase CRLF
status-code 	= 3DIGIT
reason-phrase	= *( HTAB / SP / VCHAR / obs-text )
obs-text	= %x80-FF
```

- header-field  
※行頭に空白を挟むことで行の拡張ができるという話がありましたが, 
message/httpメディアタイプ(content-type?)を除いて, 新仕様からは廃止されていました
```
header-field	= field-name ":" OWS field-value OWS
field-name	= token
field-value	= *( field-content / obs-fold )
field-content	= field-vchar [ 1*( SP / HTAB ) field-vchar ]
field-vchar	= VCHAR / obs-text
obs-fold	= CRLF 1*( SP / HTAB ) ; obsolete line folding ; see Section 3.2.4
OWS		= *( SP / HTAB ) ; optional whitespace
```

- message-body
```
message-body 　　　　　　= *OCTET
```

### localhost:5001へのリクエスト中身
- chromeブラウザからlocalhost:5001へアクセスした際のリクエスト(デベロッパーツールで確認)
```
GET / HTTP/1.1
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.9
Accept-Encoding: gzip, deflate, br
Accept-Language: en-US,en;q=0.9,ja;q=0.8
Cache-Control: max-age=0
Connection: keep-alive
Cookie: pma_lang=en; phpMyAdmin=a6fd74e7bc7c998e23c0bb327e685089
Host: localhost:5001
Sec-Fetch-Dest: document
Sec-Fetch-Mode: navigate
Sec-Fetch-Site: none
Sec-Fetch-User: ?1
Upgrade-Insecure-Requests: 1
User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/100.0.4896.75 Safari/537.36
sec-ch-ua: " Not A;Brand";v="99", "Chromium";v="100", "Google Chrome";v="100"
sec-ch-ua-mobile: ?0
sec-ch-ua-platform: "macOS"
```
