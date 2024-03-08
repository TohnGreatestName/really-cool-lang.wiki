This is something I should think about. Currently, the nested structs are quite annoying.
My formal parser knowledge extends to reading about half of [The Dragon Book](https://en.wikipedia.org/wiki/Compilers:_Principles,_Techniques,_and_Tools) (and another finite-state automata book that I forgot the name of) which was more than a year ago, so I am hardly knowledgeable.

We can't just eat left-to-right. Consider the expression $1 + 2 * 5$. If we ate left to right, we would follow a sequence of evaluation steps like:
* $1 + 2 * 5$
* $3 * 5$
* $15$

</br>

however the multiplication operator has higher precedence, so this should be evaluated as:
* $1 + 2 * 5$
* $1 + 10$
* $11$

</br>

Our grammar for parsing these right now looks like, in somewhat-EBNF:
```ebnf

term   ::=  factor [ "+" term | "-" term ] ;

factor ::=  number [ "*" factor | "/" factor ]
         |  '(' term ')'  ;

```
(been a while since I have written a grammar, might be off. The grammar must not be left-recursive because of the way the parser is built)

I would like to keep the recursive descent parser (building a fancier state-machine parser sounds like a pain) but
I want a nicer API for dealing with operator precedence. The nested structs right now are quite annoying.

As well, multiplication/division are on the same level here. In mathematics, they are not. They each have to be on their own level, theoretically. This is super bloated, and I need a nicer API solution for representing constructs like this.

```rust
impl Parseable for Expr {
    fn parse(state: &mut ParseCtx) -> ParseResult<Self> {
        state.begin(|ctx| {
            let num = ctx.parse::<Number>()?;
            Expr::Number(num)        
        }).then_eat::<Char<'/'>(Level(1), |ctx, val| {
            Expr::Divide(val, ctx.parse::<Expr>(Level(0))?)
        }).then_eat::<Char<'*'>(Level(2), |ctx, val| {
            Expr::Multiply(val, ctx.parse::<Expr>(Level(1))?)
        }).then_eat::<Char<'+'>(Level(3), |ctx, val| {
            Expr::Add(val, ctx.parse::<Expr>(Level(2))?)
        }).then_eat::<Char<'-'>(Level(4), |ctx, val| {
            Expr::Subtract(val, ctx.parse::<Expr>(Level(3))?)
        })
    }
}
```
This API will have ctx.parse() take in a Level parameter, and any cases of the given level or lower will be used.