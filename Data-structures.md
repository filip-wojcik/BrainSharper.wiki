# BrainSharper data structures

## Data Vector

**Data vector** (called also data series) is a basic, linear structure, containing an array of objects, each indexed with a proper name. Each vector dimension represents in data science a **feature** - a sort of attribute.

You can create **data vector** from any collection of objects, giving them names of your choice.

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

`var numericVector = new DataVector(objectsCollection, featureNames).NumericVector;`