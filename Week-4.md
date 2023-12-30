# STRINGS
Strings are defined as an array of characters. The difference between a character array and a string is the string is terminated with a special character ‘\0’.
### How String is represented in Memory?

In C, a string can be referred to either using a character pointer or as a character array. When strings are declared as character arrays, they are stored like other types of arrays in C. For example, if str[] is an auto variable then the string is stored in the stack segment, if it’s a global or static variable then stored in the data segment, etc.

## Applications, Advantages and Disadvantages of String
The String data structure is the backbone of programming languages and the building blocks of communication. String data structures are one of the most fundamental and widely used tools in computer science and programming. They allow for the representation and manipulation of text and character sequences in a variety of ways. The string data structure is a powerful tool that can be used to store and process large amounts of text data, from simple strings to complex sentences, paragraphs, and even entire books. 
It is a sequence of characters that represent text or other forms of data. It is a fundamental data structure that is used in many programming languages to store and manipulate text-based data. In most programming languages, strings are implemented as an array of characters, with each character having a unique index position within the array.
## Applications of String:

* Plagiarism Checker: Strings can be used to find Plagiarism in codes, and contents in a very little amount of time using string matching algorithms. Using this the computer could easily tell us the percentage of code, and text written by any two users matches by how much percent.
* Encoding/Decoding(Cipher Text Generation): Strings can be used for encoding and decoding for the safe transfer of data from sender to receiver to make sure no one in the way of transmission gets to read your data as they could perform both active and passive attacks. The text you transfer as a message gets ciphered at the sender’s end and decoded at the receiver’s end.
* Information Retrieval: String applications help us to retrieve information from unknown data sources( large datasets used as input) along with the help of string matching/retrieval module helps us to retrieve important information.
* Improved Filters For The Approximate Suffix-Prefix Overlap Problem: Strings and its algorithms applications help us to provide improved Filters for the Approximate Suffix-Prefix Overlap Problem. The approximate suffix-prefix overlap problem is to find all pairs of strings from a given set such that a prefix of one string is similar to a suffix of the other.
* Network communication: Strings are used to encode and decode data sent over networks, such as HTTP requests and responses.
* File handling: Strings are used to manipulate file paths and names, and to read and write files.
* Data analysis: Strings can be used to extract meaningful insights from large amounts of text data, such as natural language processing and sentiment analysis.
## Real-Time Application of String:

* Spam Detection: Strings can be used to serve as a spam detection system as the concept of string matching algorithm will be applied here. Spam (unwanted emails) could cause great financial loss. All the spam filters use the concept of string matching to identify and discard the spam.
* Bioinformatics: Strings can be used in the field of Bioinformatics( DNA sequencing). String matching module can be used to solve issues or problems regarding genetic sequences and to find the patterns in DNA.
* Intrusion Detection System: Strings can be used in intrusion detection systems. Packets that contain intrusion related keywords are found by applying string matching algorithms.
* Search Engines: Strings can be used in many search engine techniques. Most of the data are available on the internet in the form of textual data. Due to huge amount of uncategorized text data, it becomes really difficult to search a particular content. Web search engines organize the data and to categorize the data string matching algorithms are used.
## Operations on String:

String provides users with various operations. Some of the important ones are:

* size(): This function is used to find the length of the string.
* substr(): This is used to find a substring of length a particular length starting from a particular index.
* +: This operator is used to concatenate two strings.
* s1.compare(s2): This is used to compare two strings s1 and s2 to find which is lexicographically greater and which one is smaller.
* reverse(): This function is used to reverse a given string. 
* sort(): This function is used to sort the string in lexicographic order. 

## Advantages of String:

* Text Processing: Strings are used to represent text in programming languages. They can be used to manipulate and process text in various ways, such as searching, replacing, parsing, and formatting.
* Data Representation: Strings can be used to represent other data types, such as numbers, dates, and times. For example, you can use a string to represent a date in the format “YYYY-MM-DD”, or a time in the format “HH:MM:SS”.
* Ease of Use: Strings are easy to use and manipulate. They can be concatenated, sliced, and reversed, among other things. They also have a simple and intuitive syntax, making them accessible to programmers of all skill levels.
* Compatibility: Strings are widely used across programming languages, making them a universal data type. This means that strings can be easily transferred between different systems and platforms, making them a reliable and efficient way to communicate and share data.
* Memory Efficiency: Strings are usually stored in a contiguous block of memory, which makes them efficient to allocate and deallocate. This means that they can be used to represent large amounts of data without taking up too much memory.
## Disadvantages of String:

* Memory Consumption: Strings can consume a lot of memory, especially when working with large strings or many strings. This can be a problem in memory-constrained environments, such as embedded systems or mobile devices.
* Immutability: In many programming languages, strings are immutable, meaning that they cannot be changed once they are created. This can be a disadvantage when working with large or complex strings that require frequent modifications, as it can lead to inefficiencies and memory overhead.
* Performance Overhead: String operations can be slower than operations on other data types, especially when working with large or complex strings. This is because string operations often involve copying and reallocating memory, which can be time-consuming.
* Encoding and Decoding Overhead: Strings can have different character encodings, which can lead to overhead when converting between them. This can be a problem when working with data from different sources or when communicating with systems that use different encodings.
* Security Vulnerabilities: Strings can be vulnerable to security vulnerabilities, such as buffer overflows or injection attacks, if not handled properly. This is because strings can be manipulated by attackers to execute arbitrary code or access sensitive data.

## Storage for Strings in C

In C, a string can be referred to either using a character pointer or as a character array. 

Strings as character arrays  


`char str[4] = "GfG"; /*One extra for string terminator*/  
` <br>
`/*    OR    */ 
` <br>
`char str[4] = {‘G’, ‘f’, ‘G’, '\0'}; /* '\0' is string terminator */` <br>
When strings are declared as character arrays, they are stored like other types of arrays in C. For example, if str[] is an auto variable then the string is stored in stack segment, if it’s a global or static variable then stored in data segment, etc.


***
# Basic Operations of String:
### Searching For Characters and Substring in a String : 
_Note: Different languages have different functions, these are wrt Java_ <br>
Strings are a very important aspect from a programming perspective as many questions can be framed out among strings. There arise wide varied sets of concepts and questions that are pivotal to understanding strings. Now over here will be discussing different ways to play with strings where we will be playing with characters with strings and substrings which is a part of input strings with help of inbuilt methods and also by proposing logic listing wide varied ways as follows: 

**Way 1: indexOf(char c)**

It searches the index of specified characters within a given string. It starts searching from the beginning to the end of the string (from left to right) and returns the corresponding index if found otherwise returns -1. 
_Note: If the given string contains multiple occurrences of a specified character then it returns the index of the only first occurrence of the specified character._

**Way 2: lastIndexOf(char c)**

It starts searching backward from the end of the string and returns the index of specified characters whenever it is encountered. 

**Way 3: indexOf(char c, int indexFrom)**

It starts searching forward from the specified index in the string and returns the corresponding index when the specified character is encountered otherwise returns -1. 

_Note: The returned index must be greater than or equal to the specified index_

**Way 4: lastIndexOf(char c, int fromIndex)**

It starts searching backward from the specified index in the string. And returns the corresponding index when the specified character is encountered otherwise returns -1. 

_Note: The returned index must be less than or equal to the specified index._

**Way 5: charAt(int indexNumber)**

Returns the character existing at the specified index, indexNumber in the given string. If the specified index number does not exist in the string, the method throws an unchecked exception, StringIndexOutOfBoundsException. 

**Way 6: Searching Substring in the String**

The methods used for searching a character in the string which are mentioned above can also be used for searching the substring in the string. 

**Way 7: contains(CharSequence seq):** 
It returns true if the string contains the specified sequence of char values otherwise returns false. Its parameters specify the sequence of characters to be searched and throw NullPointerException if seq is null. 

**Way 8: Matching String Start and End**

* boolean startsWith(String str): Returns true if the string str exists at the starting of the given string, else false.
* boolean startsWith(String str, int indexNum): Returns true if the string str exists at the starting of the index indexNum in the given string, else false.
* boolean endsWith(String str): Returns true if the string str exists at the ending of the given string, else false.
### Reverse a String :  
**Reverse String using Stack:**
The idea is to push all the characters of the string in a stack. Then pop the elements of the stack and store it in the initial string from the starting index. Since the stack is based on last in first out, so the string formed will be reverse of the original string.
`def reversebyStack(str):
     
    # using as stack
    stack = []
 
    for i in range(len(str)):
      # Push the charcters into stack
        stack.append(str[i])
     
    for i in range(len(str)):
       # Pop the charcters of stack into the original string.
        str[i] = stack.pop() `
**Reverse String using two pointers:**
The idea is to use two pointers. The left pointer is placed at the beginning of the string and the right pointer is placed at the end of the string. Now swap the characters at left and right pointers, after that left pointer moves forward by 1 step and right pointer moves backward by 1 step. This operation is continued till right pointer is ahead of left pointer.
`def reverseStr(str):
    n = len(str)
 
    i, j = 0, n-1
 
    # Swap character starting from
    # two corners
    # i is the left pointer and j is the right pointer
    while i < j:
        str[i], str[j] = str[j], str[i]
 
        i += 1
        j -= 1`


**Reverse String using Recursion:**
The recursive algorithm to reverse a string works by swapping the first and last characters until the middle of the string is reached. This process is performed through recursive calls, where in each call, characters at positions i and n-i-1 are swapped, and i is incremented. This continues until i reaches n/2, and the string is completely reversed.
`def recursiveReverse(str, i = 0):
    n = len(str)
 
    if i == n // 2:
        return
    # Swap the i and n-i-1 character
    str[i], str[n-i-1] = str[n-i-1], str[i]
     
    # Call Recursive function after incrementing i.
    recursiveReverse(str, i+1)`

**Reverse String using inbuilt method**
Below is the implementation to reverse a string using built-in methods in different programming languages: <br>
`sb = str[::-1]
 `
### Left Rotation and Right Rotation of a String : 
Given a string of size n, write functions to perform the following operations on a string-

1. Left (Or anticlockwise) rotate the given string by d elements (where d <= n)
2. Right (Or clockwise) rotate the given string by d elements (where d <= n).

* **Method#1:** A Simple Solution is to use a temporary string to do rotations. For left rotation, first, copy last n-d characters, then copy first d characters in order to the temporary string. For right rotation, first, copy last d characters, then copy n-d characters. 
Time Complexity: O(N), where N is the size of the given string.
Auxiliary Space: O(1), no extra space is required, so it is a constant.

* **Method#2:** We can use extended string which is double in size of normal string to rotate string. For left rotation, access the extended string from index n to the index len(string) + n. For right rotation, rotate the string left with size-d places. 
Time Complexity: O(N), where N is the size of the given string.
Auxiliary Space: O(n), where N is the size of the given string.

* **Method#3:** Using deque
This approach defines two functions for left and right rotation of a string using the deque data structure from the collections module in Python. The left_rotate_string() function rotates the string s by d positions to the left, while the right_rotate_string() function rotates the string s by d positions to the right. Both functions return the rotated string.

Algorithm
1. Define two functions for left rotation and right rotation.
2. Convert the input string to a deque using the collections module.
3. To perform left rotation, use the rotate() method with a negative rotation point.
4. To perform right rotation, use the rotate() method with a positive rotation point.
5. Convert the deque back to a string using the join() method.
6. Return the rotated string.

Time complexity: O(n), where n is the length of the input string s. This is because the rotation operation requires visiting every character in the string exactly once.
Auxiliary Space: O(n), where n is the length of the input string s. This is because the deque object created from the string requires O(n) space to store all the characters. The join() function also requires O(n) space to concatenate the characters back into a string.

### Sort string of characters : 
Given a string of lowercase characters from ‘a’ – ‘z’. We need to write a program to print the characters of this string in sorted order.

Examples: 

Input : bbccdefbbaa 

Output : aabbbbccdef

Input : geeksforgeeks

Output : eeeefggkkorss

1. A simple approach will be to use sorting algorithms like quick sort or merge sort and sort the input string and print it.

2. An efficient approach will be to observe first that there can be a total of 26 unique characters only. So, we can store the count of occurrences of all the characters from ‘a’ to ‘z’ in a hashed array. The first index of the hashed array will represent character ‘a’, second will represent ‘b’ and so on. Finally, we will simply traverse the hashed array and print the characters from ‘a’ to ‘z’ the number of times they occurred in input string.
### Print the frequency of each character in Alphabetical order : 
Given a string str, the task is to print the frequency of each of the characters of str in alphabetical order.

Example: 

Input: str = “aabccccddd” 

Output: a2b1c4d3 

Approach 1: 

* Create a Map to store the frequency of each of the characters of the given string.
* Iterate through the string and check if the character is present in the map.
* If the character is not present, insert it in the map with 1 as the initial value else increment its frequency by 1.
* Finally, print the frequency of each of the character in alphabetical order.

Recursive approach:

Algorithm:

* Take the string “s” as input and calculate size in n.
* Run a loop from ‘a’ to ‘z’ and call the  “compressString” function for each time  with count = 0 to store the frequency of the letter.
* The  “compressString” function check if counter i>size of the string then return the function else increment the count if character equal to s[i] and call the  “compressString” again with i+1;
* Now check if count is not equal to 0 then print the letter with count.

### Swap characters in a String : 
Given a String S of length N, two integers B and C, the task is to traverse characters starting from the beginning, swapping a character with the character after C places from it, i.e. swap characters at position i and (i + C)%N. Repeat this process B times, advancing one position at a time. Your task is to find the final String after B swaps.

Examples: 

Input : S = "ABCDEFGH", B = 4, C = 3;

Output:  DEFGBCAH

Explanation:

>          after 1st swap: DBCAEFGH
>          after 2nd swap: DECABFGH
>          after 3rd swap: DEFABCGH
>          after 4th swap: DEFGBCAH

**Naive Approach:** 
* For large values of B, the naive approach of looping B times, each time swapping ith character with (i + C)%N-th character will result in high CPU time.
* The trick to solving this problem is to observe the resultant string after every N iterations, where N is the length of the string S.
* Again, if C is greater than or equal to the N, it is effectively equal to the remainder of C divided by N.
* Hereon, let’s consider C to be less than N.

**Efficient Approach: **
* If we observe the string that is formed after every N successive iterations and swaps (let’s call it one full iteration), we can start to get a pattern.
* We can find that the string is divided into two parts: the first part of length C comprising of the first C characters of S, and the second part comprising of the rest of the characters.
* The two parts are rotated by some places. The first part is rotated right by (N % C) places every full iteration.
* The second part is rotated left by C places every full iteration.
* We can calculate the number of full iterations f by dividing B by N.
* So, the first part will be rotated left by ( N % C ) * f . This value can go beyond C and so, it is effectively ( ( N % C ) * f ) % C, i.e. the first part will be rotated by ( ( N % C ) * f ) % C places left.
* The second part will be rotated left by C * f places. Since, this value can go beyond the length of the second part which is ( N – C ), it is effectively ( ( C * f ) % ( N – C ) ), i.e. the second part will be rotated by ( ( C * f ) % ( N – C ) ) places left.
* After f full iterations, there may still be some iterations remaining to complete B iterations. This value is B % N which is less than N. We can follow the naive approach on these remaining iterations after f full iterations to get the resultant string.

### Program to check if two strings are same or not: 
Given two strings, the task is to check if these two strings are identical(same) or not. 
**Brute Force Way:**

The Approach:

Using (==) Operator in C++/Java and using (is) operator in Python.

Approach 2 : (Using two pointer approach)

The problem can be easily solved using two pointer approach. But before using two pointer one basic check that can be performed is the length. As it is very obvious to be same they will contain same length. If both of their length is same then we can perform the 2 pointer technique.

### Concatenating Two Strings in C: 
Given two strings str1 and str2, our task is to concatenate these two strings.

Approach:

* Get the two Strings to be concatenated
* Declare new Strings to store the concatenated String
* Insert the first string into the new string
* Insert the second string in the new string
* Print the concatenated string

Using Recursion Approach:

* The function concatenate_string() will get the strings s and s1.
* if no elements are present in s1 then assign s1 with a null (\0) character.
* else if elements are present then we will add the element of string s1 at the end of the string s and will increase the value of i by 1.
* The function concatenate_string will call itself by passing the modified strings s, s1 as arguments. This function will call itself recursively until no elements are available in s1.

_Note: There are several built-in functions in various languages that can also be used for this._

### Remove all occurrences of a character in a string:
Given a string. Write a program to remove all the occurrences of a character in the string.

* First Approach: The idea is to maintain an index of the resultant string.  
* Second Approach in C++:  We can also use the STL string class and erase function to delete any character at any position using the base addressing (string.begin()).
* Third approach : Using built-in replace() function in Python and Javascript.
* Fourth Approach: Using Recursion
>  Here our recursive function’s base case will be when string length’s become 0. And in the recursive function, if the encountered character is the character that we have to remove then call the recursive function from the next character else store this character in answer and then call the recursive function from the next character.

# Practice questions:
* https://leetcode.com/problems/remove-outermost-parentheses/
* https://leetcode.com/problems/reverse-words-in-a-string/
* https://leetcode.com/problems/largest-odd-number-in-string/
* https://leetcode.com/problems/longest-common-prefix/
* https://leetcode.com/problems/isomorphic-strings/
* https://leetcode.com/problems/rotate-string/
* https://leetcode.com/problems/valid-anagram/#:~:text=Given%20two%20strings%20s%20and,the%20original%20letters%20exactly%20once.&text=Constraints%3A,.length%20%3C%3D%205%20*%2010
* https://leetcode.com/problems/sort-characters-by-frequency/
* https://leetcode.com/problems/maximum-nesting-depth-of-the-parentheses/
* https://leetcode.com/problems/roman-to-integer/
* https://leetcode.com/problems/string-to-integer-atoi/
* https://leetcode.com/problems/longest-palindromic-substring/
* https://leetcode.com/problems/sum-of-beauty-of-all-substrings/
* https://leetcode.com/problems/reverse-words-in-a-string/