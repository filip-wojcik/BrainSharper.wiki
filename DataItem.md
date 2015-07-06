# Data item
You can think of a DataItem as a key-value pair, that is an element of DataVector. If vector contains features/columns and associated values, then DataItem is just one of such pair: feature+value:

Data vector:

Col1 | Col2 | Col3
---- | -----|-------
"aa" |  50  | "bb"


Data Items:

Col1 | 
---- | 
"aa" | 


Col2 | 
---- | 
"bb" | 


Col3 | 
---- | 
"cc" | 

Data items list can be obtained from the DataVector easily using the **DataItems** property

`
var dataItems = myVector.DataItems;
`

## Use cases

Data items can be usefull when it comes to feature co-occurece analysis and processing each vector element separately.