取引の際に使うWebSocketに関するやつ。

## Room Schema

[データモデル設計：Room](Data-Model#user-content-room)

***

## Create a Room

取引をするためのWebSocket接続の作成を依頼します。

### Arguments

| name    | type                                                | default | description |
| ------- | --------------------------------------------------- | ------- | ----------- |
| purpose | [Room.Purpose](Data-Model#user-content-roompurpose) | -       |             |
| inviter | [User.Locator](Data-Model#user-content-userlocator) | -       |             |

### Response

作成した部屋に接続するために必要な情報を返却します。

#### Sample JSON

```json
{
    "room": {
        "host": "kbc-itw.net",
        "id": "6397a19a-bc25-4d73-9dad-98187c1eb698",
        "purpose": "rental",
        "inviter": "huruikagi@example.com",
        "createdAt": "2017-11-22T07:16:55.316Z",
    },
    "inviteToken": "JUGt2HUkqFTUfkyuC0MfmSN9BCdZPKDTSdOY"
}
```

***

## Access Web Socket

WebSocketに接続して取引を行う。

### Definition

`ws://domain/rooms/connect`

![room-state](http://www.plantuml.com/plantuml/png/ZPJDIiD04CVlWRp37bKetdEGleTu41fGw0VKY7Xh4Y8DyQENLcahQarBKHeeehGQxSDiDqbFVGKtEodTf0jwIR8xl_z_PZEJv4-qmwfsMYgYQgLIoj6LfigIB6d7Mb55vAP5_ERIhsFZ7Pi-DXlnbJuRBZRjfM_7wFxE0ShbzX2n-iHpoO-5zIS5BSmX6JlpxsvGRyXIEbQee5q4eMYW1sCZgbd1TJ_yQ0CHk_8APXyu7RfIn3fPMeMPDzGTTYQ1xMID0GHB5b84ECMI6ET7BYpYJQFXY7Yy7mF1pvv5BrTGcY8GKJX5g6MjUixiBuFM5EiJh7kyAknzKZghIYe2YOCDEwC2cYkGKmlAX9KOTBlHq5VGsP5Qtbfbz03RfdmINX-3AuB5X8t4nWYRpzXymyONDbyLkZ5Z0_M8ZHus1jYifxeau5CRgHRy0ywUyc_91h4wCIIcKmYzot2BMZjyw6_8MLBwqR1NpbwJk0o84NSSD6ypB1qCDavm5tTWFhidexjO29Gu2L3h91oRb9XNomNwV_W5 "room-state")

### Inviter

#### 1. 接続

エンドポイント `ws://domain/rooms/connect/` に WebSocketを通して接続を行う。
接続時に以下のパラメタを設定する。

| name    | type                                                | description      |
| ------- | --------------------------------------------------- | ---------------- |
| id      | [UUID](Data-Model#user-content-uuid)                | 接続先の部屋のID |
| locator | [User.Locator](Data-Model#user-content-userlocator) | 自身を示す文字列 |
| role    | [Room.Role](Data-Model#user-content-roomrole)       |                  |

#### 2. ゲスト情報の受け取り

socketを通じてゲストの情報が送信されてくるのを待ち、情報を受け取る。

```json
{
    "action": "USER_JOINED",
    "data": "taro@kbc-itw.net"
}
```

#### 3. 取引（提案）情報の受け取り

socketを通じて取引情報（未確定）が送信されてくるのを待ち、情報を受け取る。

```json
{
    "action": "PROPOSAL",
    "data": {
        "owner": "huruikagi@kbc-itw.net",
        "borrower": "taro@stu.kawahara.ac.jp",
        "isbn": "9784873114675"
    }
}
```

#### 4. 承認メッセージの送信

socketを通して承認か非承認かのメッセージを送信する。

```json
{
    "action": "APPROVE_PROPOSAL"
}
```

#### 5. 取引（確定）情報の受け取り

socketを通じて取引情報（確定）が送信されてくるのを待ち、情報を受け取る。

```json
{
    "action": "COMMITED",
    "data": {
        "id": "b6e59e77-b989-4b09-a99b-40865035c83d",
        "owner": "huruikagi@kbc-itw.net",
        "borrower": "taro@stu.kawahara.ac.jp",
        "isbn": "9784873114675",
        "lendAt": "2017-11-21T03:30:29.024Z",
    }
}
```

### Guest

#### 1. 接続

エンドポイント `ws://domain/rooms/connect/` に接続

接続時に以下のパラメタを設定する。

| name          | type                                                        | description      |
| ------------- | ----------------------------------------------------------- | ---------------- |
| id            | [UUID](Data-Model#user-content-uuid)                        | 接続先の部屋のID |
| locator       | [User.Locator](Data-Model#user-content-userlocator)         | 自身を示す文字列 |
| role          | [Room.Role](Data-Model#user-content-roomrole)               |                  |
| inviteToken   | [Room.InviteToken](Data-Model#user-content-roominvitetoken) |                  |

#### 2. 部屋情報の受け取り

socketを通じて部屋情報・招待した人の情報が送信されてくるのを待ち、受け取る。

```json
{
    "action": "ENTRY_PERMITTED",
    "data": {
        "host": "kbc-itw.net",
        "id": "6397a19a-bc25-4d73-9dad-98187c1eb698",
        "purpose": "rental",
        "inviter": "huruikagi@example.com",
        "guest": "taro@kbc-itw.net",
        "createdAt": "2017-11-22T07:16:55.316Z",
    }
}
```

#### 3. 取引提案作成要求

```json
{
    "action": "REQUEST_PROPOSAL",
    "data": "9784774183671"
}
```

#### 4. 取引（提案）情報の受け取り

```json
{
    "action": "PROPOSAL",
    "data": {
        "owner": "huruikagi@kbc-itw.net",
        "borrower": "taro@stu.kawahara.ac.jp",
        "isbn": "9784873114675"
    }
}
```

#### 5. 承認メッセージの送信

```json
{
    "action": "APPROVE_PROPOSAL"
}
```

#### 6. 取引（確定）情報の受け取り

```json
{
    "action": "COMMITED",
    "data": {
        "id": "b6e59e77-b989-4b09-a99b-40865035c83d",
        "owner": "huruikagi@kbc-itw.net",
        "borrower": "taro@stu.kawahara.ac.jp",
        "isbn": "9784873114675",
        "lendAt": "2017-11-21T03:30:29.024Z",
    }
}
```

### 取引中のキャンセル

#### クライアントからのキャンセル要求

サーバー側の状態が、『確定』以外のときに、
任意のタイミングで、それぞれのクライアントが送信できます。

```json
{
    "action": "CANCEL_REQUEST"
}
```

#### サーバーからのキャンセル通知

```json
{
    "action": "TRANSACTION_CANCELED",
    "data": "（なんか理由を表す文字列）"
}
```

+ `"INVITER_SEND_CANCEL_REQUEST"`
+ `"GUEST_SEND_CANCEL_REQUEST"`
+ `"INVITER_DISCONNECTED"`
+ `"GUIEST_DISCONNECTED"`
+ `"ROOM_TIMEOUT"`
+ `"SERVER_INTERNAL_ERROR_OCCURRED"`

このメッセージを送信したのち、該当Room内で生存しているWebSocket接続はすべて切断されます。
また該当の、Roomリソースに `closedAt` プロパティが付加されます。

### 不正なメッセージがクライアントから送信されたとき

+ actionに必要なパラメタが足りない
+ actionの送信順序が期待されるものではない
+ action内で指定されているパラメタの形式が不正である
+ データの整合性がとれない
  + （貸出時）貸す人が、該当の本の所有情報を登録していない
  + （返却時）該当の（所有者・借りる人・書籍）組み合わせの、貸出中の情報が存在しない

などの状況が該当します。

その action を送信したクライアントのみに対して、サーバーは以下のようなメッセージを返信します。

```json
{
    "action": "INVALID_ACTION",
    "data": {
        "youSend": { "action": "REQUEST_PROPOSAL", "data": "9784774183671" },
        "message": "expect APPROVE_PROPOSAL or CANCEL_REQUEST"
    }
}
```

このメッセージを受け取ったクライアントがメッセージの送信をリトライするか、取引をキャンセルするかは、クライアントの実装に委ねられます。キャンセルする場合は、このメッセージを受け取った後にサーバーに CANCEL_REQUEST を送信してください。
