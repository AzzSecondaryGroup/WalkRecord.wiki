SQL文をAndoridStudioでのエラー対応のため、修正いたしました。
(coordinateテーブル)

--座標テーブル作成
CREATE TABLE coordinate
(
ID INTEGER ,										--ID (履歴IDと紐づく)：INTEGER(符号付整数)型　(履歴テーブルのIDを挿入)、not null
number_of_history INTEGER PRIMARY KEY AUTOINCREMENT,	--履歴番号(履歴の順番を管理)：INTEGER(符号付整数)型 、autoincrement 、not null「XXXXXX」で格納
coordinate_x REAL NOT NULL ,						--X座標 REAL(浮動小数点型)、not null、「XX.XXXXXX」で格納(小数点6桁)
coordinate_y REAL NOT NULL							--Y座標 REAL(浮動小数点型)、not null、「XX.XXXXXX」で格納(小数点6桁)
);
