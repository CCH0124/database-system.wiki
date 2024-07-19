## character types
PostgreSQL 主要提供 character 類型有以下

- CHARACTER(n) or CHAR(n)
- CHARACTER VARYING(n) or VARCHAR(n)
- TEXT

`n` 表示字元數


Character Types | Description
-- | --
CHARACTER VARYING(n), VARCHAR(n) | variable-length with length limit
CHARACTER(n), CHAR(n) | fixed-length, blank padded (最多儲存 n 字元超過會有錯誤)
TEXT, VARCHAR | variable unlimited length（可儲存無限長度的字元）


VARCHAR 不指定 n 則會和 TEXT 有一樣效果

與其他資料庫系統不同的是，在 PostgreSQL 中，三種字元類型之間沒有效能差異。

與 VARCHAR 不同，CHARACTER 或 CHAR 未指定長度說明 (n) 時，等同於 CHARACTER(1) 或 CHAR(1)。

在大多數情況下，應使用 TEXT 或 VARCHAR，並且僅當希望 PostgreSQL 檢查長度時才使用 VARCHAR(n)

