# テーブル名
images

# カラム
id : int, auto_increment

url : varchar(64)

# 初期データ
なし

# DB作成コマンド
create table images (id int auto_increment, url varchar(64), index(id));
