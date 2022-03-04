# 注意すべき特徴

## `var` と `let`

[letについて：MDN](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Statements/let)

### ブロックスコープ

- `var`はブロックスコープのローカル変数に**ならない**
- `let`はブロックスコープのローカル変数になる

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

### for文初期化部分(考え方は上記と一緒)

- `var`はfor文の**外でも参照できる**
- `let`はfor文の中でしか参照できない

```
// ----- 一般的なfor文 ------------------------------

for (var varCounter = 0; varCounter < 3; varCounter++) {
    // 何か処理
} 
console.log(varCounter);    // => 3

for (let letCounter = 0; letCounter < 3; letCounter++) {
    // 何か処理
} 
console.log(letCounter);    // => Error

// ----- for...of文 ------------------------------

arr = [1, 2, 3];

for (var varVal of arr) {
    // 何か処理
}
console.log(varVal);    // => 3

for (let letVal of arr) {
    // 何か処理
}
console.log(letVal);    // => Error

// おまけ：constも使える。というかこっちの方が一般的
for (const constVal of arr) {
    // 何か処理
}
console.log(constVal);    // => Error
```

### 宣言前の挙動

- `var`は宣言前でも**参照はできる**
- `let`は宣言前は参照できない

```
console.log(varVar);    // => undefined
console.log(letVar);    // => Error

var varVar = 1;
let letVar = 2;
```

# React

## create-react-app

[Creating a React App… From Scratch](https://blog.usejournal.com/creating-a-react-app-from-scratch-f3c693b84658)