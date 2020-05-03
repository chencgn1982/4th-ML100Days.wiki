```
# 計算df整體相關係數, 並繪製成熱圖
import seaborn as sns
import matplotlib.pyplot as plt
corr = df_train.corr()
sns.heatmap(corr)
plt.show()
```