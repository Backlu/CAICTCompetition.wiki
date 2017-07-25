 
1. Implement Autoencoder + Classification, 並嘗試了三種Training condition, 三種結果都類似,
結論：提高recall rate, 但是precision rate降低, 總分數沒有比較高
https://github.com/Backlu/CAICTCompetition/blob/master/ice-DL_DNNAutoencoder_c1.ipynb
https://github.com/Backlu/CAICTCompetition/blob/master/ice-DL_DNNAutoencoder_c2.ipynb
https://github.com/Backlu/CAICTCompetition/blob/master/ice-DL_DNNAutoencoder_c3.ipynb
Autoencoder的基本概念在李宏毅的(Unsupervised Learning - Linear Methods)這堂課有詳細解說：
https://youtu.be/iwh5o_M4BNU?t=58m48s
 
 
2. 使用FACETS作簡單的Data Exploration.
https://pair-code.github.io/facets/
FACETS可以在網頁上直接匯入數據, 也可以結合jupyter notebook使用.  不過都無法上傳完整大量的數據.
初步發現：pitch#_angle, pitch#_speed, pitch#moto_tmp和風機異常高度相關,  但是如果只用這幾個Variable丟進去DNN跑, 效果也不會比全部的Variable都丟進去好
 
 
Next Step:    
1. 用sklearn implement ML algorithm
- Logistic Regression
- Perceptron
- K Nearest Neighbours
- Support Vector Machine
- Bagging
- Decision Tree
- Random Forest
- Extremely Randomised Trees
- Gradient Boosting
- Ada Boost
- eXtreme Gradient Boosting
- VotingClassifier
1. 用CNN模擬auto-correlation analysis
2. 結合CNN & Autoencoder
 
 
--- Autoencoder + Classification 測試結果 --
Data:
- Autoencoer model Training Data: 使用15號風機的正常資料 
- Classification model Training Data: 使用15號風機 event#1 ~ event#20 的異常資料與異常前後的正常資料 
- Classification model Validataion Data: 使用15號風機 event#21 ~ event#24 的異常資料與異常前後的正常資料
- Classification model Testing Data: 使用21號風機的完整資料
 
Model:  
- Autoencoder: DNN 
    - Encoder 
      - input: 26 
      - 26 x 19 
      - 19 x 13  
      - 13 x 7 
    - Decoder 
      - 7 x 13 
      - 13 x 19 
      - 19 x 26   
      
- Classification: Logistic regression 
    - Classification
      - input: 13 x 7 (encoder)
      - 26 x 2 
      - output: 2 
 
Result: 提高recall, 但是precision降低, 總分數沒有比較高
- Training data set:
    > score 0.590678542081 {'fp': 28264, 'fn': 418, 'tn': 7075, 'tp': 21761}
        Accuracy: 0.608262
        Precision 0.435002498751
        Recall 0.981153343253
 
- Validataion data set:
    > score 0.644429708623 {'fp': 5458, 'fn': 2, 'tn': 2222, 'tp': 4313}
        Accuracy: 0.632097
        Precision 0.4414082489
        Recall 0.999536500579
       
- Testing#1 data set 
     > score 0.588816894989 {'fp': 10752, 'fn': 3210, 'tp': 8778, 'tn': 8635}
        Accuracy: 0.617912
        Precision 0.449462365591
        Recall 0.732232232232
 
- Testing#2 data set
    > score 0.59153500038 {'fp': 93985, 'fn': 2772, 'tp': 7866, 'tn': 74945} 
        Accuracy: 0.940757 
        Precision 0.0772304641093   
        Recall 0.739424703892 
 
 