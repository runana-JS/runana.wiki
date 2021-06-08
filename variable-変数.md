変数の取り扱い。  
RunanaはJavascriptで動作し、evalを利用しているので、変数もできる限り、Javascript表記で動くようにしている。  
しかし、変数の範囲を指定するときに、Ruby表記が使いやすかったため、これに近い表記にしている。    
グローバル変数  
　１　@@変数名  
　２　$変数名  
　３　..変数名  
ローカル変数  
　１　@変数名  
　２　.変数名  
  
runana_debugger.mod.js の中にある、parseVarで変換している。  
Javascriptのevalをdebug　modeは使用しているので、文字列や数値の取り扱いはこちらを参照してください。