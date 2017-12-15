## getOwnership

指定された情報で単一の所有情報を取得します。

### Args

| index | (name) | type                                                | desc       |
| ----- | ------ | --------------------------------------------------- | ---------- |
| 0     | owner  | [User.Locator](Data-Model#user-content-userlocator) |            |
| 1     | isbn   | [ISBN13](Data-Model#user-content-isbn13)            |            |

### Response

[Ownership](Data-Model#user-content-ownership)

### Error

指定された条件に一致するStateが存在しなかったとき、エラーを返します。

***

## getOwnershipList

指定された条件に合致する所有情報のリストを取得します。

### Args 

| index | (name) | type                                                               | desc       |
| ----- | ------ | ------------------------------------------------------------------ | ---------- |
| 0     | owner  | [User.Locator](Data-Model#user-content-userlocator) or EmptyString |            |
| 1     | isbn   | [ISBN13](Data-Model#user-content-isbn13) or EmptyString            |            |
| 2     | limit  | IntegerString or EmptyString                                       |            |
| 3     | offset | IntegerString of EmptyString                                       |            |

### Response

Array of [Ownership](Data-Model#user-content-ownership)

***

## createOwnership

指定された条件で、新規に所有情報を登録します。

### Args

| index | (name)    | type                                                       | desc       |
| ----- | --------- | ---------------------------------------------------------- | ---------- |
| 0     | owner     | [User.Locator](Data-Model#user-content-userlocator)        |            |
| 1     | isbn      | [ISBN13](Data-Model#user-content-isbn13)                   |            |
| 2     | createdAt | [ISO8601DateTime](Data-Model#user-content-iso8601datetime) |            |

### Error

指定された条件に一致するStateが既に存在していたとき、エラーを返却します。

***

## updateOwnership

not support

***

## deleteOwnership

指定された条件に合致する所有情報を削除します。

### Args

| index | (name) | type                                                | desc       |
| ----- | ------ | --------------------------------------------------- | ---------- |
| 0     | owner  | [User.Locator](Data-Model#user-content-userlocator) |            |
| 1     | isbn   | [ISBN13](Data-Model#user-content-isbn13)            |            |

### Error

指定された条件に一致するStateが存在しなかったとき、エラーを返します。
