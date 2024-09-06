# Rustで使っている自作ライブラリ

最小値
```rust
fn min(vecter: Vec<i32>) -> i32 {
    // O(N)
    let mut result = vecter[0];

    for i in 1..vecter.len() {
        result = result.min(vecter[i])
    }

    return result;
}
```