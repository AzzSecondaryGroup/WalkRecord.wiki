 - SQL文
座標テーブル作成
(android studio エラー除去のため、9/8UP分より変更）
```
CREATE TABLE coordinate
(
ID INTEGER ,
number_of_history INTEGER PRIMARY KEY AUTOINCREMENT,
coordinate_x REAL NOT NULL ,
coordinate_y REAL NOT NULL
);
```