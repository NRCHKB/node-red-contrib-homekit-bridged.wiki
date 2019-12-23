## Characteristics

| Characteristic | Optional/<br>Required | Accepted<br>Values | Description |
| --- | --- | --- | --- |
|CurrentPosition|Required|0-100|Open percentage|
|TargetPosition|Required|0-100|Open percentage|
|PositionState|Required|0, 1, 2|**0**: decreasing, **2**: increasing, **3**: stopped|
|HoldPosition|Optional|`true`,`false`|Status if holding position. **Default**: `false`|
|ObstructionDetected|Optional|`true`,`false`|Status of obstruction. **Default**: `false`|
|Name|Optional|`String`||