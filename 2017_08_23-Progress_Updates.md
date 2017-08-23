```
1. 用wind_speed預測Power, 並觀察是否因為結冰, power就偏離預測值
power_predict = f(X) = a + bXi + cXj + e
label = g(power, power_predict)
 
Q: 為什麼power預測值會有bias？
suspect 1: 其他變數影響
   -> 利用wind_speed預測後的殘差, 找能解釋殘差的第二個Xj
   -> 利用P(Y|yaw_position) 解釋/排除 bias
   -> 驗證用全部的X預測時仍然有bias
suspect 2: Noise
   -> 驗證moving average 後仍然有bias
suspect 3: Unbalance
 
2. 觀察time delay是否造成參數之間的correlation改變  source code
  - 從correlation heatmap觀察沒有因為time delay而產生的correlation
  - 用程式自動找差異
 
3. Fractal source code
  - 在固定的window size fit數據並計算sse (sum of square error),
  - 隨著window size變大, sse也會隨著變大, 且window size和sse在2維平面上會是45度的直線.
  - 每120數據就做一次fractal, window_size為 (10,20,30,40), 並記錄fractal的斜率與r2_score
  - 畫出fractal 斜率和r2_score的趨勢圖,  觀察是否能用fractal預測風機是否結冰
 
4. 用Deep Learning RNN預測結冰 (source code)
  - LSTM
  - multilayer LSTM
  - bidirectional LSTM
  - CNN + LSTM
  - GRU
```