> This is an old page. There will be new pages for Lesson 1.

Welcome to Ruby! Ruby is an Object-Oriented Programming language, also known as an OOP language. That means that everything is considered an object. To get started, please clone our repository with Git using this command.

`git clone https://github.com/TreasureValleyMakerspace/ruby-crash-course.git`

For this lesson, please open the `Lesson-1` folder.

# Lesson 1a: Get Started
Let's start with the basics. Please open `Lesson 1a.rb` in your editor. We like [Atom](http://atom.io). You will see the following code:
````ruby
print "Hello, World!"
````
This is a simple program. It is complete! You may try this in your interpreter. `print` is a method in Ruby that `print`s "Hello, World!" to your console.

Now, try replacing the text that is inside the quotes with your name. Run the program again. It should now print your name.

Congratulations!!! You just wrote your first program in Ruby (sort of)!
> **Challenge**

> Replace line 1 with `puts "I am learning Ruby."`

> **Note** `puts`  is another method. It `print`s, then makes a new line. You should use `puts` more often.

# Lesson 1b: Variables

Variables store data. Variables can be referenced by most any name. You get to chose it! Avoid names that start with capitals (explanation will be made later). Variable names can't contain spaces, or else Ruby will get confused.

Open `Lesson 1b.rb` in your editor. The code will look like this:
````ruby
my_variable = "Joseph"
my_integer = 21
my_boolean = true
````
Can you tell what the syntax for a variable is? If not, here it is.
````ruby
name = 3
````
There are three parts of the syntax.
* Variable name -- This is noted as `name` in the example syntax.
* Assignment operator -- This is simply an equal sign or a `=`.
* Value -- This is what belongs to the variable. It can be many types of data.

> **Challenge**

> On line 4, create a variable called `my_float` and set it equal to anything you wish. Make sure you use quotes if it is a string (words).

# Lesson 1c: Math

Ruby is capable of doing math.