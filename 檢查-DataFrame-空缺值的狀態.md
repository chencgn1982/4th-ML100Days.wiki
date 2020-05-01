# 檢查欄位缺值數量 (去掉.head()可以顯示全部)  
```
df.isnull().sum().sort_values(ascending=False).head()
```
# 檢查 DataFrame 空缺值的狀態  
```
def na_check(df_data):
    data_na = (df_data.isnull().sum() / len(df_data)) * 100
    data_na = data_na.drop(data_na[data_na == 0].index).sort_values(ascending=False)
    missing_data = pd.DataFrame({'Missing Ratio' :data_na})
    display(missing_data.head(10))
na_check(df)
```