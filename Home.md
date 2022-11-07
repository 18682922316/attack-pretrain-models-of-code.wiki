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
	{text-align:center;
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



  |   | Variable len | Variable Num
-- | -- | -- | --
  | ASR | QT | original | Adv | mean | variance | mean | variance
bigclone+CodeBert | 28.67 | 2097196 | 5.91 | 6.21 | 1.32 | 2.02 | 6.86 | 18.85
bigclone+GraphCodeBert | 15.35 | 1341877 | 5.5 | 5.93 | 1.45 | 2.49 | 6.95 | 18.99
bigclone+CodeT5 | 29.2 | 2305430 | 6.25 | 6.61 | 1.32 | 2.72 | 7.65 | 25.57
defect+CodeBert | 52.29 | 659686 | 4.85 | 5.06 | 1.36 | 1.93 | 3.49 | 3.99
defect+GraphCodeBert | 74.29 | 396690 | 4.47 | 5.22 | 1.33 | 1.83 | 4.1 | 11.05
defect+T5 | 76.66 | 465776 | 4.36 | 5.01 | 1.27 | 1.57 | 3.49 | 3.99
Authorship+CodeBert | 34.98 | 74400 | 4.42 | 5.35 | 1.4 | 2.25 | 6.6 | 22.96
Authorship+GraphCodeBert | 58.82 | 125191 | 3.74 | 4.46 | 1.22 | 1.82 | 7.75 | 33.12
Authorship+CodeT5 | 64.95 | 126173 | 3.81 | 4.5 | 1.22 | 1.62 | 6.06 | 18.74
java_CodeBert | 50.5 | 929234 | 3.22 | 3.65 | 0.937 | 1.63 | 7.82 | 28.96
java_GraphCodeBert | 46.74 | 994336 | 3.05 | 3.5 | 0.979 | 1.54 | 7.83 | 25.06
java_T5 | 52.04 | 1163252 | 3.16 | 7.31 | 4.41 | 18.73 | 8.92 | 25.97
python_800+CodeBert | 58.3 | 494622 | 1.78 | 2.27 | 0.64 | 1.34 | 4.96 | 8.47
python_800+GraphCodeBert | 51.87 | 555745 | 1.8 | 2.33 | 0.76 | 1.3 | 4.63 | 6.76
python_800+CodeT5 | 52.84 | 751556 | 1.88 | 5.84 | 4.1 | 12.64 | 6.18 | 11.45
C1000+CodeBert | 53.5 | 433476 | 2.13 | 2.52 | 0.67 | 1.17 | 4.13 | 5.59
C1000+GraphCodeBert | 52.68 | 473894 | 2.18 | 2.67 | 0.66 | 1.23 | 4.88 | 6.24
C1000+T5 | 47.86 | 711770 | 2.1 | 6.56 | 4.74 | 13.24 | 5.43 | 6.99



</body>

</html>

