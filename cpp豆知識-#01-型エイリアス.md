# 型エイリアス
型エイリアスとは、型に別の名前をつけ宣言することである。  
これを使用することで、コードの記述量が減る、可読性が高くなる、  
型の変更が用意になるなどのメリットがある。

### 古い使い方
C言語では`typedef`キーワードを用いて、  

`typedef {OldType} {NewType};`  

のように書くことで型エイリアスを作成できる。  
例えば、下記のように記述すると、型`unsigned int`を、`u_int`と記述することで使用できるようになる。
  
`typedef unsigned int u_int`  
  
では、次のような型の場合はどうだろうか  

1. `typedef static const unsigned int scu_int`  
2. `typedef unsigned short int (*func)(int, int, const char*, ...);`  

1つめの場合、複雑ではあるものの、`scu_int`が新しい型名であることはわかる。  
だが、2つめに関してはどの部分が新しい型名なのかですら直感的にわかりにくく、コードの可読性が一気に落ちてしまう。  

　  
### 新しい使い方
そこで、C++にて追加された`using`キーワードを使い、型エイリアスを作成するのがよい。  
`using`キーワードは、

`using {NewType} = {OldType};`  
  
と記述することで使用できる。  
これを使用して先ほどのコードを書き直すと、

1. `using scu_int = static const unsigned int;`  
2. `using func = unsigned short int (*)(int, int, const char*, ...);`

となり、段違いに直感的で読みやすいコードを書くことができる。  
このため、現在では`typedef`は推奨されておらず、代わりとして`using`を使用するのが好ましい。  

結論 : using使おう！