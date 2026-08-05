# Code

## Example

```rust
let upper = 100;
fn is_odd(x: u32) -> bool {
    x % 2 == 1
}
let sum: u32 =(0..).take_while(|&n| n * n < upper) // 具备“截断（中止）”功能
    .filter(|&n| is_odd(n * n))
    .sum();
println!("functional style: {}", sum); 
```

```rust
struct Inches(i32);

impl Inches {
    fn to_centimeters(&self) -> Centimeters {
        let Inches(inches) = *self; // * 解引用 self，获取内部值
        Centimeters(inches as f64 * 2.54)
        // Centimeters(self.0 as f64 * 2.54) // 直接访问元组结构
    }
}
```
