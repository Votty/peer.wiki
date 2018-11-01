## URI
`/get/voteInfo`

## Query
|Key|Value|
|:-:|:----|
|inviteCode|256bit hashed HEX code|
|voteCode|256bit hashed HEX code|

## Response
|Code|Description|
|:--:|:----------|
|403|Wrong invitation code or vote code|
|200|Success (with data)|