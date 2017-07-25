SEMMA: 
- S: Sampling
- E: Exploration
- M: Modeling
- M: Modification
- A: Assessment

TODO List: 
1. Exploration: Variable Selection
- 每一個Variable對Pass/Fail 的辨識率
- 利用P-Value對Variable排序(ranking)
- 根據ranking, 決定modeling階段的的input variable

2. Assessment: 
- 把預測結果在時間軸上和正確答案比較
- 關注預測錯誤的Sample

3. Modeling: 
- Auto-encoder: Cross Correlation
  - 用Pass的data set訓練encoder
  - 在用Fail or 全部的數據訓練Classifier
- CNN: Auto Correlation
- 嘗試用事件的Fail數據與事件前一小段正常數據當作Training data set

4. Performance Management: 




