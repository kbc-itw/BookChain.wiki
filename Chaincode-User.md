## findUserByLocator

### Args 

| index | (name)  | type                                                | desc       |
| ----- | ------- | --------------------------------------------------- | ---------- |
| 0     | method  | "findUserByLocator"                                 | メソッド名 |
| 1     | locator | [User.Locator](Data-Model#user-content-userlocator) |            |

### Response

[User](Data-Model#user-content-user)

***

## findUsersByHostname

### Args

| index | (name) | type                                 | desc                   |
| ----- | ------ | ------------------------------------ | ---------------------- |
| 0     | method | "findUsersByHostname"                | メソッド名             |
| 1     | host   | [FQDN](Data-Model#user-content-fqdn) | 認証サーバーのドメイン |
| 2     | limit  | Integer                              |                        |
| 3     | offset | Integer                              |                        |

### Response

Array of [User](Data-Model#user-content-user)

***

## findUsersByUsername

### Args

| index | (name) | type                                                        | desc             |
| ----- | ------ | ----------------------------------------------------------- | ---------------- |
| 0     | method | "findUsersByUsername"                                       | メソッド名       |
| 1     | name   | [User.DisplayName](Data-Model#user-content-userdisplayname) | ユーザーの表示名 |
| 2     | limit  | Integer                                                     |                  |
| 3     | offset | Integer                                                     |                  |

### Response

Array of [User](Data-Model#user-content-user)

***

## createUser

指定したパラメータをもとに、ユーザー情報を登録する。

### Args

| index | (name) | type                                                    | desc                         |
| ----- | ------ | ------------------------------------------------------- | ---------------------------- |
| 0     | method | "createUser"                                            | メソッド名                   |
| 1     | id     | [User.ID](Data-Model#user-content-userid)               | 同一ドメイン内で一意な文字列 |
| 2     | host   | [FQDN](Data-Model#user-content-fqdn)                    | 認証サーバーのドメイン       |
| 3     | name   | [User.DisplayName](Data-Model#user-content-displayname) | 50文字までの任意のユーザー名 |

***

## updateUser

指定されたパラメータをもとに、ユーザー情報を更新する。
（名前の変更のみ実装）

### Args

| index | (name)  | type                                                        | desc                         |
| ----- | ------- | ----------------------------------------------------------- | ---------------------------- |
| 0     | method  | "updateUser"                                                | メソッド名                   |
| 1     | locator | [User.Locator](Data-Model#user-content-userlocator)         | 更新する対象のユーザー名     |
| 2     | name    | [User.DisplayName](Data-Model#user-content-userdisplayname) | 更新後のユーザー名           |

***

## deleteUser

指定されたパラメータをもとに、ユーザーを無効化する。

### Args

| index | (name)  | type                                                | desc                         |
| ----- | ------- | --------------------------------------------------- | ---------------------------- |
| 0     | method  | "deleteUser"                                        | メソッド名                   |
| 1     | locator | [User.Locator](Data-Model#user-content-userlocator) | 削除する対象のユーザー       |
