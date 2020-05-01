data = pd.DataFrame({'name' : ['AAA', 'BBB'], 'salary': [100, 200]}, index=['a', 'b'])  
1.get data of row 1  
data.iloc[1]  
#2. get data of row 'b'  
data.loc['b']  
#3. get data of col 'name'  
data['name']