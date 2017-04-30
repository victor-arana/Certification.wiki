# Lambdas
## Writing Simple Lambdas
Functional programming is a way of writting code more declaratively. You specify what you want to do rather that dealing with the state of objects. You focus more on expressions than loops.

Functional programming uses lambda expressions to write code. A _lambda expression_ is a block of code that gets passed around. A lambda expression has parameters and a body, but it does not have a name like a real method. 

In other words, a lambda expression is like a method that you can pass as if it were a variable.
### Lambda Example
`
     package com.arana.certification.lambdas;

    public class Animal {
	private String species;
	private boolean canHop;
	private boolean canSwim;
	
	public Animal(String speciesName, boolean hooper, boolean swimmer){
		species = speciesName;
		canHop = hooper;
		canSwim = swimmer;
	}
	
	public boolean canHop(){
		return canHop;
	}
	
	public boolean canSwim(){
		return canSwim;
	}
	
	public String toString(){
		return species;
	}
}
`
This code uses a concept called deferred execution. Deferred execution means that code is specified now but will run later.

### Lambda Syntax
### Predicates
Lambdas work with interfaces that have only one method. These are called functional interfaces.

