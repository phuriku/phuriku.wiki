JS関数はimplicit引数を２個受ける：
* arguments（関数を呼び出した際に渡した引数）
  * 注：配列みたいだけど、配列じゃない
* this（つまり、関数が呼び出されたcontext）

事例：
```
var zeroParams = function() {
  return this;
}
```

関数名からわかるようにzeroParamsは引数を受けない。それでも、引数を渡せる。

```
zeroParams(1)
```

というふうにzeroParams関数を呼び出せば、argumentsは[1]になる。

```
zeroParams(1,2,3)
```

と呼び出せば、argumentsは[1,2,3]となる。

thisは関数が呼び出された環境（context）を指す。JSでは、関数が様々な環境で呼ぶことができる。例えば、