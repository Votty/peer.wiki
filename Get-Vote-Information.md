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
|401|Vote exists, but wrong invitation code|
|404|Wrong vote code (not exist or expired)|
|405|Wrong HTTP method|
|200|Success (with data)|

### `200` Data
Data is provided with Base-64 encoded JSON object.

|Key|Type|Description|
|:-:|:---|:----------|
|title|`string`|Vote title|
|startTime|`number`|Vote starting time (UNIX)|
|endTime|`number`|Vote end time (UNIX)|
|description|`string`|Vote description|
|candidates|`array` of `string`s|Candidates|
|choiceable|`number`|Maximum choice chance|