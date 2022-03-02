# アンチパターン

## foreach での参照渡し

```
foreach ($array as &$item) {
    $item += 1;
}

foreach ($array as $item) {
    echo $item;
}
```