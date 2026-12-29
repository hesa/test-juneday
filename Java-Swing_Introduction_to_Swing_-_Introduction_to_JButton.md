# Introduction

<img src="Swing-JButton-Example-Screenshot-2.png"
title="Screenshot of a window with two buttons" width="200"
alt="Screenshot of a window with two buttons" /> A
[JButton](https://docs.oracle.com/javase/8/docs/api/javax/swing/JButton.html)
is a widget representing something you can click. It can have text
describing its purpose, or an icon. You add a listener object (or more)
to a button. The listener object represents the action to take when the
button is clicked by the user.

By separating the code for the action from the button, we maintain
separation of concerns, and we'll get cleaner code.

When the button is clicked, the GUI system makes sure a certain method
is called on the listener object. The method is defined in the interface
type of the listener, the ActionListener interface, and the listener
object is an object implementing that interface and the only required
method `public void actionPerformed(ActionEvent ae)`.

# Teaching materials

- Introduction to JButton [Swing -
  JButton](\_Media_Swing\_-\_JButton.pdf.md)
- Source code: [Github:
  java-extra-lectures/tree/master/swing/components-examples/jbutton](https://github.com/progund/java-extra-lectures/tree/master/swing/components-examples/jbutton)

## Video

- [Java Swing - JButton 1](https://vimeo.com/249673223)
- [Java Swing - JButton 2](https://vimeo.com/249673270)
- [Java Swing - JButton 3](https://vimeo.com/249673262)
- [Java Swing - JButton 4](https://vimeo.com/249673245)

# Links

## Further reading

- <https://docs.oracle.com/javase/8/docs/api/javax/swing/JButton.html>
- <https://docs.oracle.com/javase/tutorial/uiswing/components/button.html>
- <https://docs.oracle.com/javase/tutorial/uiswing/layout/flow.html>
- <https://docs.oracle.com/javase/tutorial/uiswing/events/intro.html>
- <https://docs.oracle.com/javase/tutorial/uiswing/events/actionlistener.html>

## Where to go next
