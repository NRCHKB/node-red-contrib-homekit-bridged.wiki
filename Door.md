## Characteristics

| Characteristic | Optional/<br>Required | Accepted<br>Values | Description |
| --- | --- | --- | --- |
|CurrentPosition|Required|0-100|Current open percentage. Default: `0`|
|TargetPosition|Required|0-100|Desired open percentage. Default: `0`|
|PositionState|Required|0, 1, 2|`0`: decreasing, `1`: increasing, `2`: stopped. Default: `2`|
|HoldPosition|Optional|`true`,`false`|Status if holding position. Default: `false`|
|ObstructionDetected|Optional|`true`,`false`|Status of obstruction. Default: `false`|
|Name|Optional|`String`||