
var keyList = [{value: "1", method: "put"},
			   {value: "2", method: "put"},
			   {value: "3", method: "put"},
			   {value: "4", method: "put"},
			   {value: "5", method: "put"},
			   {value: "6", method: "put"},
			   {value: "7", method: "put"},
			   {value: "8", method: "put"},
			   {value: "9", method: "put"},
			   {value: "-", method: "put"},
			   {value: "0", method: "put"},
			   {value: "<<", method: "delete"}];

var KeyBoard = function (boardKeys){

	var keyMap =[];
	var IO = {inputValue:"", MAX_INPUT_LENGTH: 19};
	var baseElement = undefined;
	
	
	IO.refresh = function(inputValue_elem){
		inputValue_elem.value = this.inputValue.substring(0,this.MAX_INPUT_LENGTH);
		
		console.log("refresh");
	};
	IO.saveFromInput = function(inputValue_elem){
		this.inputValue = inputValue_elem.value;
		console.log("save");
	};
	
	for (var i = 0; i < boardKeys.length; i++){
		keyMap[i] = (function(value){
						return {label: value};
					}(boardKeys[i].value));
		
		if (boardKeys[i].method == "put"){
			keyMap[i].method = (function(value){
				return function (){
					IO.inputValue += value;
				};
			}(boardKeys[i].value));
		}
		else if (boardKeys[i].method == "delete"){
			keyMap[i].method = (function(value){
				return function(){
					IO.inputValue = IO.inputValue.substring(0, (IO.inputValue.length -1));
				};
			}(boardKeys[i].value));
		}
		else {
			keyMap[i].method = undefined;
		}
		
	}	
	
	this.setBaseElement = function (elem){
		baseElement = elem;
		var keyBoard_input_value = document.createElement('input');
		var keyBoard_keypad = document.createElement('ul');
		
		keyBoard_input_value.setAttribute("class", "keyBoard_input_value");
		keyBoard_input_value.setAttribute("maxlength", IO.MAX_INPUT_LENGTH);
		
		var blur = (function (inputValue_elem){
			return function(){
				IO.saveFromInput(inputValue_elem);
			};
		}(keyBoard_input_value));
		
		keyBoard_input_value.addEventListener("blur",blur);
		
		keyBoard_keypad.setAttribute("class", "keyBoard_keypad");
		baseElement.appendChild(keyBoard_input_value);
		baseElement.appendChild(keyBoard_keypad);
		
		for (var i = 0; i < keyMap.length; i++){
			var inKeyBtn = document.createElement('li');
			var label = document.createElement('span');
			var click = (function(method, inputValue_elem){
				return function(){
						method();
						IO.refresh(inputValue_elem);
						};
			}(keyMap[i].method, keyBoard_input_value));
			
			label.innerHTML = keyMap[i].label;
			inKeyBtn.setAttribute("class", "inKeyBtn");
			inKeyBtn.appendChild(label);
			inKeyBtn.addEventListener("click", click);
			
			keyBoard_keypad.appendChild(inKeyBtn);
		}
	}
	
};


	

				