# 注意すべき特徴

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

# アンチパターン

## foreach での参照渡し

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