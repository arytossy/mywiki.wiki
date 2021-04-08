## Reflection API
クラスのメタデータを扱う

[参考1](http://pppurple.hatenablog.com/entry/2016/08/01/225120)

[参考2](https://tyfkda.github.io/blog/2013/08/24/java-reflection.html)

## JSch
javaでSSH周りの実装をするライブラリ

[サンプル](https://simplesolution.dev/spring-boot-sftp-file-transfer-using-jsch-java-library/)

- サーバのホスト鍵はknown_hostsに記載してあるアルゴリズムを要チェック！  
JschのConfigで、"server_host_key"の値にアルゴリズムを列挙するが、その順番によってどのホスト鍵がサーバから送られてくるかが決まる。  
[Java Doc (Configで設定できるパラメータ一覧がある)](https://epaul.github.io/jsch-documentation/javadoc/com/jcraft/jsch/JSch.html)

- OpenSSH 7.8以上だとssh-keygenで作られる鍵ファイルのヘッダが、JSchで対応していない  
=>"-m pem"オプションで鍵を生成する必要あり。  
[参考リンク](https://mkyong.com/java/jsch-invalid-privatekey-exception/)  
[参考リンク(Qiita)](https://qiita.com/working-cat/items/027a723de43f90f6726a)

## Zip圧縮
[サンプル](https://itsakura.com/java-writezip)


### SFTP 公開鍵認証に使う秘密鍵について

Spring integration SFTPアダプターが内部的に使用しているライブラリ：[Jsch](http://www.jcraft.com/jsch/)  

OpenSSH 7.8以降の`ssh-keygen`で生成される秘密鍵は  
OPENSSH形式のフォーマットがデフォルト  
以下のヘッダで始まる
```
-----BEGIN OPENSSH PRIVATE KEY-----
```

しかし、JschではOPENSSH形式のフォーマットに対応していない  
公開鍵認証に使用する秘密鍵はPEM形式のフォーマットである必要がある  
RSA鍵の場合は以下のヘッダで始まる  
```
-----BEGIN RSA PRIVATE KEY-----
```

OpenSSH 7.8以降の`ssh-keygen`で鍵を生成する場合はPEM形式で作成すること  
```
# ssh-keygen -m pem
```

既にOPENSSH形式で生成してしまっている場合は以下のcommandでフォーマットをPEM形式に変換する  
鍵の中身自体は変わらないので、サーバに上げなおさなくてもそのまま認証に使える
```
# ssh-keygen -p -N "" -m pem -f <対象の秘密鍵ファイル>
```
パーミッションが開きすぎ！と怒られるときは700に変更
```
# chmod 700 <対象の秘密鍵ファイル>
```


### 開発環境周りのTODO:
