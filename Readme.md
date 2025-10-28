## 面向的对象
该实验报告有框架，只需要学生填入sql和截图。具体问题一般为

[一个要求，需要学生 在报告中粘贴上 执行前的表截图 + 执行该要求的sql + 执行后的表截图]

并且所使用的实验软件是SQL Server Management Studio

## 推荐的运行流程
insert.py -> agent.py ->end.py

执行前请打开ssms的执行窗口
请注意在运行agent.py时不能使用鼠标和键盘


## 总体的流程
![](流程新.png)

图片上的文字说明:

divide.py

将.docx中的任务进行划分为单位任务
(根据实际的实验报告的结构的不同，代码会有不同，这里仅代表一种方法)

def extract_tasks(file_path)


tool.py 
定义了部分函数，主要函数为执行sql的函数和截图的函数


agent.py

定义了agent模型，通过divide.py中的def extract_tasks(file_path)函数得到划分好的任务，交给LLM执行。截图保留在img目录下，结果保留在ans.json


insert.py

根据正则匹配在.docx中插入标识，方便后续在合适位置插入sql文本以及对应截图
需要人工核验，（正则匹配一般做不到完全正确）
标识的格式如下[0-sql] [0-img-before] [0-img-after]
(根据实际的实验报告的结构的不同，代码会有不同，这里仅代表一种方法)

生成 insert 之后的.docx 版本

end.py

通过py-docx库在insert之后的.docx中合适位置插入sql文本和截图

## 更多信息
b站  BV185y6B3ENA

