認証情報を含まない、外部から見えていい感じのユーザー情報です。

## User Schema

| name    | type         | desc                                           |
| ------- | ------------ | ---------------------------------------------- |
| locator | User.Locator | id@host                                        |
| id      | User.ID      | ユーザー名同一ドメイン内で一意な文字列         |
| host    | FQDN         | 該当ユーザーが使用している認証サーバのドメイン |
| name    | String       | 50文字までの任意の文字列                       |

### SubType (String Literal)

| name         | regexp              | sample                  |
| ------------ | ------------------- | ----------------------- |
| User.Locator |                     | `huruikagi@kbc-itw.net` |
| User.ID      | `^[a-zA-Z_]{4,15}$` | `huruikagi`             |

### JSON Sample

```json
{
    "locator": "huruikagi@kbc-itw.net",
    "host": "kbc-itw.net",
    "id": "huruikagi",
    "name": "ふるいかぎ"
}
```

***

## List Users

ユーザーの検索を行い、条件に一致したユーザーのリストを返却する。

### Arguments

| name        | type     | default     | description             |
| ----------- | -------- | ----------- | ----------------------- |
| id          | User.ID? | `undefined` | IDで検索                |
| host        | FQDN  ?  | `undefined` | ドメインで検索          |
| name        | String?  | `undefined` | 表示名で検索（完全一致）|
| limit       | Int?     | `undefined` | 取得最大件数            |
| offset      | Int?     | `undefined` | 何件目から取得するか    |

### Definition

`GET /users`

### Example Request

`$ curl http://domain/users`

***

## Create a User

not support

***

## Update a User

not support

***

## Retrieve a User

URL内で指定されたIDのユーザーを返却する。

### Arguments

| name | type    | method       |
| ---- | ------- | ------------ |
| host | FQDN    | PathVariable |
| id   | User.ID | PathVariable |

### Definition

`GET /users/{host}/{id}`

### Example Request

`$ curl http://domain/users/{host}/{id}`

***

## Delete a User

not support
