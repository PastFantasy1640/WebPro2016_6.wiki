# 概要
usersテーブルを直に触らずとも大丈夫なようにするクラスです。

# publicメソッド
## Userコンストラクタ
引数:(final String id, final int university_id, final int sex, final String password_str, final String mail, final String twitter, final String facebook, final int icon_id)

新規登録や、ユーザー変更に使用したりするものです。idに、既存のものを入れたとしても、データーベースから該当するユーザーを持ってくる関数ではありません。また、こうして作られたUserインスタンスのuuidは必ず-1（User.NEW_USER_UUID）が代入されます。

## boolean isUniqueID()
上記コンストラクタで指定されたidがユニークなものかどうかを判定します。

戻り値true:ユニーク

## boolean isValidPassword()
パスワードが正常かどうかを返します。

戻り値true:正常

## 