Dear All,
 
Update今天進度
 
1. Implement 第二種data resampling 方法 (resampling policy 2), 只取結冰區間的前半段區間(N)+結冰前的一小段正常區間(2N)
2. 用ROC/AUC找判斷是否結冰的threshold
 
resampling policy 1: 只取結冰區間的區間(N)+結冰前的一小段正常區間(N)+ 結冰後的一小段正常區間(N)
Model: DNN (2 hidden layer)
Training data performance:
Accuracy: 0.865938
Precision 0.56526881444
Recall 0.99125298706
score 0.756400708986 {'fn': 194, 'tn': 18431, 'fp': 16908, 'tp': 21985}
   Validation data performance:
Accuracy: 0.764235
Precision 0.44827995255
Recall 0.875782155272
score 0.635091598469 {'fn': 536, 'tn': 3029, 'fp': 4651, 'tp': 3779}
   Testing data performance
Accuracy: 0.924536
Precision 0.175805700164
Recall 0.815848843768
score 0.787495841999 {'fn': 1959, 'tn': 128242, 'fp': 40688, 'tp': 8679}
 
 
resampling policy 2 (只取結冰區間的前半段區間(N)+結冰前的一小段正常區間(2N)
Model: DNN (2 hidden layer)
Training data performance:
Accuracy: 0.866489
Precision 0.73374488358
Recall 0.97416481069
score 0.872280877744 {'tn': 13314, 'tp': 10935, 'fn': 290, 'fp': 3968}
  Validation data performance:
Accuracy: 0.57937
Precision 0.417314981049
Recall 0.970315398887
score 0.64707899574 {'tn': 1399, 'tp': 2092, 'fn': 64, 'fp': 2921}
   Testing data performance:
Accuracy: 0.726798
Precision 0.698391812865
Recall 0.716836734694
score 0.746784168213 {'tn': 7177, 'tp': 4777, 'fn': 1887, 'fp': 2063}
 
 
結論：
        新的resampling方法, 在training set的precision仍然不太好, 在validation and testing set的performance也沒有增加太多
 
 
明天預計進度：
1. Variable Selection
2. Autoencoder