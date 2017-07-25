Dear All,
Update 今天進度
1. 把風機結冰的事件標示出來, 並整理每個事件前後的數據表示在時間軸上,
2. 根據事件對數據做resampling.  只留下事件發生前後的數據 (resampling policy 1), 同樣再resampling後的數據化在時間軸上.
詳細圖表請參考以下網頁
https://github.com/Backlu/CAICTCompetition/blob/master/Data_Sampling.ipynb
 
3. 用resampling的數據建立logistic regression model. 風機15的事件1~20為訓練數據, 風機15的事件21~24為驗證數據,  風機21為測試數據
* 刪除沒有labeling的數據
Training data performance:
Accuracy: 0.83433
Precision 0.794844303561
Recall 0.768790297128
score 0.822126833105 {'tn': 30938, 'fp': 4401, 'tp': 17051, 'fn': 5128}
 
Validation data performance:
Accuracy: 0.710046
Precision 0.56957605985
Recall 0.793974507532
score 0.728432566266 {'tn': 5091, 'fp': 2589, 'tp': 3426, 'fn': 889}
 
Testing data performance
Accuracy: 0.912585
Precision 0.331602423274
Recall 0.468227110359
score 0.704397104579 {'tn': 158890, 'fp': 10040, 'tp': 4981, 'fn': 5657}
 
 
4. 用resampling的數據建立DNN model  (2 hidden layer). 風機15的事件1~20為訓練數據, 風機15的事件21~24為驗證數據,  風機21為測試數據
* 刪除沒有labeling的數據
Training data performance:
Accuracy: 0.890643
Precision 0.835678370727
Recall 0.891744442942
score 0.890848027238 {'tn': 31450, 'fn': 2401, 'fp': 3889, 'tp': 19778}
 
Validation data performance:
Accuracy: 0.755648
Precision 0.681151832461
Recall 0.603012746234
score 0.722209498117 {'tn': 6462, 'fn': 1713, 'fp': 1218, 'tp': 2602}
 
Testing data performance
Accuracy: 0.912479
Precision 0.344194894453
Recall 0.527260763301
score 0.731998936673 {'tn': 158243, 'fn': 5029, 'fp': 10687, 'tp': 5609}
 
 
5. Summary:
分數：
目前的分數是0.73分
沒有做data resampling 時的分數為0.52分
 
Performance:
風機結冰有52,7%可以被正確預測
False Alarm約為66%
 
結論：
        用事件resampling data可以大幅解決data imbalance的問題
 