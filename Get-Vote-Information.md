## URI
`/get/voteInfo` (POST)  

## Query
|Key|Value|Description|
|:-:|:----|:----------|
|inc|256bit hashed HEX code|Invitation ID Code|
|voc|256bit hashed HEX code|Vote ID Code|

## Response
|Code|Description|
|:--:|:----------|
|403|Wrong invitation code or vote code|
|200|Success (with data)|