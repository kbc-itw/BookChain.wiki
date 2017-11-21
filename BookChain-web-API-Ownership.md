ユーザーが所有している書籍に関する情報です。

## Ownership Schema

| name      | type         | desc    |
| --------- | ------------ | ------- |
| owner     | User.Locator | id@host |
| isbn      | ISBN13       |         |
| createdAt | ISO8601      |         |
| deletedAt | ISO8601?     |         |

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

ユーザーの検索を行い、条件に一致した所有情報のリストを返却する。

### Arguments

| name   | type          | default | description             |
| ------ | ------------- | ------- | ----------------------- |
| owner  | User.Locator? | -       |                         |
| isbn   | ISBN13?       | -       |                         |
| limit  | Int?          | -       | 取得最大件数            |
| offset | Int?          | -       | 何件目から取得するか    |

### Definition

`GET /ownership`

### Example Request

`$ curl http://domain/ownership`

***

## Create Ownership

not support

***

## Update Ownership

not support

***

## Retrieve Ownership

URL内で指定されたIDのユーザーを返却する。

### Arguments

| name | type    | method      |
| ---- | ------- | ------------|
| id   | User.ID | PathParam   |

### Definition

`GET /users/{id}`

### Example Request

`$ curl http://domain/users/{id}`

***

## Delete Ownership

not support
