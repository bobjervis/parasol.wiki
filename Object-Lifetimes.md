# Introduction

Every object has a lifetime.
In the abstract machine used to define the semantics of Parasol, an object is created in the course of a computation and will disappear at some point in time after.

In the abstract machine, there is a specific sequence by which an object appears, is initialized, then is used and finally disposed of.
In many contexts, the determination of when and how an object comes into existence and when and how it is disposed of can be made.
In other contexts, the programmer must make that determination and explicitly decide when these events take place.

Note that in languages like Java, object disposal is fully automated and the programmer never needs to write code to control that process.
Parasol is, in this respect, much more like C++ where the programmer has much greater control over how objects are created and destroyed.

## Phases of an Object Lifetime

1. Allocation. Memory is allocated for the object, memory generally not used by any other object in the program. 
If you are writing your own memory allocator, the memory you use for a newly allocated object may come from the underlying operating system or it may come from a portion of other objects previously created.
Any declared members of the object's class must have memory allocated at the time when the object's memory is allocated.

1. Type labeling. Not all objects in a Parasol program have their allocated memory labeled, but some do. 
An object whose class is polymorphic must be labeled in order for polymorphic methods to behave correctly.
This type labeling must be done before any code that interacts with the allocated memory of the object executes, including constructors.
In addition, any declared members of the object's class must also be labeled as necessary.

1. Construction. If the object's class has a declared constructor, then one of the declared constructors must be used to complete initialization of the object.
If no constructor is declared, a default constructor will be defined for that class and that default constructor will be used to construct the object.
In addition, any declared members of the object's class must also be constructed using either a declared or implied default constructor.
Declared members are constructed before the object itself, so any members can be used inside any constructor for the class.
Note that members and some automatic variables may not be declared with a type that only has constructors that take parameters.

1. Usage. The object can appear as an operand of an expression and be manipulated thereby.

1. Destruction. Before the memory of an object can be reclaimed, the object may run a destructor.
Any declared members of the object's class must also be destructed.
Destructors for members are run after the class' destructor.

1. De-allocation. Once the destructor has been called, the memory of the object can be reclaimed and returned to the underlying operating system or else re-used by a memory allocator to create a new object.

_**Some statements below about when type labeling occurs for automatic objects is inaccurate. While some issues with the behavior of declarations inside switch statements remain unsettled, this discussion should not be completely relied upon.**_


## Static object lifetimes

Static objects have their memory allocated before any code of the program is run.

Constructors for static objects are run in the order in which they are declared in a source file.
Constructors for static objects in different files are run in no particular order.

The memory for a static object is labeled at the point when the declaration of the object is executed.

Destructors for static objects are run in the reverse-order in which the constructors were run.

## Automatic object lifetimes

Automatic objects, also called local variables, have their memory allocated no sooner than the function in which they are declared is called.
Whether the memory for automatic objects is allocated before any statements in the function are executed is unspecified.
A Parasol compiler is free to use the most efficient mechanism for doing the memory allocation phase of an automatic object's lifetime.

The declaration of an automatic object will be the point in the program where that object's memory is labeled.

Destructors for automatic objects are run in the reverse-order in which the constructors were run.
Destructors are run as control flows out of the declared scope of the object.
For example, an automatic object declared in a nested block will have its destructor run not only when control flows through the end of the block, but at each `continue`, `break` or `return` statement within the block (or even within nested blocks inside the object's enclosing scope if control flows from within that nested scope to outside the object's scope).

For example:

    void func() {
        string s;
    
        for (;;) {
            string sInner;
    
            if (...) {
                break;
            }
    
            if (...) {
                return;
            }
        }
    }

In this example, the `break` statement will trigger the destructor for `sInner`, but not for `s` (because the break transfers control to the point after the `for` where s is still alive.
The `return` statement, on the other hand, will trigger first the destructor for `sInner` then the destructor for `s` all before the return from the function will actually occur.

Note that if a `return` statement has an expression value, destructors are run after the value of the expression is computed.

### Complex Automatic Lifetimes

There are several thorny problems associated with object lifetimes in certain complex situations.
Switch statements are perhaps the most difficult of the situations that can arise, 
but even some conditional or looping blocks can present some difficulties.

In Parasol, the order of declarations and references to variables almost doesn't matter.
You will rarely get an error message just because you have a reference to a variable, class or method before its declaration.
However, it is important that you understand what the precise semantics are if a variable reference does occur before its declaration.

The only way an object can be manipulated correctly in a Parasol program is if it has been constructed.

If we think about a switch statement, this is the only instance in Parasol where control can pass directly from the selection expression at the beginning of the statement to more than one different statement within a single scope.
It is perfectly reasonable to declare variables inside the body of a switch statement.
There is no reason to compel a programmer to declare their variables in an outer scope as long as the usage can actually be made to make sense.
A declaration is the preferred way to execute the constructor for an automatic variable, but there can be only one declaration of a variable in a single scope.

C++ disallows the declaration of automatic variables immediately inside a switch statement. 
You may encapsulate such declarations in an inner block inside a switch but not in the switch body itself.

Parasol relaxes the rules of C++ somewhat.
They do not allow, yet, for complete flexibility.
For example, if you have a class that does not have default constructors, you will be dramatically limited in how you declare and use instances of such an object.

Essentially the rule that Parasol uses is to analyze the control flow through a switch statement.

To help, let's call the set of statements between a case or default label and the next break statement or the end of the switch body a _run_.
A run cannot contain a case or default label.

In the simplest case, if all definitions and references to a variable occur within a single _run_, then it can be declared with any constructor (on the declaration).

If some definitions or references to a variable occur in separate runs within a switch body, then there must be a default constructor for that variable's type.
The variable is constructed using the default constructor before entering the switch body.

No reference to a variable can appear along any execution pathway before a definition (which is either a simple assignment or a declaration containing a constructor or an initializer).
If switches, conditionals or loops appear in the lifetime of a variable, then all possible paths must provide a definition.

For example:

    int i;
    if (...) {
        i = 3;
    }
    // You cannot refer to the value of i because if the condition 
    // is false, there is no definition.
    printf("i is %d\n", i);

Even in complex looping situations where the code will never actually do so, the appearance of a reference lexically before an appropriate definition is disallowed.

For example:

    int i;
    for (int j = 0; j < 2; j++) {
        if (j == 1)
            i = 3;
    }
    // You cannot refer to the value of i, even though a human can 
    // easily tell that i will get initialized. The compiler is not 
    // obligated to do that level of analysis, as it is - in the 
    // general case - unsolvable.
    printf("i is %d\n", i);

If the first definition of a variable along a path is not a declaration with constructor, then that path uses a default constructor at the entry to the block and then a simple assignment at the definition.
If it is, then no other definition can appear along that path before the declaration. no default constructor is performed on entry to the scope and the constructor in the declaration is used to initialize the variable.

In addition, for any variable in any block, if there are definitions and references in the block lexically before the declaration, the same rule applies.
If the first definition is a declaration with constructor, no default constructor is run at the entry of the scope.

In any run containing a declaration with constructor, the variable can have no preceding definition in the run.

The following is not allowed:

    switch (...) {
    case 1:
        i = 7;
        ...
        int i();
        ...
        break;

Obviously, using a constructor like this on a built-in type is quite irregular, it is allowed and qualifies as a declaration with a constructor.
Thus, the earlier assignment to i is not an allowed definition.

These rules cannot cover all circumstances.
Not all classes have default constructors, so you will be somewhat restricted in declaring a variable with that class inside a switch.
You must limit the variable to a single case of the switch.

If you use highly irregular default constructors, copy method semantics (for simple assignments), and non-default constructors, you may find yourself with some surprising results.
Working your best to ensure that these various options offer consistent behavior is your best bet to achieving well behaved Parasol code.

## Allocated object lifetimes

Objects created using a `new` expression have allocated object lifetime.

Allocation of the memory is the first step of the `new` operator.
Type labeling is done next and finally construction.

The object returned by the `new` operator is ready for usage.

The lifetime of an allocated object occurs when the object's address is passed to a `delete` operation.

The `delete` operator carries out destruction and then de-allocation of the object's memory.

# Declarations

## Uninitialized Declarations

The simplest form of a declaration is a type and a name:

    int i;

This statement declares the type of variable i for the entire scope n which it appears, but nothing else.
The type in a declaration of this form must have a default constructor visible to the declaration.
But, the constructor is called at the moment an instance of that variable is constructed according to the rules described above.
So, for a member variable, its constructor is called when the class object of which it is a member is constructed.
For an automatic variable, its constructor is called, not at the site of the declaration, but at the beginning of the variable's scope, according to the rules described above.

## Initialized Declarations

The next form is an initialized declaration, as in:

    int i = 3;

In this case, the declaration not only binds the type to the name, it also acts as an assignment statement to the variable.
The type still has to have a default constructor, as in a uninitialized declaration, and the default constructor is called at the start of the variable's lifetime as described above.

## Constructor Declarations

The final form of declaration is the constructor:

    Time t(n);

In this case, the lifetime of the variable, in this case t, begins with the declaration itself and that is where the constructor is called.

A consequence of using this form is that you cannot refer to the variable in any way at a source location before the declaration.
This is because the object allocated for this variable is not constructed until the declaration and any such reference would manipulate an un-constructed object.

# Constructors

Most constructors are called in direct response to declarations or `new` statements that specifically call them.
There are a number of circumstances, however, where a default constructor will be called without an explicit parenthesized expression being present.

If a member of a class has a default constructor, that constructor will be called automatically whenever an instance of the class is constructed.
If the enclosing class also has constructors, then the default constructors for members are called after any base-class constructor but before any other statement of the enclosing class's constructor is executed.

If a derived class constructor does not explicitly call a super class constructor on its first line, then an implied call to the base class's default constructor is made (if there is one).
In a deeply nested chain of base classes, if there is no default constructor for the immediate base of a given class, but there is a default constructor on some deeper base class, then the implementation behaves as if such a default constructor existed and was called.

For example:

    class Base {
        public Base() {
        }
    }
    
    class Derived1 extends Base {
        Base s;
    }
    
    class Derived2 extends Derived1 {
        public Derived2(int x) {
        }
    }

In this case, the constructor for Derived2 will call the default constructor on Base before executing anything in the Derived2 constructor's body.
Also, the member `s` will also be constructoed after the base of Derived1 has its constructor run and before any code in the Derived2 constructor is run.

# Destructors

Destructors are almost never explicitly called.
Instead, they are typically triggered as a by-product of other actions.
As described above, automatic objects with destructors have them called when those objects go out of scope.

Destructors defined for base classes are run after the last code of the destructor of the derived class.

In addition, destructors for members of classes are run when the destructor for the enclosing class is called.
Members' destructors are called after any code in the enclosing class destructor and before any base-class destructor is called.

Note that classes that have base classes or members with destructors behave as if they had an empty destructor themselves if none is explicitly defined.

## Complicated Situations

The Parasol compiler does not currently address the hard problems associated with destructors and thrown exceptions.
In order to minimize data leaks, all destructors for automatic objects alive when an exception is thrown, but whose lifetime is terminated when the stack is unwound, must somehow be run.
These objects must behave as if a `try` statement enclosed all code from the end of the constructor to the end of the object's lifetime.
This implicit `try` statement must behave as if it has a `finally` clause attached that ran the object's destructor.

These and other situations currently not supported are bugs and will eventually be fixed.

# Default Constructors, Copy Constructors and Copy Methods

The rules for how objects are initialized, especially those for automatic variables, rely on logical consistency between any default constructor, copy constructor and copy method defined for the class.
If a copy constructor, for example, does not accomplish the same thing as a default constructor followed by a copy method, adding references to a variable in the wrong place can change the semantics of the declaration statement of the variable.

So it is very important when you design your Parasol classes that you maintain consistency between these core methods.
