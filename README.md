#データベース設計
##users テーブル
|カラム名|	型	|制約|
|--------|-----|----|
|email	|string	|NOT NULL, ユニーク制約|
|encrypted_password	|string	|NOT NULL|
|name|	string	|NOT NULL|
|profile	|text|	NOT NULL|
|occupation	||NOT NULL|
|position|	text	|NOT NULL|
アソシエーション
-has_many :prototypes
-has_many :comments

###prototypes テーブル
|カラム名	|型	|制約|
|--------|---|----|
|title	|string	|NOT NULL|
|catch_copy	|text|	NOT NULL|
|concept	|text|	NOT NULL|
|user	|references|	NOT NULL, 外部キー|
※ image は ActiveStorage で実装するため、このテーブルには含まれません。
アソシエーション
-belongs_to :user
-has_many :comments

####comments テーブル
|カラム名	|型	|制約|
|--------|---|----|
|content|	text|	NOT NULL|
|prototype|	references|	NOT NULL, 外部キー|
|user|	references|	NOT NULL, 外部キー|
アソシエーション
-belongs_to :user
-belongs_to :prototype