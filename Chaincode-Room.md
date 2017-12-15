## createRoom

部屋情報を作成します。

### Args

| index | (name)    | type                                                         | description                  |
| ----- | --------- | ------------------------------------------------------------ | ---------------------------- |
| 0     | id        | [UUID](Data-Model#user-content-uuid)                         | 適当に生成して指定してね     |
| 1     | purpose   | [Room.Purpose](Data-Model#user-content-roompurpose)          | 部屋の用途                   |
| 2     | inviter   | [User.Locator](Data-Model#user-content-userlocator)          | 作成を要求したユーザー       |
| 3     | host      | [FQDN](Data-Model#user-content-fqdn)                         | 作成を依頼されたインスタンス |
| 4     | createdAt | [ISO8601DateTime](Data-Model#user-content-iso8601datetime)   | 作成依頼を出した日付         |

### Returns

[Room](Data-Model#user-content-room)

***

## guestJoinedRoom

部屋に被招待者情報を付加します。

### Args

| index | (name) | type                                                | description      |
| ----- | ------ | --------------------------------------------------- | ---------------- |
| 0     | roomId | [UUID](Data-Model#user-content-uuid)                | 対象の部屋のID   |
| 1     | guest  | [User.Locator](Data-Model#user-content-userlocator) | 加入したユーザー |

### Returns

[Room](Data-Model#user-content-room)

更新後の部屋の情報を返却します。

***

## closeRoom

部屋を閉じます。

### Args

| index | (name)   | type                                                       | description      |
| ----- | -------- | ---------------------------------------------------------- | ---------------- |
| 0     | id       | [UUID](Data-Model#user-content-uuid)                       | 対象の部屋のID   |
| 1     | closedAt | [ISO8601DateTime](Data-Model#user-content-iso8601datetime) | 部屋を閉じた日時 |

### Returns

[Room](Data-Model#user-content-room)

更新後の部屋の情報を返却します。
