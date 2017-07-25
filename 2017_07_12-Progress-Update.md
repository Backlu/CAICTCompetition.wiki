題目一：风机叶片结冰预测
競賽題目 & 數據描述:
http://www.industrial-bigdata.com/competition/competition/competitionAction!showDetail.action?competition.competitionId=1
 
登入帳號秘碼：
帳號: 13714231501
密碼: Pass1105
 
目前規劃先做以下嘗試：
1. 資料前處理：
  - 拿到的資料分為兩個檔案, 其中一個是故障(結冰)的時間, 其中一個是風機和環境的資料, 需要先合併這兩份資料, 讓每一筆X都能對應到一個Y label
 - 其中訓練資料, 主辦單位提供了兩台風機的資料, 可以將其中一台當訓練資料, 另一台當驗證資料, 或是將兩台資料混合, 隨機選1/10當驗證資料
 
2.1 初步嘗試各種Deep Learning Model
  - DNN
  - RNN (需要再把數據重新整理成序列資料)
 
2.2 Feature Engineering
  - 每個參數和風機故障的相關性
  - 每個參數之間是否有相關性
 
3. 上傳測試資料預測結果
  - 主辦單位有提供一份測試資料集, 每天都可以上傳一次預測結果,  了解模型預測的準確性
  - 8/13主辦單位會提供最終的測試資料. 