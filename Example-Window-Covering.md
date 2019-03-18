## Properties

### Available Properties
A minimal Window Covering only has a Position.
Additionally, Horizontal and Vertical tilt angles can be added, as well as information about Obstruction Detection.


| Characteristic | Optional/Required | Characteristic Properties (to enable property) |
| --- | --- | --- |
| TargetPosition | Required |  |
| CurrentPosition | Required|
| PositionState| Optional | |
| TargetHorizontalTiltAngle | Optional | { "TargetHorizontalTiltAngle": true } |
| CurrentHorizontalTiltAngle | Optional | { "CurrentHorizontalTiltAngle": true } |
| TargetVerticalTiltAngle | Optional | { "TargetVerticalTiltAngle": true } |
| CurrentVerticalTiltAngle | Optional | { "CurrentVerticalTiltAngle": true } |
| ObstructionDetected | Optional | { "ObstructionDetected": true } |

### Details

| Characteristic | Format | Accepted Values | Notes |
| --- | :---: | :---: | --- |
| TargetPosition | int| 0 to 100 | 0 = fully closed, 100 = fully opened |
| CurrentPosition | int | 0 to 100 | 0 = fully closed, 100 = fully opened |
| PositionState| int | 0, 1, 2 | 0 = decreasing, 1 = increasing, 2 = stopped |
| TargetHorizontalTiltAngle | int | -90 to 90 | 
| CurrentHorizontalTiltAngle | int | -90 to 90 |
| TargetVerticalTiltAngle | int | -90 to 90 |
| CurrentVerticalTiltAngle | int | -90 to 90 |
| ObstructionDetected | bool | true, false |

Position State is an offical characteristic, but does not have any effect! It is implicitly derived by comparing Current State to Target State (e.g. Current State > Target State = Decreasing).
