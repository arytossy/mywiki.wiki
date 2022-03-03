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
    echo $item . PHP_EOL;
}


```