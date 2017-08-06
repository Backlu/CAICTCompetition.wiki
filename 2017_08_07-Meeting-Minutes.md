Summary 上週討論的action item還有目前進度
 
1. 多增加以下資料分析圖表, 觀察(Power, 風速, power預測值 )之間的關係
  a. power & wind_speed trend-chart
  b. power vs. wind_speed scatter plot
  c.  power sum of square error trend chart (觀察power亂度和結冰的關聯性)
  d.  power sum of square error vs. power scatter plot (確認power小的時候亂度會變小)
  e. feature importance test by each event
 
2. performance management table
  - row: each case
  - column: data, feature, matric of each algorithm, chart of each algorithm, 
 
 
3.  Featuring engineering: 將data exploration觀察到的結果變成新的欄位, 用這些新的欄位預測label(是否結冰)
  - Power狀態(stop, operation, saturation)
  - power亂度
  - power和預測值的差異
 
目前的分析進度與source code請參考以下連結
https://github.com/Backlu/CAICTCompetition/blob/master/ice-Data_Exploration_0806_v2.ipynb
 
 
 
在分析過程建立的其他Source Code如下：
a. Data pre-process: merge data and label
https://github.com/Backlu/CAICTCompetition/blob/master/ice-Data_Preprocess.ipynb
b. Data resampling: 各種resampling function
https://github.com/Backlu/CAICTCompetition/blob/master/icd-Data_Resampling.ipynb
c. Data exploration: 各種畫圖function
https://github.com/Backlu/CAICTCompetition/blob/master/ice-Data_Exploration.ipynb
d. Modeling: implement各種常見的Classifier
https://github.com/Backlu/CAICTCompetition/blob/master/ice-Model_PredictLabel.ipynb
e. Modeling: implement Power predictor
https://github.com/Backlu/CAICTCompetition/blob/master/ice-Model_PredictPower.ipynb
 
 