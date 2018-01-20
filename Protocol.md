# Windward protocol (v12)

## Packets / Messages
### Request Id
|Size|Command|Protocol version|Player name|
|---|---|---|---|
|int32|byte ```0x03```|int32|string|

### Response Id
|Size|Command|Protocol version|Player Id|Server time|
|---|---|---|---|---|
|int32|byte ```0x16```|int32|string|int32|int64|