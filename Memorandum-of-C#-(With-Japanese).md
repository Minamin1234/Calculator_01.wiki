Welcome to the Calculator_01 wiki!

## 変数の作成

`<Type> <VariableName> = <Initial value>;`

Ex.
`string Texts = "";`
`float x = o.of;`

### 列挙型の作成

`enum <VariableName_1> {Value_1,Value_2,Value_n} `

Ex.
`enum Gender {Men, Women}`

### 作成した列挙型を使用
作成済みの列挙型(`enum <VariableName_1> {Value_1,Value_2,Value_n} `)

`<VariableName_1> <VariableName_2> = <Initial value>;`

Ex.
作成済みの列挙型(`enum Gender{Men, Women}`) //reusable variable

`Gender Person_01 = Gender.Men;`
`Gender Person_02 = Gender.Women;`


## 関数の定義

・With Return Value
`<Return Type> <FunctionName> <(Argument_1,Argument_2,Argument_n)>{
return <Value-Variable>}`

・Without Return Value
`void <FunctionName> <(Argument_1,Argument_2,Argument_n)>{Behaviors }`

Ex.
`string Write(Text_Name){
return "Hello" + Text_Name;
}`

`int Addition(){return 1 + 1;}`


`void greeting(){Console.WriteLine("Hello"); }`

## 条件分岐

### if

`if(条件式){Behavior_01;
}`
`else{Behavior_02;}`

### switch

`switch(VariableName){
 case <Value>:{Behavior_01;
   break;}`

## 例外を処理する

### try-catch

`try{behavior_01}
catch(ErrorName){Behavior_02}`