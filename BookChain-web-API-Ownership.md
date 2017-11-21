ユーザーが所有している書籍に関する情報です。

## Ownership Schema

| name      | type         | desc                               |
| --------- | ------------ | ---------------------------------- |
| owner     | User.Locator | 所有者                             |
| isbn      | ISBN13       | 登録されている本のISBNコード       |
| createdAt | ISO8601      | 登録日時                           |
| deletedAt | ISO8601?     | 削除日時（削除されている場合のみ） |

### JSON Sample

```json
{
    "owner": "huruikagi@kbc-itw.net",
    "isbn": "9784873114675",
    "createdAt": "2017-11-21T04:37:11.247Z"
}
```

***

## List Ownership

条件に一致した所有情報のリストを返却する。

### Arguments

| name   | type          | default     | description          |
| ------ | ------------- | ----------- | -------------------- |
| owner  | User.Locator? | `undefined` | 所有者で絞り込む     |
| isbn   | ISBN13?       | `undefined` | 書籍で絞り込む       |
| limit  | Int?          | `undefined` | 取得最大件数         |
| offset | Int?          | `undefined` | 何件目から取得するか |

### Definition

`GET /ownership`

### Example Request

`$ curl http://domain/ownership`

***

## Create Ownership

新規に所有書籍を登録する。

### Arguments

| name  | type         | default | description |
| ----- | ------------ | ------- | ----------- |
| owner | User.Locator | -       |             |
| isbn  | ISBN13       | -       |             |

### Definition

`POST /ownership`

***

## Update Ownership

not support

***

## Retrieve Ownership

not support

***

## Delete Ownership

登録されている所有書籍を削除する。
内部的には `deletedAt` が挿入されるだけ。

### Arguments

| name  | type         | default | description |
| ----- | ------------ | ------- | ----------- |
| owner | User.Locator | -       |             |
| isbn  | ISBN13       | -       |             |

### Definition

`DELETE /ownership`
