# 概要
usersテーブルを直に触らずとも大丈夫なようにするクラスです。

# publicメソッド
## Userコンストラクタ
新規登録や、ユーザー変更に使用したりするものです。idに、既存のものを入れたとしても、データーベースから該当するユーザーを持ってくる関数ではありません。また、こうして作られたUserインスタンスのuuidは必ず-1（User.NEW_USER_UUID）が代入されます。

### 引数
(final String id, final int university_id, final int sex, final String password_str, final String mail, final String twitter, final String facebook, final int icon_id)

## boolean isUniqueID()
上記コンストラクタで指定されたidがユニークなものかどうかを判定します。

### 戻り値true:ユニーク

## boolean isValidPassword()
パスワードが正常かどうかを返します。

### 戻り値
true:正常

## boolean isValidParameter()
その他パラメータが正常かどうかを返します。また、uuidに関しては-1（User.NEW_USER_UUID）でないとfalseが返されます。あくまで、新しいユーザーとしてや、編集後の情報としてのエラーチェックです。

### 戻り値
true:正常

## User insertNewUser
新しいユーザーとしてデータベースへ登録します。内部的に、上記3つの関数によりエラーチェックが行われた後、新しく登録されます。また、データベース関係の例外を投げるため、サーブレットを使ってる方々はcatchしてあげてください。また、正常に登録が出来れば、自動的にログイン処理されますので、`getLoginUser`関数で取得できるようになります。

### 例外
SQLException, ClassNotFoundException

### 戻り値
nullのときは登録に失敗しています。nullで無いときは、登録後の正式なデータ（uuidが実際の数字のもの）が返ります。

##