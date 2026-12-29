# Context

In object oriented languages, such as Java, an important construct is
that of inheritance. In Java, a class B can `extend` a class A, which
means that the fields and methods of the class A is *inherited* by the
class B.

In a scenario as described above, A is called the *parent class* or
*superclass* to B and B is called the *subclass* to A.

This is often drawn in UML and other modelling languages as a tree where
nodes inherit from the root class Object, and classes inheriting from
(extending) Object are drawn below Object with arrows pointing to
Object:

              +-------------+
              | Object      |
              +-------------+
                    ^
                    |
              +-------------+
              | SomeClass   |
              +-------------+

    SomeClass extends Object

Classes extending the same superclass (in Java, you are only allowed to
extend one class), are drawn on the same level in the tree, all with
arrows to the same superclass:

              +-------------+
              | Object      |
              +-------------+
                    ^      ^
                    |      |
       +-------------+    +----------------+
       | SomeClass   |    | SomeOtherClass |
       +-------------+    +----------------+

    SomeClass and SomeOtherClass both extend Object

The fields inherited from a class are inherited. Fields are the
variables of a class. Methods are also inherited "as is" from the parent
class.

# Overriding means changing an instance method you inherit

The practice of changing the definition of a method you have inherited
from a superclass, is to write a new version of the method with the same
signature as the method you inherit. The return-type must also be the
same as the one in the inherited method (or a subclass of the
return-type of the inherited method).

The reason for providing your own definition of a method you would
otherwise inherit "as is" from your superclass, is that you are not
pleased with the version of the superclass. You want to provide your own
definition of the method. This is called "overriding" a method.

You are "overriding" the method when you write it, and then, if
everything compiles, the method of the superclass is said to be
overridden by the method in the subclass (which you provided your own
definition for).

# When is an overridden method called?

The use of overriding becomes apparent when you have method accepting a
reference to a superclass type as a parameter and that method calls an
instance method on the reference. If the instance method is overridden
by the object's actual type, the object's actual type's version of the
method will be called. Another use, is when you have a list of
references of superclass type, and you loop through the list and call a
method on each reference in the list. The object referred to by a
reference might have a subclass type, and that subclass might override
the method. In this case too, the actual type of the object will contain
the method which is called.

# Understanding the difference between the type of a reference and the type of an object

To understand all this, you need to understand that references have a
type, decided in compile-time (when you write the program). A reference
of a superclass type may in runtime refer to an object which is of a
subclass type. It is the type of the actual object in runtime which
decides which method will be run. If the method is inherited, but not
overridden, by the subclass type, then the method will be run as it is
declared in the superclass type. But if the method is overridden by the
subclass type, then the overridden version of the method will be run (in
runtime - which is when methods are called and executed).

# Static methods cannot be overridden

Static methods are also said to be inherited, but those cannot be
overridden - since they belong to the declared class and can be called
directly via the class name for the class in which they are declared.

If you would write a version of an inherited static method, then you are
said to be *hiding* the static method of the superclass. This is
different from overriding in a few ways.

First, someone can always choose exactly what version of the static
method to call, in compile-time, by calling the method via its qualified
name - Classname.methodName(). Second, if the static method is called
via a reference, it is the reference variable's type which decides which
static method will be called - not the runtime type of the object
referred to by the reference.

This may seem confusing. A principle here is to never call a static
method via a reference variable. Always use the class name. Calling a
method via a reference, looks to the whole world as if you are calling
an instance method (which also may be overridden!).

# Summary

Summary:

- Overriding a method - changing the definition of an instance method
  which you inherit from a superclass
- Calling an instance method via a reference - the actual code being run
  depends on the type of the actual object (which may be of a type which
  has overridden the instance method)
- References have a type decided at compile-time
- References of a superclass type may refer to objects of a subclass
  type
- You cannot override static methods (but you can hide them)
- Static methods always belong to a class and not an object - therefore
  overriding doesn't make sence
- You should always call static methods via the class name, because it
  is more clear to everyone that you are calling a static method and not
  an instance method

# Annotation

You may always put the annotation `@Override` just over your definition
of a method you are overriding. Doing so will make the compiler check
that you are actually doing what you think you are doing - changing the
behavior of a method you would otherwise inherit "as is". This prevents
you from mistakes such as spelling errors which would make you create a
new method instead of overriding a method of the superclass.

You don't have to use `@Override` for the override mechanism to work.
But it is considered good style to do so anyway.

# Use of the term in relation to abstract classes and interfaces

When you implement an abstract method from an abstract superclass or an
interface, you are also said to be *overriding* the method. This might
sound weird at first, since you are not changing the method you have
inherited. But in fact you are! If you wouldn't override it, you would
actually inherit it as it is, i.e. abstract! And then you would have to
make your class abstract too, since only abstract classes are allowed to
declare abstract methods.

Interfaces are allowed to declare abstract methods too, but the rules
for interfaces extending other interfaces, are a different topic for a
different time and place. Why not read up on the rules for interfaces on
our wiki chapter about it, for instance?

- [Chapter:Interfaces\_-\_Rules_and_syntax](Chapter_Interfaces\_-\_Rules_and_syntax.md)

You may use (and we recommend it) the `@Override` annotation also when
you implement abstract methods from abstract superclasses or interfaces.

<a href="Category:Terms" class="wikilink" title="Override">Override</a>
