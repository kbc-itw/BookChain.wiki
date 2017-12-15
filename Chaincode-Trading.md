## getTrading

指定されたID値を持つ取引情報を取得します。

### Args

| index | (name) | type                                 | desc         |
| ----- | ------ | ------------------------------------ | ------------ |
| 0     | id     | [UUID](Data-Model#user-content-uuid) | 取引情報のID |

### Returns

[Trading](Data-Model#user-content-trading) or empty

***

## getTradingsList

指定された条件に合致する取引情報のリストを取得します。

### Args 

| index | (name)     | type                                                               | desc             |
| ----- | ---------- | ------------------------------------------------------------------ | ---------------- |
| 0     | owner      | [User.Locator](Data-Model#user-content-userlocator) or EmptyString | 本の所有者       |
| 1     | borrower   | [User.Locator](Data-Model#user-content-userlocator) or EmptyString | 本を借りる人     |
| 2     | isbn       | [ISBN13](Data-Model#user-content-isbn13) or EmptyString            | 貸出対象の本     |
| 3     | isReturned | `^true$\|^false$` or EmptyString                                   | 返却済みかどうか |
| 4     | limit      | IntegerString or EmptyString                                       |                  |
| 5     | offset     | IntegerString of EmptyString                                       |                  |

***

## createTrading

貸出情報を登録します。

### Args

| index | (name)   | type                                                       | desc       |
| ----- | -------- | ---------------------------------------------------------- | ---------- |
| 0     | id       | [UUID](Data-Model#user-content-uuid)                       |            |
| 1     | owner    | [User.Locator](Data-Model#user-content-userlocator)        |            |
| 2     | borrower | [User.Locator](Data-Model#user-content-userlocator)        |            |
| 3     | isbn     | [ISBN13](Data-Model#user-content-isbn13)                   |            |
| 4     | lendAt   | [ISO8601DateTime](Data-Model#user-content-iso8601datetime) |            |

***

## markTradingReturned

指定した貸出情報を返却済みとして更新します。

### Args

| index | (name)     | type                                                       | desc |
| ----- | ---------- | ---------------------------------------------------------- | ---- |
| 0     | id         | [UUID](Data-Model#user-content-uuid)                       |      |
| 1     | returnedAt | [ISO8601DateTime](Data-Model#user-content-iso8601datetime) |      |

***

## cancelTrading

**TODO** どうしよ

### Args

| index | (name) | type                                 | desc |
| ----- | ------ | ------------------------------------ | ---- |
| 0     | id     | [UUID](Data-Model#user-content-uuid) |      |
