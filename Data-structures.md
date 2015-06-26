# BrainSharper data structures

## Data Vector

**Data vector** (called also data series) is a basic, linear structure, containing an array of objects, each indexed with a proper name. Each vector dimension represents in data science a **feature** - a sort of attribute.

You can create **data vector** from any collection of objects, giving them names of your choice.

Similarly as in R or other functional languages, **data vectors are immutable** you can change their values, which will result in creation of vectors copy.

**Data vector ** comes in a two versions:

### Generic/strongly typed version:

`var vector = new DataVector<double>(objectsCollection, featureNames);`

Such vector contains strongly typed collection of objects. There is no restriction on the generic type.

### Dynamic/object based version

`var vector = new DataVector(objectsCollection, featureNames);`

Such invocation is just a wrapper for the following building:

`var vector = new DataVector<object>(objectsCollection, featureNames);`

### Converting data vector to numeric vector

Data vector can be converted to **Math .NET Numerics** **Vector<double>** class. It will allow you to perform operations specific to numeric vectors only, e.g:
1. Vector length calculation
2. Point wise mathematical operations
All of them are exposed by the **Math .NET Numerics** **Vector<double>** class

`var numericVector = new DataVector(collection, features).NumericVector;`

For more information about about the **Vector<T>** class properties and operations, please [check the **Math .NET Numerics** website](http://numerics.mathdotnet.com/)


### Data modification

You cannot modify values inside the data vector, but you can apply transformations, that will return copies of the original vector. You can do this in several ways:

Given an example vector:

Col1 | Col2 | Col3
---- | -----|-------
"aa" |  50  | "bb"

`
var vector = new DataVector(
   new [] { "Col1", "Col2", "Col3" }, 
   new object [] { "aa", 50, "bb" });
`

1. Change by index:

 `var newVector = vector.Set(0, "AAA");`

2. Change by feature name:

 `var newVector = vector.Set("Col1", "AAA");`

3. Change all vector member wise by index 

 `var newVector = vector.MemberwiseSet((int idx, object val) => val.ToString());`

4. Change all vector member wise by feature name

 `var newVector = vector.MemberwiseSet((string name, object val) => DoJob(name, val));`
