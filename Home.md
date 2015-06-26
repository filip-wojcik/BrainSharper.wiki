# Intro

BrainSharper is a machine learning project, that is supposed to be a easy-to-learn and easy-to-use tool for .NET developers/data analysts. Many great machine learning tools/libraries exist in different languages (WEKA in Java, SciKitLearn in Python, Caret in R), but in .NET there are still not too many of them (e.g. Accord Machine Learning).

Below you can find core BrainSharper principles, that I was trying to use, during a development:

> 1. Ease of use - simple interfaces for core algorithms and methods. It should be easy to use by developers > and data scientists too
> 2. Extensibility - whole framework was written with Dependency Injection design pattern in mind. Almost all > elements are interface-based, and you can replace them with your own implementation if you want._
> 3. Machine learning standards compliance - I was trying to follow naming conventions and structures common > to the whole machine learning/data science world. You will find standard **data frames**, **data vectors**, > **random forests** etc. elements here
> 4. Test driven development - although this Wiki is going to cover most of the library contents, I have also > tried to use simple and explaining test cases in code.