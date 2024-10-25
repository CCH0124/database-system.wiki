DBMS 是：管理 Database 的軟體

Database 是：儲存在電腦中的資料的集合

## Storing Data
- 在記憶體中的資料要儲存
- 記憶體中資料
  - 物件
  - 參考物件
- 物件通常是由 class 定義 

## Data Model
- 是一個描述 DBMS 中資料庫結構的框架
- ER model 和 relational model

### Why ER Model ? 
- OOP way
- Entity
    - An Object（Or instance of a class）
    - With attributes
        - Object 裡面的 Field 
- Entity group
    - A Class
    - Must define the ID attribute for each entity
- Relationship between entities
    - Reference（"has a" relationship）
        - 一個 Entity 連向另一個 Entity
    - Could be 1-1, 1-many, and many-many

> R 想像成 OOP 的參照

## Why Relational Model ?
- To realize and ER Model using collocation of tables/relations
    - Simplifies data management and query processing
- Still logic（not how your data stored physically）

> R 想像成是 Table

## Example

![](https://i.imgur.com/CycXBlb.png)

- Relation（Table）
    - Realization of 1) an entity group via table; or 2)  a relationsship
    - Fields/attributes as columns
    - Records/tuples as rows

1 個 departements 對應多個 students；students 和 sections 是多對多，但其用一個 enroll 中介進行，因此是間接的。

- Primary Key
    - Realization of ID via a group of fields（s-id、d-id等）
- Foreign Key
    - Realization of relationship
    - A record can point to the primary key of the other record
    - Only 1-1 and 1-many
    - *Intermediate relation is needed for many-many*

## Schema
- A **schema** is the structure of a particular database
- The schema of a relation/table is its fields and field types

## Queries
- Data Definition Language(DDL) on schema
    - CREATE TABLE
    - ALTER TABLE
    - DROP TABLE
- Data Manipulation Language（DML）on records
    - INSERT INTO
    - SELECT FROM
    - UPDATE SET
    - DELETE FROM

```sql
CREATE TABLE links (
  id SERIAL PRIMARY KEY,
  url VARCHAR(255) NOT NULL,
  name VARCHAR(255) NOT NULL,
  description VARCHAR (255),
  last_update DATE
);
```

```sql
INSERT INTO links (url, name)
VALUES('https://neon.tech/postgresql','PostgreSQL Tutorial');
```

## How Is a Query Answered ?
```sql=
SELECT b.blog_id
FROM blog_pages b, users u
WHERE b.author_id = u.user_id
AND u.name = 'Steven Sinofsky'
AND b.careated >= 2011/1/1;
```

`FROM` 如下圖實現，綠色部分是 b 和 u 的 `product` 結果 `FROM blog_pages b, users u`
![](https://i.imgur.com/ePmZdhW.png)

`WHERE` 如下圖
![](https://i.imgur.com/XbX2kvs.png)

`SELECT` 如下圖
![](https://i.imgur.com/RoNshL6.png)

上述範例流程可以說是 Query Algebra

![](https://i.imgur.com/dOyJI5D.png)

- Operators
    - Products
    - select
    - project
    - join
    - etc.
- Operands
    - Table
    - Output of other operators
    - predicates
    - etc.

整體的請求過程可以使用一棵樹來看待，可以稱做 Query Plan。因此相同目標，但不同的樹結構其效果也不同。

## Normalization 正規化
- 透過正規化避免非預期行為
  - 3rd
  - BCNF
- break your one, big table into multiple small, modular tables
  - Reuse tables
  - Avoid bias towards any particular pattern of querying
