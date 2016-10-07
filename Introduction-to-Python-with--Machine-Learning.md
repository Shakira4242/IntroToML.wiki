
***

## Installing Python

Python is a high level, general programming language and is widely used in Machine Learning. 

#### **Mac**

Probably already installed 

#### **Windows**

Install w/ pip (A python package installer)

***

## Python 101

#### **Syntax and Data Structures**

This is how you create variables:

    a = 3
    car = "ford"
    food = False

**Creating functions:**

    func something():
    sayhi = "hi"
    return sayhi

**Whitespace is important!**

    func something():
        sayhi = "hi"
        return sayhi

**Commenting**

    #THIS IS A COMMENT

**Operators**

    a = 10
    b = 15
    a + b

**Matrix Operators**

    a = np.array([1,2,3])
    a**2
    b = np.array([1,1,1])
    b**2
    a - b

#### **Importing Libraries**

    # import library_name_goes_here 
    import numpy as np
    a = np.array([1,2,3])
    a.sum(axis=0)

**Additional Resources**
https://www.codecademy.com/courses/introduction-to-python

***

## K NEAREST NEIGHBORS

Summary: Works by finding closest "neighbors" and returning the class or label that belongs to most of the neighbors.

* Pros: Easy to implement
* Cons: Not efficient under numerous circumstances

Sample Project: Week 1 at https://github.com/Shakira4242/IntroToML

***