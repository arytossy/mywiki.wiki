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