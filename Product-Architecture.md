# Activity 2.1: Functional Clustering - Product Architecture

| Main System                  | Subsystem         | Function                      | Components / Modules                            |
|-----------------------------|-------------------|-------------------------------|-------------------------------------------------|
| Adaptive Suspension Control | Subsystem 1        | Function 1: Sensing Unit      | - Terrain Sensor <br> - Suspension Position Sensor <br> - Accelerometer & Vibration Sensor <br> - Ultra Processing Module |
|                             | Subsystem 2        | Function 2: Evaluation System | - Utility Module <br> - Wiring System <br> - Communication Interface |
|                             | Subsystem 3        | Function 3: Operational System| - Rack & Pinion Actuator <br> - Damping Control System <br> - Master Control Module <br> - Self-Calibration Unit |



# Activity 2.2: Subsystem List

| Sl. No | Subsystem         |
|--------|-------------------|
| 1      | Sensing Unit      |
| 2      | Indicator System  |
| 3      | Operational System|




# Activity 3: Interaction Details

### From Sensing Unit

| Interaction Type | Indicator System | Operational System |
|------------------|------------------|---------------------|
| Spatial          | No               | No                  |
| Data             | Yes              | No                  |
| Material         | No               | No                  |

### From Indicator System

| Interaction Type | Sensing Unit     | Operational System |
|------------------|------------------|---------------------|
| Spatial          | No               | Yes                 |
| Data             | Yes              | No                  |
| Material         | No               | Yes                 |

### From Operational System

| Interaction Type | Sensing Unit     | Indicator System   |
|------------------|------------------|---------------------|
| Spatial          | No               | Yes                 |
| Data             | No               | No                  |
| Material         | No               | No                  |