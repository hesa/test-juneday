\_\_FORCETOC\_\_

# Build problems

## Why do I get `Cannot resolve symbol 'R'` ?

Most likely you have some kind of error in an XML file, e g
`activity_main.xml`. Fix this problem and rebuild the project:

- **Build-\>Clean project**
- **Build-\>Rebuild project**

# Run time problems

## What does `Could not find method ...` mean?

Most likely you've added an
[OnClickListener](https://developer.android.com/reference/android/view/View.OnClickListener.html),
using either XML or the Design view, to a Button and at the same time
forgotten to the actual method which will be called by Android when
clicking (in runtime).

Check out the exercise
[Android:Exercises_Android_basics#Add_an_action_to_the_view Add an
action to the view] and the ones following that.

## What does `java.lang.ClassCastException` mean?

It simply means you're doing a typecast which, in runtime, did not work
since the object you're casting is not of the type you're casting to. As
an exmaple you can't cast a Spinner to a Button.

This is usually caused by looking up, using `findViewById` using the
wrong id.

<a href="Category:FAQ" class="wikilink"
title="Category:FAQ">Category:FAQ</a>
