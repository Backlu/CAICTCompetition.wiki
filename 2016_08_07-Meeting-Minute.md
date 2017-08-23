```
1.  畫出Power vs 其他Factor的Scatter Plot, 確認相關性最大的是風速
https://github.com/Backlu/CAICTCompetition/blob/master/ice-Data_Exploration-allXScatter_0807.ipynb
-> 和Power相關性大的還有generator_speed(发电机转速)
 
2.  用風速預測Power, 並計算Power與預測值的殘差, 再用殘差對其他factor畫Scatter plot, 觀察是否有第二個相關性大的因子
https://github.com/Backlu/CAICTCompetition/blob/master/ice-Data_Exploration_2ndFactor_0808.ipynb
-> 其他因子和殘差看起來都沒有相關性
 
3.  確認yaw_speed, yaw_position和風速/風向/Power的相關性
https://github.com/Backlu/CAICTCompetition/blob/master/ice-Data_Exploration-Yaw_0807.ipynb
-> 目前沒看出有相關性
 
4. 用Autoencoder + regressor預測Power, 比較和xgboost的performance
```