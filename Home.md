# SQLite
## SQLite Feature
1.动态数据类型，也就是无类型

2.常见的五种动态数据类型： BLOG TEXT INTEGER NULL REAL 

## Android SQLite Check
1 可视化：tools ---> android---> Android Devices Monitor--->File exploer ----> related package name--> 拖出数据到可视化工具中查询即可，当然也可以用指令的方式

2 指令的方式：adb shell | cd data/data | cd package name | cd databases | sqlite 3 database name | select * from table_name; 记得一定要这个分号，它是作为一个sql语句结束的标志 
