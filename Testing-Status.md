
| Processor| Deep Sleep | Deep Sleep  | Light Sleep | Light Sleep | Modem Sleep | No Sleep   |
|----------|------------|-------------|-------------|-------------|-------------|------------|
|          | Pin Wakeup | Time Wakeup | Pin Sleep   | Time Wakeup |             |            |
|ESP32     | 0.02A (1)  | 0.02A       | 0.02A       | 0.02A       | 0.09A (2)   | 0.09A      | 
|RP2040    | not waking up | not tested  | not tested  | 0.01A       | -           | 0.07A      | 
|ESP8266   | not tested | not tested  | not tested  | not tested  | not tested  | not tested | 
|SAMD      | not tested | not tested  | not tested  | not tested  | -           | not tested | 
|ATTiny    | not tested | not tested  | not tested  | not tested  | -           | not tested | 


- (1) Tested on GPIO 04
- (2) Tested w/o Wifi: therefore there is no difference
