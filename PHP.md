# 注意すべき特徴

## 比較演算子「==」

[公式ドキュメント：比較演算子](https://www.php.net/manual/ja/language.operators.comparison.php)

> $a == $b	等しい	型の相互変換をした後で $a が $b に等しい時に true。

**※特に(個人的には)NULLとの比較に注意！**

```
php > echo (0 == null) ? "yes" : "no";
yes
php > echo ("" == null) ? "yes" : "no";
yes
php > echo ([] == null) ? "yes" : "no";
yes
php > echo (0 === null) ? "yes" : "no";
no
php > echo ("" === null) ? "yes" : "no";
no
php > echo ([] === null) ? "yes" : "no";
no
php > echo (null === null) ? "yes" : "no";
yes
```

※関連して、いろいろな比較について注意しよう。[公式ドキュメント：PHP型の比較表](https://www.php.net/manual/ja/types.comparisons.php)

## foreach での各要素を受けとる変数のスコープ

foreach の as 後の変数は、foreach ブロックのローカル変数**ではない！**

```
$array = [1, 2, 3];

foreach ($array as $item) {
    // なにか処理
}

// この時点で、$item は $array の最後の値を持っている。
echo $item;   // => 3
```

## 配列の順番と整数添え字

[PHP公式ドキュメント](https://www.php.net/manual/ja/language.types.array.php)

> PHP の配列は、実際には順番付けられたマップです。

PHPでは**連想配列しかない**と考えるといいかも。
keyなしで配列を定義したとしても、自動で整数のkeyが振られる。
keyとは別に順序も保持している。

```
// keyなしで定義すると、0始まりの整数添え字が振られる
$arr = ["a", "b", "c"];
var_dump($arr);    // => ([0]=>"a", [1]=>"b", [2]=>"c")

// 添え字を指定しても、順序は追加した順
$shuffled[1] = $arr[1];    // "b"
$shuffled[0] = $arr[0];    // "a"
$shuffled[2] = $arr[2];    // "c"
var_dump($shuffled);    // => ([1]=>"b", [0]=>"a", [2]=>"c")

// foreach は**順序**で繰り返す
foreach ($shuffled as $index => $val) {
    echo $index . ":" . $val . " ";
}
// => 1:b 0:a 2:c

// 添え字と値はいつも一対
echo $shuffled[0];    // => a
echo $shuffled[1];    // => b
echo $shuffled[2];    // => c
```

# アンチパターン

## foreach での参照渡し

公式でアンチパターンとなっているわけではないが、一般的な認識としてそうなんではなかろうか。

```
$array = [1, 2, 3];

foreach ($array as &$item) {
    $item *= 10;
}

// $item は $array[2] を参照したまま
// ここで unset すればいいけど、忘れそう
// unset($item);

foreach ($array as $item) {
    // $array の各要素が $item に代入されるが、
    // $item は $array[2] を参照しているので、
    // $array[2] = 各要素 も同時に行われる
    echo $item . " ";
}

// 期待される結果：10 20 20
// $array[2] の値が最終的に $array[1] の値になっている。
```
対策↓
```
$array = [1, 2, 3];

foreach ($array as $index => $item) {
    $item *= 10;
    // インデックスを使って明示的に配列を操作する
    $array[$index] = $item;
}

foreach ($array as $item) {
    echo $item . " ";
}

// 期待される結果：10 20 30
```