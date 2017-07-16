```
2017/07/14 討論紀錄

根據討論結果, 我會把jupyter notebook(包含說明文字與Source code)分成以下四個檔案
1. Feature Engineering 
  a. Feature的統計量
  b. 單因子Pass & Fail Boxplot
  c. 單因子Pass & Fail 分佈圖
  d. 單因子Pass/Fail 比例分佈圖
  e. 雙因子的Pass/Fail Scatter Plot (Pair plot)
  f. Pass/Fail時間序列圖
  g. 統計檢定指標 (p-value, ranking, 無母數檢定)

2. Deep Learning 
  a. DNN
  b. CNN
  c. RNN
  d. 每一層的權重分析, 找出重要的因子
  e. 三種網路與Baseline比較performance

3. Principle & Data Preprocessing 
  a. 對應每一筆資料的Feature and label
  b. 2台風機視為獨立
  c. Training/Validation data set的產生邏輯與實作
  d. 異常事件與相關前後區間的labeling
  e. 用tensorboard快速實現PCA, clustering visualization
  f. CDE準則：case, data, end2end solution
    - case: 從domain角度分析是否值得做
    - data: 是否有完整的feature & labeling data
    - end2end solution: 快速用ML/DL實現一個簡單但完整的分析流程

4. Baseline 
  a. logistic regression
  b. decision tree
  c. ensemble solution (random forest)

Issue/Open Question: 
  a. 如何找到特徵值的加權'A', 使得A與異常前的Feature變化'Z'有最大的關聯性

```