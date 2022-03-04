# 注意すべき特徴

## `var` と `let`

[letについて：MDN](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Statements/let)

### ブロックスコープ

`var`はブロックスコープのローカル変数に**ならない**
`let`はブロックスコープのローカル変数になる

```
function hoge() {
    if (condition) {
        var varVar = 1;
        let letVar = 2;
    }
    console.log(varVar);    // => 1 or undefined
    console.log(letVar);    // => Error
}
// さすがに関数スコープにおいてはローカル変数
console.log(varVar);    // => Error
console.log(letVar);    // => Error
```

### for文初期化部分



# React

## create-react-app

[Creating a React App… From Scratch](https://blog.usejournal.com/creating-a-react-app-from-scratch-f3c693b84658)