- 参考  
[wiki](https://ja.wikipedia.org/wiki/ABNF)  
[RFC内のルール](https://datatracker.ietf.org/doc/html/rfc7230#section-3.2.6)

- 抜粋
```
token          = 1*tchar

tchar          = "!" / "#" / "$" / "%" / "&" / "'" / "*"
                    / "+" / "-" / "." / "^" / "_" / "`" / "|" / "~"
                    / DIGIT / ALPHA
                    ; any VCHAR, except delimiters
OWS = *( SP / HTAB )

RWS = 1*( SP / HTAB )
```