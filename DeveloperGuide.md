## Using __EvoMBT__ as a Java library

This page describes the use of __EvoMBT__ as a Java library in your project.

- [Import __EvoMBT__](https://github.com/iv4xr-project/iv4xr-mbt/wiki#import-evombt-)
- [Define an EFSM](https://github.com/iv4xr-project/iv4xr-mbt/wiki#define-an-efsm-)
- [Run test generation](https://github.com/iv4xr-project/iv4xr-mbt/wiki#run-test-generation-)


### Import __EvoMBT__

__EvoMBT__ project can be imported using [Maven](https://maven.apache.org/) and [JitPack](https://jitpack.io/).

First add JitPack to your Maven repositories.

```
	<repositories>
		<repository>
		    <id>jitpack.io</id>
		    <url>https://jitpack.io</url>
		</repository>
	</repositories>
```

Add last stable version of __EvoMBT__ 

```
	<dependency>
	    <groupId>com.github.iv4xr-project</groupId>
	    <artifactId>iv4xr-mbt</artifactId>
	    <version>1.2.0</version>
	</dependency>
```

### Define an EFSM

In this section will see how to define an EFSM in __EvoMBT__ using [traffic light example](https://github.com/iv4xr-project/iv4xr-mbt/wiki#traffic-light-example-).


#### EFSMState

An EFSMState represents a state of an EFSM and it is implemented as a class that takes a String as input. For traffic light we need four states.

```java
	public EFSMState red = new EFSMState("Red");
	public EFSMState yellow = new EFSMState("Yellow");
	public EFSMState green = new EFSMState("Green");
	public EFSMState pending = new EFSMState("Pending");
```

#### Var and VarSet

Var is a generic class that represents a variable of an EFSM of an arbitrary type. Varibale count in traffic light EFSM is implemented as a Var with type Integer.

```java
  public Var<Integer> count = new Var<Integer>("count", 0);
```

The constructor requires to specify the name of the variable and its initial value. Variables in __EvoMBT__ are manged *by name*, i.e., two variables with the same name are the same. Class Var implements methods update that allows updating the value of a variable. Current __EvoMBT__ supports variables of type Integer, Boolean, Enum, and Double. 

A VarSet is a class implementing a set of variables.

#### EFSMContext

Class EFSMContext implements the context variables of an EFSM. EFSMContext is a wrapper for a VarSet class that provides helper methods to update and create context variables. Traffic light model has only count in its context.

```java
public EFSMContext tlContext = new EFSMContext(count);
```

#### Const

Class Const implements constants and it is similar to class Var but, as expected, does not have method update. Traffic light model requires to constants to model timeout values of 60 and 5.

```java
  Const<Integer> sixty = new Const<Integer>(60);
  Const<Integer> five = new Const<Integer>(5);
```

Differently from Var, a Const does not have a name. 



### Run test generation
