## variable && mutability
```
fn main() {
  let x = 5; // 不可变
  // x = 6;  // compile error, x 是immut
  let x = 6; // 重新定义x
  let mut x = 6; // 重新定义x, 且x是可变的
  x = 9;
}
```
## const
```
const three : u32 = 32;
```

## compound type
- tuple type
```rust
let x = (1, 2); // rust 会进行类型推导, x: (i32, i32)
let tup: (i32, u32, f32) = (-1, 2, 0.2);
println!("tup.0 is {}, tup.1 is s{}, tup.2 is {}", tup.0, tup.1, tup.2);
```

- array type
```rust
let a: [i32; 5] = [1,2,3,4,5];
let a = [1,2,3,4,5];
let a = [3; 5];
println!("a[0] is {}", a[0]);
```
