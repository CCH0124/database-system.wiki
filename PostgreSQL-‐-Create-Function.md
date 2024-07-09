`create function` 允許客製化自己的函示。下面是是一個 `create function` 模板

```sql
create [or replace] function function_name(param_list)
   returns return_type 
   language plpgsql
  as
$$
declare 
   -- variable declaration
begin
   -- logic
end;
$$;
```

1. 在 `create function` 關鍵字之後指定函數的名稱。若要取代現有功能，使用 `or replace` 選項
2. 在函數名稱(function_name)後面列出用括號括起來的參數(param_list)。函數可以有零個或多個參數。
3. 在 `returns` 關鍵字之後定義傳回值的資料類型
4. 使用語言 `plpgsql` 來定義函數的程式語言。請注意，PostgreSQL 支援多種語言，包括 `plpgsql`。
5. 在  dollar-quoted 的字串($$)常數中放置一個區塊來定義函數體。

>若要從函數傳回一行或多行，可以使用 `returns setof` 選項。
>若要定義傳回表格的函數，可以使用 [returns table](https://www.postgresqltutorial.com/postgresql-plpgsql/plpgsql-function-returns-a-table/)

## Block Structure

```sql
[ <<label>> ]
[ declare
    declarations ]
begin
    statements;
	...
end [ label ];
```

每個 block 會有
- Declaration
- Body

`Declaration` 是可選的，而 `Body` 是必需的。

block 可以具有位於區塊的開頭和結尾的可選 `label`。區塊以 `end` 關鍵字後的分號 (;) 結尾。

[postgresqltutorial | block-structure](https://www.postgresqltutorial.com/postgresql-plpgsql/plpgsql-block-structure/)