取引の際に使うWebSocketに関するやつ。

## Room Schema

| name      | type          | desc |
| --------- | ------------- | ---- |
| id        | Int           |      |
| host      | String        |      |
| purpose   | Room.Purpose  |      |
| inviter   | User.Locator  |      |
| guest     | User.Locator? |      |
| createdAt | ISO8601       |      |
| closedAt  | ISO8601?      |      |

### SubType

| name         | regexp               | sample             |
| ------------ | -------------------- | ------------------ |
| Room.Purpose | `^rental$\|^return$` | rental             |
| Room.Key     |                      | spoihgwp0hgwq93yq2 |

### JSON Sample

```json
{
    "host": "kbc-itw.net",
    "id": 151235,
    "purpose": "rental",
    "inviter": "huruikagi@example.com",
    "guest": "taro@kbc-itw.net",
    "createdAt": "2017-11-22T07:16:55.316Z",
    "closedAt": "2017-11-22T07:17:42.961Z"
}
```

***

## Create a Room

取引をするためのWebSocket接続の作成を依頼します。

### Arguments

| name    | type         | default | description |
| ------- | ------------ | ------- | ----------- |
| purpose | Room.Purpose | -       |             |
| inviter | User.Locator | -       |             |

### Response

作成した接続に必要な情報を

#### Sample JSON

```json
{
    "room": {
        "host": "kbc-itw.net",
        "id": 151235,
        "purpose": "rental",
        "inviter": "huruikagi@example.com",
        "createdAt": "2017-11-22T07:16:55.316Z"
    }
}
```

***

## Access Web Socket

see [Room.Connect](BookChain-web-API-Rooms.Connect)
