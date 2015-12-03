body{
font-family:Arial;
}
.keyBoard_input_value, .keyBoard_keypad{
	width:330px;
	padding-left:0px;
	padding-right:0px;
}
.keyBoard_input_value{
	height:32px;
	padding-top:8px;
	padding-bottom:8px;
	line-height:32px;
	margin-right:5px;
	font-size:32px;
	text-align:right;
	background:transparent;
	border:none;
}

.keyBoard_keypad{
	list-style:none;
	height:440px;	
}
.keyBoard_keypad > .inKeyBtn{
	list-style:none;
	display:block;
	float:left;
	width:98px;
	height:98px;
	margin:5px;
	border-radius:50px;
	border:1px solid #000;
	cursor:pointer;
	color:#000;
	
}
.keyBoard_keypad > .inKeyBtn:active{
	background:#000;
	color:#fff;
	
}
.keyBoard_keypad > .inKeyBtn > span{
	display: block;
	font-size:32px;
	margin: 32px;
	text-align: center;
}
