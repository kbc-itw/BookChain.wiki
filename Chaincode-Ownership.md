## getOwnership

指定された情報で単一の所有情報を取得します。

### Args

| index | (name) | type                                                | desc       |
| ----- | ------ | --------------------------------------------------- | ---------- |
| 0     | method | `"getOwnership"`                                    | メソッド名 |
| 1     | owner  | [User.Locator](Data-Model#user-content-userlocator) |            |
| 2     | isbn   | [ISBN13](Data-Model#user-content-isbn13)            |            |

### Response

[Ownership](Data-Model#user-content-ownership)

***

## getOwnershipList

指定された条件に合致する所有情報のリストを取得します。

### Args 

| index | (name) | type                                                               | desc       |
| ----- | ------ | ------------------------------------------------------------------ | ---------- |
| 0     | method | `"getOwnershipList"`                                               | メソッド名 |
| 1     | owner  | [User.Locator](Data-Model#user-content-userlocator) or EmptyString |            |
| 2     | isbn   | [ISBN13](Data-Model#user-content-isbn13) or EmptyString            |            |
| 3     | limit  | IntegerString or EmptyString                                       |            |
| 4     | offset | IntegerString of EmptyString                                       |            |

### Response

Array of [Ownership](Data-Model#user-content-ownership)

***

## createOwnership

指定された条件で、新規に所有情報を登録します。

### Args

| index | (name) | type                                                | desc       |
| ----- | ------ | --------------------------------------------------- | ---------- |
| 0     | method | `"createOwnership"`                                 | メソッド名 |
| 1     | owner  | [User.Locator](Data-Model#user-content-userlocator) |            |
| 2     | isbn   | [ISBN13](Data-Model#user-content-isbn13)            |            |

***

## updateOwnership

not support

***

## deleteOwnership

指定された条件に合致する所有情報を削除します。

### Args

| index | (name) | type                                                | desc       |
| ----- | ------ | --------------------------------------------------- | ---------- |
| 0     | method | `"deleteOwnership"`                                 | メソッド名 |
| 1     | owner  | [User.Locator](Data-Model#user-content-userlocator) |            |
| 2     | isbn   | [ISBN13](Data-Model#user-content-isbn13)            |            |
