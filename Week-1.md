# Setting up Your IDE
[Download VS Code here!](https://code.visualstudio.com/learn/get-started/basics)

## [Outline](https://code.visualstudio.com/learn/get-started/basics#_outline)
* Download and install VS Code.
* Create a new file.
* See an overview of the user interface.
* Install support for your favorite programming language.
* Change your keyboard shortcuts and easily migrate from other editors using keymap extensions.
* Customize your editor with themes.
* Explore VS Code features in the Interactive Editor Playground.

Other IDE you can use:
1. [Atom](https://atom.en.softonic.com/)
2. [Sublime Text](https://www.sublimetext.com/)
3. [PyCharm](https://www.jetbrains.com/pycharm/)
4. [Eclipse](https://www.eclipse.org/downloads/)
# Time Complexity
**What is Time Complexity?**
We can solve a problem using different logic and different codes. Time complexity basically helps to judge different codes and also helps to decide which code is better. In an interview, an interviewer generally judges a code by its time complexity.

Now, the term, time complexity, seems that it is referring to the time taken by a machine to execute a particular code. But in real life, Time complexity does not refer to the time taken by the machine to execute a particular code. 

Let’s understand why we should not judge any code on the basis of the time taken by a machine.
If we run the same code in a low-end machine(e.g. old windows machine) and in a high-end machine(e.g. Latest MacBook), we will observe that two different machines take different amounts of time for the same code. The high-end machine will take lesser time as compared to the low-end machine. 

So, the time taken by a machine can be changed depending on the configuration. That is why we should not compare the two different codes on the basis of the time taken by a machine as the time is dependent on it.

Definition:
The rate at which the time, required to run a code, changes with respect to the input size, is considered the time complexity. Basically, the time complexity of a particular code depends on the given input size, not on the machine used to run the code. <br>
<br>
![Time complexity](https://takeuforward.org/wp-content/uploads/2023/01/Screenshot-2023-01-22-183223.png) <br>
Now, the next question that comes to our mind is how we will represent the time complexity of a code as we are not going to use the standard units like minutes or seconds. Let’s discuss it below:

How we will represent the time complexity of any code:

To represent the time complexity, we generally use the Big O notation. The Big O notation looks like the following: <br>
![Big O](https://takeuforward.org/wp-content/uploads/2023/01/Screenshot-2023-01-22-183353.png)<br>
The time complexity for this code will be nothing but the number of steps, this code will take to be executed. So, if we write this in terms of Big O notation, it will be like O(no. of steps).<br>

![code](https://takeuforward.org/wp-content/uploads/2023/01/Screenshot-2023-01-22-183453.png)<br>
Let’s observe the steps for this code:

1. First, the assigning step(i = 1) will be done.
2.The second step will be the comparison i.e. i <= 5.
3. The third step will be the print statement (i.e. cout << “Raj”;).
4. The fourth step will be the increment(i.e. i++).
5. In the fifth step, the updated value of i will be again checked i.e. the comparison(i <= 5).
6. In the sixth step, the print statement will be executed and so on.
7. This flow will continue until the value of i becomes greater than 5(i.e. 6). In a broader sense, we can observe that the ‘for loop’ will run 5 times and for each time three steps will be surely executed i.e. checking/comparison, printing, and increment. So, the total steps will be 5*3 = 15. And the time complexity in terms of Big O notation will be O(15).

Now, if we write N instead of 5, the number of steps will be then N*3 = 3N and the time complexity will be O(3*N).

But this manual counting process is not feasible for any code. As the ‘for loop’ might run a billion or million times and inside that ‘for loop’, there might be a large no. of operations or some other ‘for loops’ as well. So, we have to find out a better approach to calculate the time complexity of any given code.

Here come the three rules, that we are going to follow while calculating the time complexity:

* We will always calculate the time complexity for the worst-case scenario.
* We will avoid including the constant terms.
* We will also avoid the lower values.

## Other Notations
Apart from the widely used Big O notation, there are several other notations. Among them, the two most common are the Theta notation(θ) and the Omega notation(Ω). The differences are shown in the below table:<br>
![notations](https://takeuforward.org/wp-content/uploads/2023/01/Screenshot-2023-01-22-184041.png)<br>
![graph](https://hyperspec.ai/wp-content/uploads/2023/01/3D7CAC80-4CF0-452A-81D5-8540D3C6C8CB.png) <br>

***

# What is Space Complexity?
The term space complexity generally refers to the memory space that a code uses while being executed. Again space complexity is also dependent on the machine and so we are going to represent the space complexity using the Big O notation instead of using the standard units of memory like MB, GB, etc.

Space complexity generally represents the summation of auxiliary space and the input space. Auxiliary space refers to the space that we use additionally to solve a problem. And input space refers to the space that we use to store the inputs.

Let’s understand this using the following example:<br>
![code](https://takeuforward.org/wp-content/uploads/2023/01/Screenshot-2023-01-22-185032.png) <br>
The variables a and b are used to store the inputs but c refers to the space we are using to solve the problem and c is the auxiliary space. Here the space complexity will be O(3).

Similarly, if we use an array of size n, the space complexity will be O(N).

***


# Basic Syntax
1. [C++](https://www.geeksforgeeks.org/cpp-basic-syntax/)
2. [Java](https://www.tutorialspoint.com/java/java_basic_syntax.htm)
3. [Python](https://www.tutorialspoint.com/python/python_basic_syntax.htm)

### Videos to understand language syntax (Additional)
* [C++](https://www.youtube.com/watch?v=ZzaPdXTrSb8&pp=ygUaYysrIHR1dG9yaWFsIGZvciBiZWdpbm5lcnM%3D)
* [Java](https://www.youtube.com/watch?v=eIrMbAQSU34&pp=ygUbamF2YSB0dXRvcmlhbCBmb3IgYmVnaW5uZXJz)
* [Python](https://www.youtube.com/watch?v=kqtD5dpn9C8&pp=ygUdcHl0aG9uIHR1dG9yaWFsIGZvciBiZWdpbm5lcnM%3D)
### Additional video for Time and Space Complexity:
https://www.youtube.com/watch?v=9TlHvipP5yA&pp=ygUbYWJkdWwgYmFyaSB0aW1lIGNvbXBsZXhpdHkg <br>
https://www.youtube.com/watch?v=FPu9Uld7W-E&pp=ygURc3BhY2UgY29tcGxleGl0eSA%3D <br>
https://www.hackerearth.com/practice/basic-programming/complexity-analysis/time-and-space-complexity/tutorial/
[Resources for STL](https://takeuforward.org/c/c-stl-tutorial-most-frequent-used-stl-containers/)