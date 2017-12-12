# Chaincode Trading

## getTrading

指定されたID値を持つ取引情報を取得します。

### Args

| index | (name) | type                                 | desc         |
| ----- | ------ | ------------------------------------ | ------------ |
| 0     | method | `"getTrading"`                       | メソッド名   |
| 1     | id     | [UUID](Data-Model#user-content-uuid) | 取引情報のID |

### Returns

[Trading](Data-Model#user-content-trading) or empty

***

## getTradingsList

指定された条件に合致する取引情報のリストを取得します。

### Args 

| index | (name)     | type                                                               | desc             |
| ----- | ---------- | ------------------------------------------------------------------ | ---------------- |
| 0     | method     | `"getTradingsList"`                                                | メソッド名       |
| 1     | owner      | [User.Locator](Data-Model#user-content-userlocator) or EmptyString | 本の所有者       |
| 2     | borrower   | [User.Locator](Data-Model#user-content-userlocator) or EmptyString | 本を借りる人     |
| 3     | isbn       | [ISBN13](Data-Model#user-content-isbn13) or EmptyString            | 貸出対象の本     |
| 4     | isReturned | `^true$\|^false$` or EmptyString                                   | 返却済みかどうか |
| 5     | limit      | IntegerString or EmptyString                                       |                  |
| 6     | offset     | IntegerString of EmptyString                                       |                  |

***

## createTrading

貸出情報を登録します。
成功時、 `id` および `lendAt` Chaincode内で自動生成されます。

### Args

| index | (name)   | type                                                | desc       |
| ----- | -------- | --------------------------------------------------- | ---------- |
| 0     | method   | `"createTrading"`                                   | メソッド名 |
| 1     | owner    | [User.Locator](Data-Model#user-content-userlocator) |            |
| 2     | borrower | [User.Locator](Data-Model#user-content-userlocator) |            |
| 2     | isbn     | [ISBN13](Data-Model#user-content-isbn13)            |            |

***

## markTradingReturned

指定した貸出情報を返却済みとして更新します。
成功時、 `returnedAt` がChaincode内で自動生成され付与されます。

### Args

| index | (name) | type                                 | desc |
| ----- | ------ | ------------------------------------ | ---- |
| 0     | method | `"markTradingReturned"`              |      |
| 1     | id     | [UUID](Data-Model#user-content-uuid) |      |

***

## cancelTrading

**TODO** どうしよ

### Args

| index | (name) | type                                 | desc |
| ----- | ------ | ------------------------------------ | ---- |
| 0     | method | `"cancelTrading"`                    |      |
| 1     | id     | [UUID](Data-Model#user-content-uuid) |      |
