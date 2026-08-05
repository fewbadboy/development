# Rust

## update

```sh
# 已安装后
rustup update

rustc --version

# uninstall
rustup self uninstall
```

## 变量

可以先声明后初始化

使用前必须初始化

```rust
// 变量的赋值默认是由赋值表达式右边的类型推导决定
// 只有当你显示声明变量类型，编译器才会严格按照你的类型进行检查和匹配
let a_binding; // 声明, 但是不知道类型
{
    a_binding = 10; // 初始化，同时声明类型为 i32
}
```

## Ownership

一套用于管理Rust程序如何管理内存的规则

1. 分配内存
2. 变量超出作用域时返回内存, 清理内存

Rust 内置标准库只给基础类型 Copy 特征，其他类型都实现了 Move 特征
`(i32, String)` 元组没实现 Copy Trait

1. 栈数据赋值/传参 默认全部是 Copy（原变量存活）
2. 堆数据赋值/传参 默认全部是 Move（原变量被销毁），不想 Move 堆数据，就用 `&`
3. 引用（`&` 共享只读 / `&mut` 独占可写入），无论数据在栈还是堆、实现没实现 Copy，统统走借用机制（不发生 Move，也不转移所有权）

## Reference

- reference 不会带 ownership(创建 reference 的方式称为 borrowing)
- 同一作用域或生命周期内只能拥有一个可变引用((`&mut t`))或拥有任意数量的不可变引用
- reference 必须始终有效

`ref` 解构绑定时,声明是引用 而不是 move。主要 match 模式匹配和 let 解构时声明借用

```rust
struct Person {
  name: String,
  age: Box<u8>
}
let person = Person {
  name: String::from("Alice"),
  age: Box::new(20)
}
let Person { name, ref age } = person;

let reference = &4;
match reference {
    &val => println!("Got a value via destructuring: {:?}", val),
}
match *reference {
    val => println!("Got a value via destructuring: {:?}", val),
}

let value = 5;
match value {
    ref r => println!("Got a reference to a value: {:?}", r),
}

let mut mut_value = 6;
match mut_value {
    ref mut m => {
        *m += 10;
        println!("We added 10. `mut_value`: {:?}", m);
    },
}
```

## match

`if let ... else ...`

```rust
let a = Some(7);
if let Some(v) = a {
  println!("{}", v);
}
```

`while let ...`

`id @ 1..=10` 匹配 id 1 到 10 之间的整数

## 闭包

```rust
let contains = |x| x == 7;
```

## Traits 和 Lifetimes

```rust
trait Person {
    fn name(&self) -> String;
}
// Person is a supertrait of Student.
// Implementing Student requires you to also impl Person.
trait Student: Person {
    fn university(&self) -> String;
}
```

边界约束，实现了 `Display` 和 `Debug` 特征的类型，都可以作为参数传递

```rust
fn printer<T: Display + Debug>(item: T) {
    println!("{}", item);
}
```

```rust
struct Owner(i32);

impl Owner {
    fn add_one<'a>(&'a mut self) { self.0 += 1; }
    fn print<'a>(&'a self) {
        println!("`print`: {}", self.0);
    }
}
let mut owner = Owner(18);
owner.add_one();
owner.print(); // 19
```

## 智能指针

`Box<dyn T>` 是一个指向堆内存的指针。指针的大小在编译期是固定的

```rust
enum List {
    Cons(i32, Box<List>),
    Nil,
}
```

`Cons` cons list 是一个数据结构，递归类型

```rust
// Trait
// Deref 它借用 self 并返回内部数据的引用
// Drop 允许你自定义当某个值即将超出范围时的处理方式
fn main() {
    let x = 5;
    let y = Box::new(x);
    assert_eq!(5, x);
    assert_eq!(5, *y);
}
```

`Arc<Mutex<T>>` 是一个原子引用计数指针，用于在多个线程之间共享修改权，线程安全
`RefCell<T>` 是一个可变引用，用于在运行时检查是否多个可变引用存在

`Cow<T>` Clone On Write，用于在需要时才复制数据，否则直接引用数据

## 并行

`thread::scope` 是一个线程作用域，用于在多个线程之间共享数据

带 `move` 关键字的闭包传递给 thread::spawn，可以确保闭包在执行时拥有所有需要的值的所有权

`mpsc` 是一个消息通道，用于在多个线程之间传递消息

`Mutex<T>` 是一个互斥锁，用于在多个线程之间共享数据

## 异步编程

`Async` `Await` `Future` `Stream`

## macro

`macro_rules!`

```rust
macro_rules! my_macro {
    () => {
        println!("Check out my macro!");
    };
}
```
