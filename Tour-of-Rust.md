Tour of Rust is the website were I will first start learning rust. It can be used in a webbrowser.

I am programming everything in pycharm.

## what i learned:

* Chapter 1 https://tourofrust.com/chapter_1_en.html

https://tourofrust.com/02_en.html

What I learned:

rust needs a main function:

fn main(){
This is were all of your code should go
}

You can't code outside here! For now :wink:

println!("text");

Above is the way to print to the console

First challenge:

Write Hello World Program:

fn main() {
   println!("Hello World");
}

Next step:

[Variables](https://tourofrust.com/03_en.html)

To make a variable you need to do 4 things:

1. Use the keyword 'let' before you do anything
2. Give the variable a name
3. Tell rust what type of variable this is
4. Give it a value

Like this:

let x:i32 = 7;

This makes a 32 bit integer. This means it can be anywhere from -2147483648 to 2147483647

You can have a 8 bit 16 bit 32 bit 64 bit and 128 bit

If you are sure that your number is not going in to the negative numbers you can use the a 'u' instead of the i and it will take up less storage. If you want to make a decimal use 'f'.

You also want to keep all of your variables in snake_case.

If you try changing a variable you will need to use the let keyword again:

let x:i32 = 64;
let x:i32 = 128;

You can bypass this by using the 'mut' keyword

let mut x:i32 = 64;

x = 128;

Lets talk [data types](https://tourofrust.com/05_en.html): 

The data types that we have not covered yet are:
bools
strings
arrays and tuples

an example:

let boolean = true;

let t = (13, false);

let sentence = "hello world!";

let array = [1,2,3]

Notice how these four special types you don't need a keyletter like u, i or f


[Conversion](https://tourofrust.com/06_en.html)

When you add to variables together like this:

let x:i32 = 56

let y:i32 = 76

let b = x + y

and x and y have a different value you can use the 'as' keyword to convert them


let x:i8 = 56

let y:i32 = 76

let b = x as i32 + y

Constants:

Constants are variables that never change. These are written in SCREAMING_SNAKE_CASE

const PI: f32 = 3.14159;

This is how you define them

More to [arrays](https://tourofrust.com/08_en.html)

Printing out an array:

fn main() {
    let nums: [i32; 3] = [1, 2, 3];
    println!("{:?}", nums);
}

Output:

[1,2,3]

If you use :#? instead of :?

It will print out:

[

   1
   2
   3

]

If you want to print out one value in an array you can do this like so:

println!("{}", nums[1]);

[Functions](https://tourofrust.com/09_en.html)

fn add(x: i32, y: i32) -> i32 {
    return x + y;
}

This is an example of a function

In the brakets you can specify what type of parameters you want in your function. Then with this array -> you can specify what this function will be returning.

These functions are coded outside of the main function and then you can call them in the main function like this:

fn add(x: i32, y: i32) -> i32 {
    return x + y;
}

fn main() {
    println!("{}", add(42, 13));
}

[Multiple Return Values](https://tourofrust.com/10_en.html)

You can also return a tuple like this:

fn swap(x: i32, y: i32) -> (i32, i32) {
    return (y, x);
}

fn main() {
    // return a tuple of return values
    let result = swap(123, 321);
    println!("{} {}", result.0, result.1);

    // destructure the tuple into two variables names
    let (a, b) = swap(result.0, result.1);
    println!("{} {}", a, b);
}

This function swapes the two numbers in your tuple .

[Returning Nothing](https://tourofrust.com/11_en.html)

You can return nothing in two ways:

Number 1:
fn make_nothing2() {
    // this function will return () if nothing is specified to return
}

Number 2:
fn make_nothing() -> () {
    return ();
}


They will both return this: ()


















