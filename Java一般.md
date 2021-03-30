## Reflection API
クラスのメタデータを扱う

[参考1](http://pppurple.hatenablog.com/entry/2016/08/01/225120)

[参考2](https://tyfkda.github.io/blog/2013/08/24/java-reflection.html)

## JSch
javaでSSH周りの実装をするライブラリ

[サンプル](https://simplesolution.dev/spring-boot-sftp-file-transfer-using-jsch-java-library/)

- 鍵認証の場合、アルゴリズムはrsaしか対応していないよう

- OpenSSH 7.8以上だとssh-keygenで作られる鍵ファイルのヘッダが、JSchで対応していない  
=>"-m pem"オプションで鍵を生成する必要あり。  
[参考リンク](https://mkyong.com/java/jsch-invalid-privatekey-exception/)

## Zip圧縮
[サンプル](https://itsakura.com/java-writezip)