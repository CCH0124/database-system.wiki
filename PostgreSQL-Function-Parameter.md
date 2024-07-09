PL/pgSQL 支援三種參數模式：`in`、`out`、`inout`。如果沒有明確指定參數，則預設參數採用 `in` 模式。


| IN | OUT | INOUT |
| -- | -- | -- |
|The default (預設)| Explicitly specified(明確指定) | Explicitly specified(明確指定)|
|Pass a value to function | Return a value from a function | Pass a value to a function and return an updated value.|
|in parameters act like constants | out parameters act like uninitialized variables | inout parameters act like initialized variables|
|Cannot be assigned a value | Must assign a value | Should be assigned a value|




