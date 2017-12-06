システム内でやりとりされるデータ形式の一覧です。

***

## User

認証情報を含まない、一般に公開されるユーザー情報です。

### Definition

| カラム名    | 型名                                              | 備考                                               |
| ----------- | ------------------------------------------------- | -------------------------------------------------- |
| id          | [User.LocalID](#user-content-userlocalid)         | 同一BookChainインスタンス内で一意となる文字列      |
| host        | [FQDN](#user-content-fqdn)                        | このユーザーが登録しているインスタンス             |
| locator     | [User.Locator](#user-content-userlocator)         | 全システム内でユーザーを一意に識別するための文字列 |
| name        | [User.DisplayName](#user-content-userdisplayname) | ユーザーの表示名                                   |

### Sample

```json
{
    "locator": "huruikagi@kbc-itw.net",
    "host": "kbc-itw.net",
    "id": "huruikagi",
    "name": "ふるいかぎ"
}
```

***

## 認証情報

（未定義）

***

## Ownership

本の所有に関する情報です。
ブロックチェーン内では、 `owner + isbn` で単純に文字列連結したものをkeyとして扱います。

### Definition

| カラム名  | 型名                                                            | 備考     |
| --------- | --------------------------------------------------------------- | -------- |
| owner     | [User.Locator](#user-content-userlocator)                       | 所有者   |
| isbn      | [ISBN13](#user-content-isbn13)                                  | 本       |
| createdAt | [ISO8601Datetime](#user-content-iso8601datetime)                | 登録日時 |
| daletedAt | [ISO8601Datetime](#user-content-iso8601datetime) or `undefined` | 削除日時 |

### Sample

```json
{
    "owner": "huruikagi@kbc-itw.net",
    "isbn": "9784873114675",
    "createdAt": "2017-11-21T04:37:11.247Z"
}
```

***

## Trading

本の貸し借り・返却に関する情報です。

### Definition

| カラム名   | 型名                                                            | 備考               |
| ---------- | --------------------------------------------------------------- | ------------------ |
| id         | [UUID](#user-content-uuid)                                      | 取引を一意に表すID |
| owner      | [User.Locator](#user-content-userlocator)                       | 本の所有者         |
| borrower   | [User.Locator](#user-content-userlocator)                       | 借りる人           |
| isbn       | [ISBN13](#user-content-isbn13)                                  | 貸し出された本     |
| lendAt     | [ISO8601Datetime](#user-content-iso8601datetime)                | 貸出日時           |
| returnedAt | [ISO8601Datetime](#user-content-iso8601datetime) or `undefined` | 返却日時           |

### Sample

```json
{
    "id": "b6e59e77-b989-4b09-a99b-40865035c83d",
    "owner": "huruikagi@kbc-itw.net",
    "borrower": "taro@stu.kawahara.ac.jp",
    "isbn": "9784873114675",
    "lendAt": "2017-11-21T03:30:29.024Z",
}
```

***

## Room

取引に利用する部屋の情報です。

### Definition

| カラム名  | 型名                                                            | 備考                     |
| --------- | --------------------------------------------------------------- | ------------------------ |
| id        | [UUID](#user-content-uuid)                                      | 部屋を一意に表すID       |
| host      | [FQDN](#user-content-fqdn)                                      | 取引を行うインスタンス   |
| purpose   | [Room.Purpose](#user-content-roompurpose)                       | 部屋の目的               |
| inviter   | [User.Locator](#user-content-userlocator)                       | 部屋を作成したユーザー   |
| guest     | [User.Locator](#user-content-userlocator) or `undefined`        | 部屋に招待されたユーザー |
| createdAt | [ISO8601Datetime](#user-content-iso8601datetime)                | 部屋の作成日時           |
| closedAt  | [ISO8601Datetime](#user-content-iso8601datetime) or `undefined` | 部屋の終了日時           |

### Sample

```json
{
    "host": "kbc-itw.net",
    "id": "6397a19a-bc25-4d73-9dad-98187c1eb698",
    "purpose": "rental",
    "inviter": "huruikagi@example.com",
    "guest": "taro@kbc-itw.net",
    "createdAt": "2017-11-22T07:16:55.316Z",
    "closedAt": "2017-11-22T07:17:42.961Z"
}
```

***

## String Literal Types

フォーマットが決まっている文字列に関して記載しています。

***

### UUID

[Wikipedia: UUID](https://ja.wikipedia.org/wiki/UUID)

+ UUID v4（ランダム生成）
+ 区切りにハイフン(-)を含む

#### Definition

`[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}`

#### Sample

`"83022881-e0f9-4e37-b762-682791aa518d"`

***

### User.LocalID

同一ドメイン内でユニークな文字列で、ユーザーが登録時に指定することができます。
（現在のところ）登録後の変更はできないようにしています。

+ 4文字以上15文字以下
+ 半角アルファベットと、アンダーバーのみ使用可能
+ 同一ホスト内で重複不可

#### Definition

`^[a-zA-Z_]{4,15}$`

#### Sample

`"huruikagi"`

***

### User.DisplayName

ユーザーの表示名となる文字列です。
IDと違い、他のユーザーと重複して構いません。

+ 1文字以上50文字以下の任意の文字列
+ 変更可能

#### Definition

`^.{1,50}$`

#### Sample

`"ふるいかぎ"`

***

### Room.Purpose

その部屋が、貸出のためか、返却のためかを表します。

#### Definition

`^rental$\|^return$`

#### Sample

`"rental"`

***

### Room.Role

部屋の中で、主催者か、非招待者かを表します。

#### Definition

`^inviter$|^guest$`

#### Sample

`"inviter"`

***

### Room.InviteToken

正当な非招待者かを簡易に検証するために利用する、招待コードです。

#### Definition

`^[a-zA-Z0-9]{36}$`

#### Sample

`"JUGt2HUkqFTUfkyuC0MfmSN9BCdZPKDTSdOY"`

***

### FQDN

そのユーザーが登録したサーバーのFQDN文字列です。

参照：[Symantec/ Security Response/ Glossary/ FQDN (fully qualified domain name)](https://www.symantec.com/security_response/glossary/define.jsp?letter=f&word=fqdn-fully-qualified-domain-name)

#### Definition

`(?=^.{1,254}$)(^(?:(?!\d+\.|-)[a-zA-Z0-9_\-]{1,63}(?<!-)\.)+(?:[a-zA-Z]{2,})$)` （例）

#### Sample

`"kbc-itw.net"`

***

### User.Locator

登録したユーザーのFQDNと、LocalIDを組み合わせた文字列です。
システム内でユーザーを一意に識別するために利用されます。

#### Definition

（省略）

#### Sample

`"huruikagi@kbc-itw.net"`

***

### ISBN13

[Wikipedia: ISBN](https://ja.wikipedia.org/wiki/ISBN)

+ ISBN10は13桁に変換（規則があるらしい）して保持
+ ハイフン等を除いた、数字だけの文字列で保持

#### Sample

`"9784274068560"`

***

### ISO8601DateTime

[Wikipedia: ISO 8601](https://ja.wikipedia.org/wiki/ISO_8601)

+ 日付と時刻情報まで含めたもの
+ タイムゾーンはUTC（末尾にZがつくやつ）

#### Sample

`"2017-12-06T08:40:52.424Z"`