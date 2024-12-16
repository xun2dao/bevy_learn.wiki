# Command
Command 可以用来改变world中的结构。Command有多个版本：单行、并行。
Command的内部有两个成员引用：Queue和entities。
```rust
pub struct Command<'w, 's> {
queues: &'s InternalQueue,
entities: &'w Entity
}
```