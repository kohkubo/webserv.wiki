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