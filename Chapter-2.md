Chapter 2:

Basic if statements:

fn main() {
    let x = 42;
    if x < 42 {
        println!("less than 42");
    } else if x == 42 {
        println!("is 42");
    } else {
        println!("greater than 42");
    }
}

This checks if the value is greater, lower or equal to x

All your usual relational and logical operators still work: ==, !=, <, >, <=, >=, !, ||, &&.


Using loop{} will constantly loop whatever you put inside the curly brackets until you use the break; keyword

Using while lets you put a condition in front of the loop

fn main() {
    let mut x = 0;
    while x != 42 {
        x += 1;
       println!("{}", x);
    }
}

OutPut:
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32
33
34
35
36
37
38
39
40
41
42


For loops:

fn main() {
    for x in 0..5 {
        println!("{}", x);
    }
}

Output:
0
1
2
3
4

If you want it to count till 5 use 0..=5 instead of 0..5

[Match](https://tourofrust.com/18_en.html)

fn main() {
    let x = 42;

    match x {
        0 => {
            println!("found zero");
        }
        // we can match against multiple values
        1 | 2 => {
            println!("found 1 or 2!");
        }
        // we can match against ranges
        3..=9 => {
            println!("found a number 3 to 9 inclusively");
        }
        // we can bind the matched number to a variable
        matched_num @ 10..=100 => {
            println!("found {} number between 10 to 100!", matched_num);
        }
        // this is the default match that must exist if not all cases are handled
        _ => {
            println!("found something else!");
        }
    }
}

This is the same as the case switch statement
