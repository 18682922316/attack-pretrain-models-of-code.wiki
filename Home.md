2022.12.16

![image](https://user-images.githubusercontent.com/32185954/208041579-fbc297eb-8229-490d-a840-54d7606625d5.png)

结论：
修改变量名后代码段 + 原始变量名 （通过attention机制）后Blue-4分数劣化非常明显

复现python数据集结果
![image](https://user-images.githubusercontent.com/32185954/206944046-48678932-3793-4955-a017-e76eb59ab61a.png)

变量替换后python数据集结果
![image](https://user-images.githubusercontent.com/32185954/206944162-c0ac463b-3e49-4581-bf87-ffc9e888e2ce.png)

结论：
1 复现结果和变量替换后结果都没有CodexGLUE的效果好(BLUE-4 19.06).
2 变量替换后结果没有替换前效果好.

