# 期中作業：請繳交一份《程式專案+報告》

### 證交所股票價格爬蟲

> 模組導入 : 
```
import requests //網頁擷取
import pandas as pd //資料分析
import xlwings as xw //Excel表格處理
from datetime import date //處理日期
```

> 日期設定(設定成今日) : 
```
today = date.today()
datestr = str(today).replace('-','')
```

> 下載股價 : 
```
url = 'https://www.twse.com.tw/exchangeReport/MI_INDEX?response=csv&date=' + datestr + '&type=ALL'
res = requests.get(url)
data = res.text 
```

> 整理資料，變成表格 : 
```
cleaned_data = []
for da in data.split('\n'):    
    if len(da.split('","')) == 16 and da.split('","')[0][0] != '=':        
        cleaned_data.append([ele.replace('",\r','').replace('"','')                              
            for ele in da.split('","')]) 
```

> 判斷今天是否是工作日 : 
```
if cleaned_data == [] :
   print("datestr +今天是休息日")
```

> 顯示(Excel檔案呈現) : 
```
df = pd.DataFrame(cleaned_data, columns = cleaned_data[0])
df = df.set_index('證券代號')[1:]
xw.view(df)
```

> 完整程式碼 : 
```
import requests
import pandas as pd
import xlwings as xw 
from datetime import date

today = date.today()
datestr = str(today).replace('-','')

url = 'https://www.twse.com.tw/exchangeReport/MI_INDEX?response=csv&date=' + datestr + '&type=ALL'
res = requests.get(url)
data = res.text 

cleaned_data = []
for da in data.split('\n'):    
    if len(da.split('","')) == 16 and da.split('","')[0][0] != '=':        
        cleaned_data.append([ele.replace('",\r','').replace('"','')                              
            for ele in da.split('","')]) 

if cleaned_data == [] :
   print(datestr +"今天是休息日")
else :
    df = pd.DataFrame(cleaned_data, columns = cleaned_data[0])
    df = df.set_index('證券代號')[1:]
    xw.view(df)
```

> 執行結果(20220611與20220610當範例) : 

   * 20220611![image](https://user-images.githubusercontent.com/79677973/173117624-b5f772b5-d510-4e59-bda6-0f83d6d5042d.png)

   * 20220610![image](https://user-images.githubusercontent.com/79677973/173117771-1a27a3ac-f32d-4da4-88b7-50466dd50f75.png)

> 改動部分 : 

   * 1.新增當日日期的擷取

   * 2.資料有無的判斷

> 參考資料 : 

   * [台股資料爬蟲─Python筆記(1)](https://hackmd.io/@s02260441/HJcMcnds8)

   * [python爬蟲 - 個股歷年股價資訊](https://medium.com/renee0918/python-%E7%88%AC%E5%8F%96%E5%80%8B%E8%82%A1%E6%AD%B7%E5%B9%B4%E8%82%A1%E5%83%B9%E8%B3%87%E8%A8%8A-b6bc594c8a95)

   * [超簡單台股每日爬蟲教學](https://www.finlab.tw/%E8%B6%85%E7%B0%A1%E5%96%AE%E5%8F%B0%E8%82%A1%E6%AF%8F%E6%97%A5%E7%88%AC%E8%9F%B2%E6%95%99%E5%AD%B8/)