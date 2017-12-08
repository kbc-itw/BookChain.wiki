## createRoom

部屋情報を作成します。

### Args

| index | (name)  | type                                                | description                  |
| ----- | ------- | --------------------------------------------------- | ---------------------------- |
| 0     | method  | `"createRoom"`                                      | メソッド名                   |
| 1     | purpose | [Room.Purpose](Data-Model#user-content-roompurpose) | 部屋の用途                   |
| 2     | inviter | [User.Locator](Data-Model#user-content-userlocator) | 作成を要求したユーザー       |
| 3     | host    | [FQDN](Data-Model#user-content-fqdn)                | 作成を依頼されたインスタンス |

***

## guestJoinedTheRoom

部屋に被招待者情報を付加します。

### Args

| index | (name) | type                                                | description      |
| ----- | ------ | --------------------------------------------------- | ---------------- |
| 0     | method | `"guestJoinedTheRoom"`                              | メソッド名       |
| 1     | roomId | [UUID](Data-Model#user-content-uuid)                | 対象の部屋のID   |
| 2     | guest  | [User.Locator](Data-Model#user-content-userlocator) | 加入したユーザー |

***

## closeRoom

部屋を閉じます。

### Args

| index | (name) | type                                 | description    |
| ----- | ------ | ------------------------------------ | -------------- |
| 0     | method | `"closeRoom"`                        | メソッド名     |
| 1     | id     | [UUID](Data-Model#user-content-uuid) | 対象の部屋のID |
