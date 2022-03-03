# 実行計画の確認

そのSQLが内部的にどのように処理されるかを確認する。
パフォーマンス改善などに利用する。

## oracle

### 実行計画の取得

```
-- 実行計画の解析
EXPLAIN PLAN FOR -- 対象SQL;

-- 実行計画の取得
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY);
```

### 実行計画の見方

サンプル↓
```
PLAN_TABLE_OUTPUT
Plan hash value: 3238694869
 
-----------------------------------------------------------------------------------------------------
| Id  | Operation                     | Name                | Rows  | Bytes | Cost (%CPU)| Time     |
-----------------------------------------------------------------------------------------------------
|   0 | UPDATE STATEMENT              |                     |    20 |   380 |   164  (25)| 00:00:01 |
|   1 |  UPDATE                       | C_TBECTHANKYOUPOINT |       |       |            |          |
|   2 |   TABLE ACCESS FULL           | C_TBECTHANKYOUPOINT |    20 |   380 |     4   (0)| 00:00:01 |
|   3 |   NESTED LOOPS                |                     |     1 |    39 |     3   (0)| 00:00:01 |
|   4 |    TABLE ACCESS BY INDEX ROWID| C_TBECKESAI         |     1 |    14 |     2   (0)| 00:00:01 |
|*  5 |     INDEX UNIQUE SCAN         | C_TBECKESAI_KEY     |     1 |       |     1   (0)| 00:00:01 |
|   6 |    TABLE ACCESS BY INDEX ROWID| TBECORDER           |     1 |    25 |     1   (0)| 00:00:01 |
|*  7 |     INDEX UNIQUE SCAN         | TBECORDER_KEY       |     1 |       |     0   (0)| 00:00:01 |
-----------------------------------------------------------------------------------------------------
 
Predicate Information (identified by operation id):
---------------------------------------------------
 
   5 - access("K"."C_DIKESAIID"=:B1)
   7 - access("O"."DIORDERID"="K"."DIORDERID")
```

- `Operation`が木構造になっていて、子から順に実行される。
1. `2|TABLE ACCESS FULL`：テーブルのフルスキャン
1. `5|INDEX UNIQUE SCAN`：一意なインデックスによるスキャン
1. `4|TABLE ACCESS BY INDEX ROWID`：5によるスキャンでのレコードアクセス
1. `7|INDEX UNIQUE SCAN`：一意なインデックスによるスキャン
1. `6|TABLE ACCESS BY INDEX ROWID`：7によるスキャンでのレコードアクセス
1. `1|UPDATE`：UPDATE

- `Rows`で、実際にFetchされるレコード数がわかる。
