# Arrays
An array is a collection of items stored at contiguous memory locations. The idea is to store multiple items of the same type together. This makes it easier to calculate the position of each element by simply adding an offset to a base value, i.e., the memory location of the first element of the array (generally denoted by the name of the array).

### Is the array always of a fixed size?

In C language, the array has a fixed size meaning once the size is given to it, it cannot be changed i.e. you can’t shrink it nor can you expand it. The reason was that for expanding if we change the size we can’t be sure ( it’s not possible every time) that we get the next memory location to us for free. The shrinking will not work because the array, when declared, gets memory statically allocated, and thus compiler is the only one that can destroy it. 

## Basic terminologies of array:
<br>
![img](https://lh3.googleusercontent.com/xqWisTnSm05gCYF24akBwy5hIjqxkDHZhmqdAqOy9N6b-HHxBmkhQgnVeGAk4zWbpa4XqY42LNWrSeQMqvu7SRypdvpBNRw_HfQLcLfWA5SC5LboIHg9D5mHNc--cNlPBYxnyt1C)
<br>
Array Index: In an array, elements are identified by their indexes. Array index starts from 0.
Array element: Elements are items stored in an array and can be accessed by their index.
Array Length: The length of an array is determined by the number of elements it can contain. 

Arrays can be declared in various ways in different languages. For better illustration, below are some language-specific array declarations. <br>
`# Python code <br>
arr = [10, 20, 30]  # This array will store integer <br>
arr2 = ['c', 'd', 'e']  # This array will store characters <br>
arr3 = [28.5, 36.5, 40.2]  # This array will store floating elements <br>
`

## Types of arrays: 
There are majorly two types of arrays:

* One-dimensional array (1-D arrays): You can imagine a 1d array as a row, where elements are stored one after another.
* Two-dimensional array: 2-D : They can be considered as an array of arrays or as a matrix consisting of rows and columns.
* Three-dimensional array: A 3-D : contains three dimensions, so it can be considered an array of two-dimensional arrays.

## Types of Array operations:
* Traversal: Traverse through the elements of an array.
* Insertion: Inserting a new element in an array.
* Deletion: Deleting element from the array.
* Searching:  Search for an element in the array.
* Sorting: Maintaining the order of elements in the array.

## Advantages of using Arrays :
* Arrays allow random access to elements. This makes accessing elements by position faster.
* Arrays have better cache locality which makes a pretty big difference in performance.
* Arrays represent multiple data items of the same type using a single name.
* Arrays store multiple data of similar types with the same name.
* Array data structures are used to implement the other data structures like linked lists, stacks, queues, trees, graphs, etc.

## Disadvantages of Array:
* As arrays have a fixed size, once the memory is allocated to them, it cannot be increased or decreased, making it impossible to store extra data if required. An array of fixed size is referred to as a static array. 
* Allocating less memory than required to an array leads to loss of data.
* An array is homogeneous in nature so, a single array cannot store values of different data types. 
* Arrays store data in contiguous memory locations, which makes deletion and insertion very difficult to implement. This problem is overcome by implementing linked lists, which allow elements to be accessed sequentially.  

## Application of Array:
* They are used in the implementation of other data structures such as array lists, heaps, hash tables, vectors, and matrices.
* Database records are usually implemented as arrays.
* It is used in lookup tables by computer.
* It is used for different sorting algorithms such as bubble sort insertion sort, merge sort, and quick sort.

## Video Lectures:
[YouTube Link](https://youtu.be/37E9ckMDdTk?si=_sH2DyCK9atCqf8B)

# Practice Questions
* https://leetcode.com/problems/check-if-array-is-sorted-and-rotated/#:~:text=Input%3A%20nums%20%3D%20%5B2%2C,no%20rotation)%20to%20make%20nums.
* https://leetcode.com/problems/remove-duplicates-from-sorted-array/#:~:text=Input%3A%20nums%20%3D%20%5B0%2C,%2C%203%2C%20and%204%20respectively.
* https://leetcode.com/problems/rotate-array/
* https://leetcode.com/problems/missing-number/
* https://leetcode.com/problems/move-zeroes/
* https://leetcode.com/problems/max-consecutive-ones/
* https://leetcode.com/problems/single-number/
* https://leetcode.com/problems/two-sum/
* https://leetcode.com/problems/sort-colors/
* https://leetcode.com/problems/majority-element/
* https://leetcode.com/problems/maximum-subarray/
* https://leetcode.com/problems/best-time-to-buy-and-sell-stock/
* https://leetcode.com/problems/rearrange-array-elements-by-sign/
* https://leetcode.com/problems/next-permutation/
* https://leetcode.com/problems/longest-consecutive-sequence/solution/
* https://leetcode.com/problems/set-matrix-zeroes/
* https://leetcode.com/problems/rotate-image/
* https://leetcode.com/problems/spiral-matrix/
* https://leetcode.com/problems/subarray-sum-equals-k/
* https://leetcode.com/problems/pascals-triangle/
* https://leetcode.com/problems/majority-element-ii/
* https://leetcode.com/problems/3sum/
* https://leetcode.com/problems/4sum/
* https://www.interviewbit.com/problems/subarray-with-given-xor/
* https://leetcode.com/problems/merge-intervals/
* https://leetcode.com/problems/merge-sorted-array/
* https://leetcode.com/problems/reverse-pairs/
* https://leetcode.com/problems/maximum-product-subarray/
