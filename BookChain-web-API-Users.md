認証情報を含まない、外部から見えていい感じのユーザー情報です。

## User Schema

[データモデル設計 - User](https://github.com/kbc-itw/BookChain/wiki/Data-Model#user)

***

## List Users

ユーザーの検索を行い、条件に一致したユーザーのリストを返却する。

### Arguments

| name        | type     | default     | description             |
| ----------- | -------- | ----------- | ----------------------- |
| id          | [User.LocalID](https://github.com/kbc-itw/BookChain/wiki/Data-Model#user-content-userlocalid)? | `undefined` | IDで検索                |
| host        | [FQDN](https://github.com/kbc-itw/BookChain/wiki/Data-Model#fqdn)?  | `undefined` | ドメインで検索          |
| name        | [User.DisplayName](https://github.com/kbc-itw/BookChain/wiki/Data-Model#userdisplayname)  | `undefined` | 表示名で検索（完全一致）|
| limit       | Int?     | `undefined` | 取得最大件数            |
| offset      | Int?     | `undefined` | 何件目から取得するか    |

### Definition

`GET /users`

***

## Retrieve a User

URL内で指定されたIDのユーザーを返却する。

### Arguments

| name | type    | method       |
| ---- | ------- | ------------ |
| host | [FQDN](https://github.com/kbc-itw/BookChain/wiki/Data-Model#fqdn)    | PathVariable |
| id   | [User.LocalID](https://github.com/kbc-itw/BookChain/wiki/Data-Model#user-content-userlocalid) | PathVariable |

### Definition

`GET /users/{host}/{id}`

### Example Request

`$ curl http://domain/users/{host}/{id}`
