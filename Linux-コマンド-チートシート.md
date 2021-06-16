# ユーザ管理系
## useradd
- オプション
## passwd
## su

# 権限系
## chmod
## chown

| TH1 | TH2 |
----|---- 
| TD1 | TD3 |
| TD2 | TD4 |

| あ | い |

# シェルスクリプト
## 参考
[シェルスクリプトの罠を避ける三つの tips](https://qiita.com/magicant/items/f3554274ee500bddaca8)
## test ([ ... ])
[man page](https://linuxjm.osdn.jp/html/GNU_sh-utils/man1/test.1.html)
## if
```
if <条件式>
then
  <処理>
elif <条件式>
then
  <処理>
else
  <処理>
fi
```
ワンライナー  
`if ...; then ...; elif ...; then ...; else ...; fi`

## here document
```
cat << EOS > output.txt
...
...
...
EOS
```
- `EOS`は何でもいい
- 最後の`EOS`は前後に何もあってはいけない
- 