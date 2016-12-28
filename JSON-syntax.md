## Expressions

* Int : `"int" : 3`
* Float : `"float" : 3.14`
* String : `"string" : "blub"`
* Read : `"read" : "x"`

## Statements
* Allocate : `"allocate" : {
  "name" : "x", 
  "type" : "notype"|"int"|"float"|"string"
}`

* Write : `"write" : "x", "expr" : {"int" : 3}`
* Return : `"return" : {"int" : 3}`
* Block : `"block" : [{"write" : "x", "expr" : {"int" : 3}}, {"return" : {"int" : 3}}]`
* Call : `"call" : "function_name", "args": [{"int" : 3},{"read" : "x"}]`

## Functions
* Parameter : `"param" : "parameter_name", "type" : "int"`
* Function : 
    "function" : "function_name", 
    "type" : "int", 
    "parameters" : [{"param" :"x1", "type" : "float"},{"param":"x2", "type":"string"}]
    "statement" : {"return" : {"int" : 3}}
* Full program : `[{"function" :"blub", ...}, {"function" : "main", ...}]`
