```
8/22討論:
1. 利用wind_speed, yaw_position, pitch_angle之間的物理關係預測風機是否異常
  a. 風速改變時, yaw_position會跟著改變, 並調整pitch angle維持最大power輸出  (wind_speed  -> yaw_position -> pitch_angle -> power)
  b. 找wind_speed和yaw_position之間的關聯性
  c. wind_speed和yaw_position之間必須考慮time_delay
  d. pitch_angle和 wind_speed & yaw_position的關聯性是否會因為結冰而改變？
  e. 可以嘗試直接用random forest預測pitch_angle, 並觀察是否因為結冰, pitch_angle就偏離預測值
 
2. 訂出風機每個參數互相影響的流程
 a. 預測Power時要拿掉generator_speed,
 b. 預測pitch_angle時要拿掉power, generator_speed
 c. …
 
```