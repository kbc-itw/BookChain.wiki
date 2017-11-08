## Schema

| name        | type   | desc   |
| ----------- | ------ | ------ |
| userId      | Int    | id     |
| displeyName | String | 表示名 |

---

## List Users

条件に一致するユーザーのリストを返却する。

### Arguments

| name        | type    | default | description             |
| ----------- | ------- | ------- | ----------------------- |
| displayName | String? | -       | 表示名で検索（完全一致）|
| limit       | Int?    | -       | 取得最大件数            |
| offset      | Int?    | -       | 何件目から取得するか    |

### Definition

`GET /users`

### Example Request

`$ curl http://domain/users`

---

## Create a User

not support

---

## Update a User

not support

---

## Retrieve a User

URL内で指定されたIDのユーザーを返却する。

### Arguments

特定のパラメタを必要としない。

### Definition

`GET /users/{userId}`

### Example Request

`$ curl http://domain/users/{userId}`

---

## Delete a User

not support
