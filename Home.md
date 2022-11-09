说明： 


      1 各个算法加上了有效攻击样本个数和平均每个攻击样本的query time，具体见下面各表. ALERT算法中的bigclone+GraphCodeBert的结果有刷新

      2  RNNS-Smooth将第一轮TOPK 选择策略由random修改为为基于相似性，部分测试结果见最后一张表. 由结果看出，总体上修改后，没有random性能好

      3 另外，发现Victim Model Performance 中defect + Codebert 任务的ACC不对，是67.02
java250:
![image](https://user-images.githubusercontent.com/32185954/200872472-aa242467-ca0f-44ac-9716-837db8c2893c.png)
authorship:


Defense model 结果：
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:\Users\Z00534~1\AppData\Local\Temp\msohtmlclip1\01\clip.htm">
<link rel=File-List
href="file:///C:\Users\Z00534~1\AppData\Local\Temp\msohtmlclip1\01\clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{mso-header-data:&L&G&C&F&R文档密级;
	mso-footer-data:&L&D&C华为机密，未经许可不得扩散&R第&P页，共&N页;
	margin:1.0in .75in 1.0in .75in;
	mso-header-margin:.5in;
	mso-footer-margin:.5in;}
.font5
	{color:windowtext;
	font-size:9.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;}
.font6
	{color:windowtext;
	font-size:12.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;}
tr
	{mso-height-source:auto;
	mso-ruby-visibility:none;}
col
	{mso-width-source:auto;
	mso-ruby-visibility:none;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:windowtext;
	font-size:12.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-number-format:General;
	text-align:general;
	vertical-align:middle;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{border:.5pt solid windowtext;}
.xl66
	{mso-number-format:"0\.00_ ";
	border:.5pt solid windowtext;}
ruby
	{ruby-align:left;}
rt
	{color:windowtext;
	font-size:9.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-char-type:none;
	display:none;}
-->
</style>
</head>

<body link=blue vlink=purple>



MHM | ASR | QT | samples | QT/per sample
-- | -- | -- | -- | --
clone+codeBert | 28.17 | 1215854 | 976 | 1245.75
defect+codeBert | 92.23 | 171616 | 605 | 283.66
authorship+codeBert | 43.26 | 108765 | 106 | 1026.08
  |   |   |   |  
RNNS-Smooth | ASR | QT | samples | QT/per sample
clone+codeBert | 12.9 | 935347 | 976 | 958.35
defect+codeBert | 95.37 | 170730 | 605 | 282.20
authorship+codeBert | 51.88 | 161586 | 106 | 1524.40
  |   |   |   |  
RNNS-unlimited | ASR | QT | samples | QT/per sample
clone+codeBert | 23.47 | 1287879 | 976 | 1319.55
defect+codeBert | 96.52 | 167010 | 605 | 276.05
authorship+codeBert | 71.69 | 125063 | 106 | 1179.84



</body>

</html>


ALERT 算法结果
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:\Users\Z00534~1\AppData\Local\Temp\msohtmlclip1\01\clip.htm">
<link rel=File-List
href="file:///C:\Users\Z00534~1\AppData\Local\Temp\msohtmlclip1\01\clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{mso-header-data:&L&G&C&F&R文档密级;
	mso-footer-data:&L&D&C华为机密，未经许可不得扩散&R第&P页，共&N页;
	margin:1.0in .75in 1.0in .75in;
	mso-header-margin:.5in;
	mso-footer-margin:.5in;}
.font5
	{color:windowtext;
	font-size:9.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;}
.font6
	{color:windowtext;
	font-size:12.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;}
.font7
	{color:windowtext;
	font-size:9.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;}
tr
	{mso-height-source:auto;
	mso-ruby-visibility:none;}
col
	{mso-width-source:auto;
	mso-ruby-visibility:none;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:windowtext;
	font-size:12.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-number-format:General;
	text-align:general;
	vertical-align:middle;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{border:.5pt solid windowtext;}
.xl66
	{mso-number-format:"0\.00_ ";
	border:.5pt solid windowtext;}
.xl67
	{font-weight:700;
	border:.5pt solid windowtext;}
.xl68
	{font-weight:700;
	mso-number-format:"0\.00_ ";
	border:.5pt solid windowtext;}
ruby
	{ruby-align:left;}
rt
	{color:windowtext;
	font-size:9.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-char-type:none;
	display:none;}
-->
</style>
</head>

<body link=blue vlink=purple>



  | ASR | QT | samples | QT/per sample
-- | -- | -- | -- | --
bigclone+CodeBert | 28.67 | 2097196 | 973 | 2155.39
bigclone+GraphCodeBert | 10.4 | 1437350 | 980 | 1466.68
bigclone+CodeT5 | 29.2 | 2305430 | 977 | 2359.70
defect+CodeBert | 52.29 | 659686 | 611 | 1079.68
defect+GraphCodeBert | 74.29 | 396690 | 638 | 621.77
defect+T5 | 76.66 | 465776 | 646 | 721.02
Authorship+CodeBert | 34.98 | 74400 | 109 | 682.57
Authorship+GraphCodeBert | 58.82 | 125191 | 102 | 1227.36
Authorship+CodeT5 | 64.95 | 126173 | 117 | 1078.40
java_CodeBert | 50.5 | 929234 | 969 | 958.96
java_GraphCodeBert | 46.74 | 994336 | 969 | 1026.15
java_T5 | 52.04 | 1163252 | 978 | 1189.42
python_800+CodeBert | 58.3 | 494622 | 963 | 513.63
python_800+GraphCodeBert | 51.87 | 555745 | 962 | 577.70
python_800+CodeT5 | 52.84 | 751556 | 967 | 777.20
C1000+CodeBert | 53.5 | 433476 | 825 | 525.43
C1000+GraphCodeBert | 52.68 | 473894 | 837 | 566.18
C1000+T5 | 47.86 | 711770 | 844 | 843.33

MHM 算法结果
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:\Users\Z00534~1\AppData\Local\Temp\msohtmlclip1\01\clip.htm">
<link rel=File-List
href="file:///C:\Users\Z00534~1\AppData\Local\Temp\msohtmlclip1\01\clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{mso-header-data:&L&G&C&F&R文档密级;
	mso-footer-data:&L&D&C华为机密，未经许可不得扩散&R第&P页，共&N页;
	margin:1.0in .75in 1.0in .75in;
	mso-header-margin:.5in;
	mso-footer-margin:.5in;}
.font5
	{color:windowtext;
	font-size:9.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;}
.font6
	{color:windowtext;
	font-size:12.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;}
.font7
	{color:windowtext;
	font-size:9.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;}
tr
	{mso-height-source:auto;
	mso-ruby-visibility:none;}
col
	{mso-width-source:auto;
	mso-ruby-visibility:none;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:windowtext;
	font-size:12.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-number-format:General;
	text-align:general;
	vertical-align:middle;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{border:.5pt solid windowtext;}
.xl66
	{border-top:.5pt solid windowtext;
	border-right:none;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl67
	{mso-number-format:"0\.00_ ";
	border:.5pt solid windowtext;}
ruby
	{ruby-align:left;}
rt
	{color:windowtext;
	font-size:9.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-char-type:none;
	display:none;}
-->
</style>
</head>

<body link=blue vlink=purple>



  | ASR | QT | samples | QT/per sample
-- | -- | -- | -- | --
bigclone+CodeBert | 39.66 | 945898 | 973 | 972.15
bigclone+GraphCodeBert | 9.58 | 481171 | 980 | 490.99
bigclone+CodeT5 | 38.79 | 1044476 | 977 | 1069.06
defect+CodeBert | 50.51 | 526790 | 611 | 862.18
defect+GraphCodeBert | 75.19 | 344476 | 638 | 539.93
defect+T5 | 86.51 | 222273 | 646 | 344.08
Authorship+CodeBert | 64.7 | 84487 | 109 | 775.11
Authorship+GraphCodeBert | 75.49 | 64474 | 102 | 632.10
Authorship+CodeT5 | 66.97 | 83759 | 117 | 715.89
java_CodeBert | 74.03 | 931787 | 969 | 961.60
java_GraphCodeBert | 46.05 | 917174 | 969 | 946.52
java_T5 | 30.59 | 1083572 | 978 | 1107.95
python_800+CodeBert | 56.67 | 885351 | 963 | 919.37
python_800+GraphCodeBert | 54.15 | 883039 | 962 | 917.92
python_800+CodeT5 | 36.95 | 1090230 | 967 | 1127.44
C1000+CodeBert | 59.75 | 281226 | 825 | 340.88
C1000+GraphCodeBert | 45.93 | 700646 | 837 | 837.09
C1000+T5 | 36.45 | 563916 | 844 | 668.15
</body>

</html>

RNNS-Smooth结果
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:\Users\Z00534~1\AppData\Local\Temp\msohtmlclip1\01\clip.htm">
<link rel=File-List
href="file:///C:\Users\Z00534~1\AppData\Local\Temp\msohtmlclip1\01\clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{mso-header-data:&L&G&C&F&R文档密级;
	mso-footer-data:&L&D&C华为机密，未经许可不得扩散&R第&P页，共&N页;
	margin:1.0in .75in 1.0in .75in;
	mso-header-margin:.5in;
	mso-footer-margin:.5in;}
.font5
	{color:windowtext;
	font-size:9.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;}
.font6
	{color:windowtext;
	font-size:12.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;}
.font7
	{color:windowtext;
	font-size:9.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;}
tr
	{mso-height-source:auto;
	mso-ruby-visibility:none;}
col
	{mso-width-source:auto;
	mso-ruby-visibility:none;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:windowtext;
	font-size:12.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-number-format:General;
	text-align:general;
	vertical-align:middle;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{border:.5pt solid windowtext;}
.xl66
	{border-top:.5pt solid windowtext;
	border-right:none;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl67
	{border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:.5pt solid windowtext;}
.xl68
	{mso-number-format:"0\.00_ ";
	border:.5pt solid windowtext;}
ruby
	{ruby-align:left;}
rt
	{color:windowtext;
	font-size:9.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-char-type:none;
	display:none;}
-->
</style>
</head>

<body link=blue vlink=purple>



  | ASR | QT | samples | QT/per sample
-- | -- | -- | -- | --
bigclone+CodeBert | 46.5 | 648486 | 973 | 666.48
bigclone+GraphCodeBert | 41.28 | 1099569 | 980 | 1122.01
bigclone+CodeT5 | 39.61 | 875189 | 977 | 895.79
defect+CodeBert | 69.18 | 359483 | 611 | 588.35
defect+GraphCodeBert | 81.63 | 258216 | 638 | 404.73
defect+T5 | 89.45 | 222412 | 646 | 344.29
Authorship+CodeBert | 73.39 | 112225 | 109 | 1029.59
Authorship+GraphCodeBert | 80.39 | 71057 | 102 | 696.64
Authorship+CodeT5 | 71.79 | 113542 | 117 | 970.44
java_CodeBert | 75.12 | 790616 | 969 | 815.91
java_GraphCodeBert | 72.3 | 827275 | 969 | 853.74
java_T5 | 63.8 | 1026367 | 978 | 1049.46
python_800+CodeBert | 77.88 | 495162 | 963 | 514.19
python_800+GraphCodeBert | 71.42 | 702390 | 962 | 730.14
python_800+CodeT5 | 69.07 | 640426 | 967 | 662.28
C1000+CodeBert | 72.96 | 443650 | 825 | 537.76
C1000+GraphCodeBert | 72.23 | 530884 | 837 | 634.27
C1000+T5 | 59 | 588320 | 844 | 697.06



</body>

</html>


RNNS-Direct结果
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:\Users\Z00534~1\AppData\Local\Temp\msohtmlclip1\01\clip.htm">
<link rel=File-List
href="file:///C:\Users\Z00534~1\AppData\Local\Temp\msohtmlclip1\01\clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{mso-header-data:&L&G&C&F&R文档密级;
	mso-footer-data:&L&D&C华为机密，未经许可不得扩散&R第&P页，共&N页;
	margin:1.0in .75in 1.0in .75in;
	mso-header-margin:.5in;
	mso-footer-margin:.5in;}
.font5
	{color:windowtext;
	font-size:9.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;}
.font6
	{color:windowtext;
	font-size:12.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;}
.font7
	{color:windowtext;
	font-size:9.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;}
tr
	{mso-height-source:auto;
	mso-ruby-visibility:none;}
col
	{mso-width-source:auto;
	mso-ruby-visibility:none;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:windowtext;
	font-size:12.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-number-format:General;
	text-align:general;
	vertical-align:middle;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{border:.5pt solid windowtext;}
.xl66
	{border-top:.5pt solid windowtext;
	border-right:none;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl67
	{mso-number-format:"0\.00_ ";
	border:.5pt solid windowtext;}
ruby
	{ruby-align:left;}
rt
	{color:windowtext;
	font-size:9.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-char-type:none;
	display:none;}
-->
</style>
</head>

<body link=blue vlink=purple>



  | ASR | QT | samples | QT/per sample
-- | -- | -- | -- | --
bigclone+CodeBert | 47.07 | 941099 | 973 | 967.21
bigclone+GraphCodeBert | 42.04 | 1099375 | 980 | 1121.81
bigclone+CodeT5 | 38.59 | 965788 | 977 | 988.52
defect+CodeBert | 69.18 | 364035 | 611 | 595.80
defect+GraphCodeBert | 83.67 | 264499 | 638 | 414.58
defect+T5 | 89.21 | 575459 | 646 | 890.80
Authorship+CodeBert | 75.22 | 109246 | 109 | 1002.26
Authorship+GraphCodeBert | 78.43 | 72410 | 102 | 709.90
Authorship+CodeT5 | 68.37 | 114892 | 117 | 981.98
java_CodeBert | 75.85 | 773282 | 969 | 798.02
java_GraphCodeBert | 73.23 | 824914 | 969 | 851.30
java_T5 | 64.85 | 1011349 | 978 | 1034.10
python_800+CodeBert | 79.75 | 485174 | 963 | 503.82
python_800+GraphCodeBert | 71.94 | 695646 | 962 | 723.12
python_800+CodeT5 | 69.7 | 636772 | 967 | 658.50
C1000+CodeBert | 72.84 | 444335 | 825 | 538.59
C1000+GraphCodeBert | 68.77 | 530748 | 837 | 634.11
C1000+T5 | 59.12 | 581985 | 844 | 689.56



</body>

</html>


RNNS_RAW结果：
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:\Users\Z00534~1\AppData\Local\Temp\msohtmlclip1\01\clip.htm">
<link rel=File-List
href="file:///C:\Users\Z00534~1\AppData\Local\Temp\msohtmlclip1\01\clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{mso-header-data:&L&G&C&F&R文档密级;
	mso-footer-data:&L&D&C华为机密，未经许可不得扩散&R第&P页，共&N页;
	margin:1.0in .75in 1.0in .75in;
	mso-header-margin:.5in;
	mso-footer-margin:.5in;}
.font5
	{color:windowtext;
	font-size:9.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;}
.font6
	{color:windowtext;
	font-size:12.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;}
.font7
	{color:windowtext;
	font-size:9.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;}
tr
	{mso-height-source:auto;
	mso-ruby-visibility:none;}
col
	{mso-width-source:auto;
	mso-ruby-visibility:none;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:windowtext;
	font-size:12.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-number-format:General;
	text-align:general;
	vertical-align:middle;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{border:.5pt solid windowtext;}
.xl66
	{border-top:.5pt solid windowtext;
	border-right:none;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl67
	{mso-number-format:"0\.00_ ";
	border:.5pt solid windowtext;}
ruby
	{ruby-align:left;}
rt
	{color:windowtext;
	font-size:9.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-char-type:none;
	display:none;}
-->
</style>
</head>

<body link=blue vlink=purple>



  | ASR | QT | samples | QT/per sample
-- | -- | -- | -- | --
bigclone+CodeBert | 47.79 | 938214 | 973 | 964.25
bigclone+GraphCodeBert | 42.24 | 1095911 | 980 | 1118.28
bigclone+CodeT5 | 38.99 | 978882 | 977 | 1001.93
defect+CodeBert | 67.37 | 368105 | 611 | 602.46
defect+GraphCodeBert | 82.73 | 262119 | 638 | 410.84
defect+T5 | 88.69 | 576107 | 646 | 891.81
Authorship+CodeBert | 76.14 | 106037 | 109 | 972.82
Authorship+GraphCodeBert | 77.45 | 73019 | 102 | 715.87
Authorship+CodeT5 | 70.94 | 114783 | 117 | 981.05
java_CodeBert | 73.58 | 799589 | 969 | 825.17
java_GraphCodeBert | 72.51 | 836719 | 969 | 863.49
java_T5 | 62.34 | 1105366 | 978 | 1130.23
python_800+CodeBert | 78.4 | 497233 | 963 | 516.34
python_800+GraphCodeBert | 69.04 | 731803 | 962 | 760.71
python_800+CodeT5 | 67.73 | 644614 | 967 | 666.61
C1000+CodeBert | 71.75 | 451297 | 825 | 547.03
C1000+GraphCodeBert | 72.47 | 532644 | 837 | 636.37
C1000+T5 | 59.24 | 597470 | 844 | 707.90



</body>

</html>

RNNS修改第一轮随机策略为取相似性topK策略后部分结果（环境被强占，导致python800和C1000没有跑起来，其他没有QT的任务是因为还没跑完）：

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:\Users\Z00534~1\AppData\Local\Temp\msohtmlclip1\01\clip.htm">
<link rel=File-List
href="file:///C:\Users\Z00534~1\AppData\Local\Temp\msohtmlclip1\01\clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{mso-header-data:&L&G&C&F&R文档密级;
	mso-footer-data:&L&D&C华为机密，未经许可不得扩散&R第&P页，共&N页;
	margin:1.0in .75in 1.0in .75in;
	mso-header-margin:.5in;
	mso-footer-margin:.5in;}
.font5
	{color:windowtext;
	font-size:9.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;}
.font6
	{color:windowtext;
	font-size:12.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;}
.font7
	{color:windowtext;
	font-size:9.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;}
tr
	{mso-height-source:auto;
	mso-ruby-visibility:none;}
col
	{mso-width-source:auto;
	mso-ruby-visibility:none;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:windowtext;
	font-size:12.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-number-format:General;
	text-align:general;
	vertical-align:middle;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{border:.5pt solid windowtext;}
.xl66
	{border-top:.5pt solid windowtext;
	border-right:none;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
ruby
	{ruby-align:left;}
rt
	{color:windowtext;
	font-size:9.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-char-type:none;
	display:none;}
-->
</style>
</head>

<body link=blue vlink=purple>



  | ASR | QT | samples | QT/per sample
-- | -- | -- | -- | --
bigclone+CodeBert | 44.47 |   |   |  
bigclone+GraphCodeBert | 40.31 |   |   |  
bigclone+CodeT5 | 28.19 |   |   |  
defect+CodeBert | 65.3 |   |   |  
defect+GraphCodeBert | 80.04 |   |   |  
defect+T5 | 88.24 |   |   |  
Authorship+CodeBert | 75.22 | 112116 | 109 |  
Authorship+GraphCodeBert | 77.45 | 76463 | 102 |  
Authorship+CodeT5 | 70.08 | 117377 | 117 |  
java_CodeBert | 76.67 | 780513 | 969 |  
java_GraphCodeBert | 70.59 |   |   |  
java_T5 | 61.94 |   |   |  
python_800+CodeBert |   |   |   |  
python_800+GraphCodeBert |   |   |   |  
python_800+CodeT5 |   |   |   |  
C1000+CodeBert |   |   |   |  
C1000+GraphCodeBert |   |   |   |  
C1000+T5 |   |   |   |  



</body>

</html>




</body>

</html>
