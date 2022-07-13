# curlとは？

さまざまなプロトコルを用いてデータを転送するコマンドラインツールです。

プロキシサポート、ユーザー認証、FTPアップロード、HTTPポスト、SSL接続、Cookie、ファイル転送再開などの便利なトリックを多数提供します。

## 主な対応プロトコル

PROTOCOL | 説明
-- | --
DICT | Lets you lookup words using online dictionaries.
FILE | Read or write local files. curl does not support accessing file://URL remotely, but when running on Microsoft Windows using the　native UNC approach will work.
FTP(S) | curl supports the File Transfer Protocol with a lot of tweaks and levers. With or without using TLS.
GOPHER(S) | Retrieve files.
HTTP(S) | curl supports HTTP with numerous options and variations. It can speak HTTP version 0.9, 1.0, 1.1, 2 and 3 depending on build options and the correct command line options.
IMAP(S) | Using the mail reading protocol, curl can "download" emails for you. With or without using TLS.
LDAP(S) | curl can do directory lookups for you, with or without TLS.
MQTT | curl supports MQTT version 3. Downloading over MQTT equals "subscribe" to a topic while uploading/posting equals "publish" on a topic. MQTT over TLS is not supported (yet).
POP3(S) | Downloading from a pop3 server means getting a mail. With or without using TLS.
RTMP(S) | The Realtime Messaging Protocol is primarily used to server streaming media and curl can download it.
RTSP | curl supports RTSP 1.0 downloads.
SCP | curl supports SSH version 2 scp transfers.
SFTP | curl supports SFTP (draft 5) done over SSH version 2.
SMB(S) | curl supports SMB version 1 for upload and download.
SMTP(S) | Uploading contents to an SMTP server means sending an email. With or without TLS.
TELNET | Telling curl to fetch a telnet URL starts an interactive session where it sends what it reads on stdin and outputs what the server sends it.
TFTP | curl can do TFTP downloads and uploads.


## 使い方

### SYNOPSIS

```
curl [options / URLs]
```

### 例

```sh
❯ curl www.example.com

<!doctype html>
<html>
<head>
    <title>Example Domain</title>

    <meta charset="utf-8" />
    <meta http-equiv="Content-type" content="text/html; charset=utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <style type="text/css">
    body {
        background-color: #f0f0f2;
        margin: 0;
        padding: 0;
        font-family: -apple-system, system-ui, BlinkMacSystemFont, "Segoe UI", "Open Sans", "Helvetica Neue", Helvetica, Arial, sans-serif;
        
    }
    div {
        width: 600px;
        margin: 5em auto;
        padding: 2em;
        background-color: #fdfdff;
        border-radius: 0.5em;
        box-shadow: 2px 3px 7px 2px rgba(0,0,0,0.02);
    }
    a:link, a:visited {
        color: #38488f;
        text-decoration: none;
    }
    @media (max-width: 700px) {
        div {
            margin: 0 auto;
            width: auto;
        }
    }
    </style>    
</head>

<body>
<div>
    <h1>Example Domain</h1>
    <p>This domain is for use in illustrative examples in documents. You may use this
    domain in literature without prior coordination or asking for permission.</p>
    <p><a href="https://www.iana.org/domains/example">More information...</a></p>
</div>
</body>
</html>
```

## 便利なオプション

```sh
## 出力先指定 -o
curl www.example.com -o test.txt
## サイレント -s
curl www.example.com -o test.txt -s
## エラーはサイレントしない　-S, --show-error
curl www.example.com -o test.txt -sS
##　レスポンスヘッダー情報も合わせて出力
curl www.example.com -i
## レスポンスヘッダー情報のみを出力
curl www.example.com -I
## リクエストヘッダーを出力　-v
curl www.example.com -v
## リクエストヘッダーのみ抽出 (全ての出力から'>'で始まる行のみ表示)
curl example.com -v 2>&1 | grep -E '^>'
## hostの指定
curl localhost:8080 -H "Host: example.com"
## 生のデータ(chunkを整形する前)を取得する(chunkは16進ということに注意)  
curl -v --raw localhost:8080/cgi-bin/cgi_test/add_header.py

curl -v -H 'Content-Type: text/html' -d "name=test" localhost:5000 
```