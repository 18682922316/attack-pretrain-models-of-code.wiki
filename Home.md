
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Z00534~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Z00534~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
.font5
	{color:black;
	font-size:12.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;}
.font6
	{color:windowtext;
	font-size:9.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;}
.font7
	{color:#C00000;
	font-size:12.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;}
.font8
	{color:red;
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
.xl63
	{white-space:normal;}
.xl64
	{border:.5pt solid windowtext;
	white-space:normal;}
.xl65
	{font-weight:700;}
.xl66
	{border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:none;
	white-space:normal;}
.xl67
	{color:black;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl68
	{color:black;
	border:.5pt solid windowtext;}
.xl69
	{font-weight:700;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:none;
	white-space:normal;}
.xl70
	{text-align:center;
	border:.5pt solid windowtext;}
.xl71
	{text-align:center;}
.xl72
	{color:#C00000;
	border:.5pt solid windowtext;}
.xl73
	{color:#C00000;
	border:.5pt solid windowtext;
	white-space:normal;}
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



model | dataset | Experimental setup | varRename +   BlockSwap + ConfusionRemover + ForWhileTransformer +   OperandSwap+DeadCodeInserter     原始测试集F1/扰动后测试集F1 | Attack(varRename+BlockSwap   + ConfusionRemover + ForWhileTransformer + OperandSwap+DeadCodeInserter) by   MHM     ASR指标
-- | -- | -- | -- | --
codeBert | Authorship | original | 0.8066/0.2702 |  
包含perturb样本的var_prompt 与 original 分别编码最后通过MLP融合(max_len=512) | 0.789/0.7697 | 0.0865
对比学习(max_len=512)     基础模型：RobertaMode      对比正样本：perturb代码构成正负样本 | 0.8491/0.7647 | 0.2743
python800 | original | 0.8513/0.3476 |  
包含perturb样本的var_prompt 与 original 分别编码最后通过MLP融合(max_len=512) | 0.8476/0.8228 | 0.1225
对比学习(max_len=512)     基础模型：RobertaMode      对比正样本：perturb代码构成正负样本 | 0.8521/0.8185 | 0.3496
contraBert | Authorship | original | 0.742/0.1914 |  
包含perturb样本的var_prompt 与 original 分别编码最后通过MLP融合(max_len=512) | 0.7793/0.7714 | 0.065
对比学习(max_len=512)     基础模型：RobertaMode      对比正样本：perturb代码构成正负样本 | 0.8295/0.7737 | 0.2105
python800 | original | 0.6422/0.182 |  
包含perturb样本的var_prompt 与 original 分别编码最后通过MLP融合(max_len=512) | 0.7924/7648 | 0.1935
对比学习(max_len=512)     基础模型：RobertaMode      对比正样本：perturb代码构成正负样本 | 0.8656/0.834 | 0.3472



</body>

</html>
