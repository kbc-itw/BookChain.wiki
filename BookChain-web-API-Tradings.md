貸し借りの記録に関する情報です。

## Trading Schema

| name       | type         | desc                       |
| ---------- | ------------ | -------------------------- |
| id         | UUID         | この取引を一意に識別するID |
| owner      | User.Locator | 本の所有者                 |
| borrower   | User.Locator | 本を借りる人               |
| isbn       | ISBN13       | 対象となる本               |
| lendAt     | ISO8601      | 貸出日時                   |
| returnedAt | ISO8601?     | 返却日時                   |

### JSON Sample

```json
{
    "id": "b6e59e77-b989-4b09-a99b-40865035c83d",
    "owner": "huruikagi@kbc-itw.net",
    "borrower": "taro@stu.kawahara.ac.jp",
    "isbn": "9784873114675",
    "lendAt": "2017-11-21T03:30:29.024Z",
}
```

***

## List Tradings

ユーザーの検索を行い、条件に一致したユーザーのリストを返却する。

### Arguments

| name     | type          | default     | description             |
| -------- | ------------- | ----------- | ----------------------- |
| owner    | User.Locator? | `undefined` |                         |
| borrower | User.Locator? | `undefined` |                         |
| isbn     | ISBN13?       | `undefined` |                         |
|isReturned| Boolean?      | `undefined` |                         |
| limit    | Int?          | `undefined` | 取得最大件数            |
| offset   | Int?          | `undefined` | 何件目から取得するか    |

### Definition

`GET /users`

### Example Request

`$ curl http://domain/trades`

***

## Create a Trading

not support

***

## Update a Trading

not support

***

## Retrieve a Trading

URL内で指定されたIDの取引情報を返却する。

### Arguments

| name | type | default | description |
| ---- | ---- | ------- | ----------- |
| id   | UUID | -       |             |

### Definition

`GET /trades/{id}`

### Example Request

`$ curl http://domain/trades/{id}`

***

## Delete a Trading

[issue #34](https://github.com/kbc-itw/BookChain/issues/34)
