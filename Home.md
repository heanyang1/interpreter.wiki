Here are something related to this project, including some implementation details and instructions for those who wants to do the assignment.

## Motivation

- The original assignment framework works with a very old version of OCaml (probably 4.06.1 as [the lab](https://stanford-cs242.github.io/f19/labs/ocaml) suggested). The oldest version that supports `core` package is 4.07 and I can not even run the reference solution binary on it.
- I didn't find a way to configure VSCode properly to support 4.x environments.
- I have tried to port the project to OCaml 5.x but found that it is easier to rewrite the whole thing in Rust.
- Rust provides as much functional programming infrastructure as OCaml did.
- Rust has a better package manager, a better compiler, better IDE support, better backward compatibility, etc.

## Different grammar

Some major ambiguity that can't be solved (by me. Make a PR if you can solve it!) without changing the grammar:
- `1-2` can be interpreted as `1` applies to `-2` or `1` minus `2`. The former's type is incorrect but we can't check type when parsing. Solution: we assume that all constant integers are positive. You can write `0-2` to represent `-2` in your code.
- `=` is used multiple times and causes ambiguity: when the parser get tokens `inj 1 =`, it can not decide whether it is `inj 1 = L as ...` or `inj 1 = 1 = L as ...`. Maybe it is possible to change the precedence so that the latter is invalid, but it may break other things. I took a simple approach: to change the equal symbol to `==`.

## Monads

You should know what monad is before reading this section. Here are some very good introductory materials (unfortunately they are all using Haskell):
- Bartosz Milewski's blog: read [Kleisli Categories](https://bartoszmilewski.com/2014/12/23/kleisli-categories/) and [Monads: Programmer’s Definition](https://bartoszmilewski.com/2016/11/21/monads-programmers-definition/)
- [Haskell wiki](https://wiki.haskell.org/All_About_Monads)

We can defined monad as a trait in Rust:
```rust
pub trait Monad<T> {
    /// just a dirty trick to use `Monad<U>` inside `Monad<T>`
    type Output<U>: Monad<U>;

    /// The `>>=` operator
    fn bind<U>(self, f: impl FnOnce(T) -> Self::Output<U>) -> Self::Output<U>;

    // The `return` operator
    fn ret(value: T) -> Self::Output<T>;
}
```

There is a [`do!()` macro](https://github.com/heanyang1/interpreter/tree/master/src/monad.rs#L23) that performs like Haskell's `do` notation:
```rust
do!(
  f() => a,
  g() => b,
  h(a, b)
)
// is equivalent to
f().bind(
  |a| (
    g().bind(
      |b| h(a, b)
    )
  )
)
```

I defined a writer monad in [dotgen.rs](https://github.com/heanyang1/interpreter/tree/master/src/dotgen.rs) to generate Graphviz code:
```rust
struct Writer<T> {
    value: T,
    output: String,
}

impl<T> Monad<T> for Writer<T> {
    type Output<U> = Writer<U>;

    fn bind<U>(self, f: impl FnOnce(T) -> Writer<U>) -> Writer<U> {
        let Writer { value, output } = f(self.value);
        Writer {
            value,
            output: self.output + &output,
        }
    }

    fn ret(value: T) -> Writer<T> {
        Writer {
            value,
            output: String::new(),
        }
    }
}
```

The writer monad is like a logger: `to_graph` performs a DFS over the graph and "logs" the graphviz code wrapped in a writer monad. The output string will be concatenated together automatically:
```rust
trait ToGraph {
    fn to_graph(&self, parent: NodeIndex) -> Writer<()>;
}

fn new_node<T>(name: T, parent: NodeIndex, color: &str) -> Writer<NodeIndex>
where
    T: ToString,
{
    let cur = NodeIndex::new(parent.name.clone());
    Writer {
        value: cur.clone(),
        output: // the graphviz code of this node,
    }
}

impl ToGraph for Expr {
    fn to_graph(&self, parent: NodeIndex) -> Writer<()> {
        match self {
            Expr::Var(_) => do_!(
                new_node(self, parent, "red"),
                Writer::ret(())
            ),
            Expr::Addop { binop, left, right } => do_!(
                new_node(binop, parent, "red") => cur,
                left.to_graph(cur.clone()),
                right.to_graph(cur)
            ),
            // ...
        }
    }
}
```

Another example of monad is error handling. Rust handles error using `Result`, which is essentially a sum type or normal result and an `Err`. It is easy to define a monad trait for `Result`:
```rust
impl<T, E> Monad<T> for Result<T, E> {
    type Output<U> = Result<U, E>;

    fn bind<U>(self, f: impl FnOnce(T) -> Result<U, E>) -> Result<U, E> {
        match self {
            Ok(x) => f(x),
            Err(e) => Err(e),
        }
    }
}
```

Then you can assume that the function always have correct arguments while the error cases will be handled automatically:
```Rust
Expr::Addop { left, right, .. } => do_!(
    type_check_expr(left, ctx.clone()) => tau_left,
    type_check_expr(right, ctx) => tau_right,
    match (tau_left.clone(), tau_right.clone()) {
        (Type::Num, Type::Num) => Ok(Type::Num),
        _ => Err(/* error message */),
    }
)
```

This is similar to how the original assignment code handles error:
```OCaml
| Expr.Binop {left; right; _} ->
typecheck_expr ctx left >>= fun tau_left ->
typecheck_expr ctx right >>= fun tau_right ->
(match (tau_left, tau_right) with
 | (Type.Num, Type.Num) -> Ok Type.Num
 | _ -> Error (* error message *))
```

Rust actually has built-in syntactic sugar `?` for binding `Result`. The code above is equivalent to:
```rust
Expr::Addop { left, right, .. } => {
    let tau_left = type_check_expr(left, ctx.clone())?;
    let tau_right = type_check_expr(right, ctx.clone())?;
    match (tau_left.clone(), tau_right.clone()) {
        (Type::Num, Type::Num) => Ok(Type::Num),
        _ => Err(/* error message */),
    }
}
```

## `to_debruijn`

In the original assignment framework, `to_debruijn` uses `aux` function inside its function body to have access to the `depth` map. This makes it impossible to handle polymorphic types. For example:
```
tyfun a -> fun (x : a) -> x
```
has the AST
```
ast = TyLam {
    a: "a", // (1)
    e: Lam {
        x: "x",
        tau: Var("a"), // (2)
        e: Var("x"),
    },
},
```

If we call `Expr::to_debruijn(ast)`, then it is impossible to pass the depth information obtained at (1) to (2) because we can only call `Type::to_debruijn` without a depth map.

My solution is to add a `to_debruijn_map()` function which is similar to `substitute_map()` so that `Expr::to_debruijn_map()` can call `Type::to_debruijn_map()` with the depth map and vice versa.

## Notes for assignment takers

I made a branch that contains skeleton code just like the original assignment. To see the branch:
```sh
git checkout skeleton
```

You need to complete the code at `todo!()` macros.

The test code are organized according to [the recommended way of work](https://stanford-cs242.github.io/f19/assignments/assign4/#interpreter-overview). The test file that starts with number $i$ can be taken after you have finished the $i$-th part of the interpreter. To run the test file with name `test_name.rs`:
```sh
cargo test --package interpreter --test test_name -- tests --show-output
```
