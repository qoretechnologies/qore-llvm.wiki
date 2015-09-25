### Notes
Note: this is page describes only the subset of Qore grammar currently implemented in qore-llvm. Productions are being added as they are implemented.

Note: Productions marked with an X are temporary and not part of the Qore language.

Legend: Nonterminals are links, e.g. [block][], terminals are written in typewriter font, e.g. `Identifier`, literal terminals (keywords and symbols) are bold, e.g. __`catch`__.

### Table of content
   Group    | Nonterminals
------------|--------------
Program     | [program][]
Statements  | [statements][] [block][] [statement][]
Expressions | [exp][] [assignment][] [additiveExpr][] [prefixExpr][] [primaryExpr][]

### Productions
#### Program
##### <a name="program"></a>
   | program
:-:|:-------
 X | ➜ [statements][]

#### Statements
##### <a name="statements"></a>
   | statements
:-:|:----------
   | ➜ λ
   | ➜ [statements][] [statement][]

##### <a name="block"></a>
   | block
:-:|:-----
   | ➜ __`{`__ [statements][] __`}`__

##### <a name="statement"></a>
   | statement
:-:|:---------
 X | ➜ __`print`__ [exp][] __`;`__
 X | ➜ __`;`__
   | ➜ [exp][] __`;`__
   | ➜ [block][]
   | ➜ __`if`__ __`(`__ [exp][] __`)`__ [statement][]
   | ➜ __`if`__ __`(`__ [exp][] __`)`__ [statement][] __`else`__ [statement][]
   | ➜ __`try`__ [statement][] __`catch`__ __`(`__ `Identifier` __`)`__ [statement][]

#### Expressions
##### <a name="exp"></a>
   | exp
:-:|:---
   | ➜ [assignment][]

##### <a name="assignment"></a>
   | assignment
:-:|:---
   | ➜ [additiveExpr][]
   | ➜ [additiveExpr][] __`=`__ [assignment][]

##### <a name="additiveExpr"></a>
   | additiveExpr
:-:|:---
   | ➜ [prefixExpr][]
   | ➜ [additiveExpr][] __`+`__ [prefixExpr][]

##### <a name="prefixExpr"></a>
   | prefixExpr
:-:|:---
   | ➜ [primaryExpr][]
   | ➜ __`trim`__ [prefixExpr][]

##### <a name="primaryExpr"></a>
   | primaryExpr
:-:|:---
   | ➜ `Number`
   | ➜ `String`
   | ➜ `Identifier`
   | ➜ __`my`__ `Identifier`

[program]: #program
[statements]: #statements
[statement]: #statement
[block]: #block
[exp]: #exp
[assignment]: #assignment
[additiveExpr]: #additiveExpr
[prefixExpr]: #prefixExpr
[primaryExpr]: #primaryExpr
