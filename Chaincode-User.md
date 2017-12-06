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

| index | (name) | type                  | desc                         |
| ----- | ------ | --------------------- | ---------------------------- |
| 0     | method | "findUsersByHostname" | メソッド名                   |
| 1     | host   | FQDN                  | 認証サーバーのドメイン       |
| 2     | limit  |                       |                              |
| 3     | offset |                       |                              |

### Response

User[]

***

## findUsersByUsername

### Args

| index | (name) | type                  | desc                         |
| ----- | ------ | --------------------- | ---------------------------- |
| 0     | method | "findUsersByUsername" | メソッド名                   |
| 1     | name   | String                | ユーザーの表示名             |
| 2     | limit  |                       |                              |
| 3     | offset |                       |                              |

### Response

User[]

***

## createUser

指定したパラメータをもとに、ユーザー情報を登録する。

### Args

| index | (name) | type         | desc                         |
| ----- | ------ | ------------ | ---------------------------- |
| 0     | method | "createUser" | メソッド名                   |
| 1     | id     | User.ID      | 同一ドメイン内で一意な文字列 |
| 2     | host   | FQDN         | 認証サーバーのドメイン       |
| 3     | name   | String       | 50文字までの任意のユーザー名 |

***

## updateUser

指定されたパラメータをもとに、ユーザー情報を更新する。
（名前の変更のみ実装）

### Args

| index | (name)  | type         | desc                         |
| ----- | ------- | ------------ | ---------------------------- |
| 0     | method  | "updateUser" | メソッド名                   |
| 1     | locator | User.Locator | 更新する対象のユーザー名     |
| 2     | name    | String       | 更新後のユーザー名           |

***

## deleteUser

指定されたパラメータをもとに、ユーザーを無効化する。

### Args

| index | (name)  | type         | desc                         |
| ----- | ------- | ------------ | ---------------------------- |
| 0     | method  | "deleteUser" | メソッド名                   |
| 1     | locator | User.Locator | 削除する対象のユーザー       |
