nginxの対して検証した結果を載せます。
- ディレクトリ構成
```shell
% tree dir                  
dir
├── dir2
│   └── index2.txt
└── index.txt
```
# 検証1
- location設定
```shell
}
    location /dir/ {
        root /data/;
        index  index.txt;
        autoindex on;
}

# これでも同じ結果だった(末尾/があるかないかの違い)
location /dir/ {
        root /data;
        index  index.txt;
        autoindex on;
}
```
- 結果
```
curl localhost:8080/dir -v
404

curl localhost:8080/dir/ -v
200 index

curl localhost:8080/dir/dir2 -v
301

curl localhost:8080/dir/dir2/ -v
200 autoindex
```

# 検証2
- location設定
```shell
location /dir {
        root /data;
        index  index.txt;
        autoindex on;
}

# これでも同じ結果だった(末尾/があるかないかの違い)
location /dir {
        root /data/;
        index  index.txt;
        autoindex on;
}
```
- 結果
```
curl localhost:8080/dir -v
301

curl localhost:8080/dir/ -v
200 index

curl localhost:8080/dir/dir2 -v
301

curl localhost:8080/dir/dir2/ -v
200 autoindex
```