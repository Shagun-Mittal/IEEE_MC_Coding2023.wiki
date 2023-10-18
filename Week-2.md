# Basic Math
# Number Theory Basics

### Resources
1. [GCD](https://www.geeksforgeeks.org/euclidean-algorithms-basic-and-extended/)
2. https://usaco.guide/gold/divisibility?lang=cpp
3. [Prime Numbers](https://www.geeksforgeeks.org/prime-numbers/)
4. [Sieve Of Eratosthenes](https://www.geeksforgeeks.org/sieve-of-eratosthenes/)
5. [Modular Arithematic](https://usaco.guide/gold/modular?lang=cpp)
1. https://www.geeksforgeeks.org/euclidean-algorithms-basic-and-extended/  (GCD) 
2. https://usaco.guide/gold/divisibility?lang=cpp 
3. https://www.geeksforgeeks.org/prime-numbers/
4. https://www.geeksforgeeks.org/sieve-of-eratosthenes/
5. https://codeforces.com/blog/entry/72527 (Modular Arithmetic)
6. https://www.geeksforgeeks.org/program-for-nth-fibonacci-number/ (Fibonacci)

## Sieve of Eratosthenes
![Sieve of Eratosthenes](https://camo.githubusercontent.com/650c4af76b41a671ed5a29c047dff35c5b550521140ca283a36dbfd665229af5/68747470733a2f2f75706c6f61642e77696b696d656469612e6f72672f77696b6970656469612f636f6d6d6f6e732f622f62392f53696576655f6f665f457261746f737468656e65735f616e696d6174696f6e2e676966)


## Checklist
After going through the resources, make sure you are comfortable with
1. GCD and LCM
2. GCD and LCM (Euclids Algorithm)
3. Checking for Primes
4. Modular Arithmetic basics
5. Sieve of Eratosthenes
6. Modular Arithmetic (Properties and MOD 10^9 + 7) 
7. Fibonacci Numbers (Space and Time Optimized O(N) approach)

# Sorting Techniques

## Selection Sort Algorithm

Problem Statement: Given an array of N integers, write a program to implement the Selection sorting algorithm.

Examples:

Example 1:
Input: N = 6, array[] = {13,46,24,52,20,9}
Output: 9,13,20,24,46,52
Explanation: After sorting the array is: 9, 13, 20, 24, 46, 52

Example 2:
Input: N=5, array[] = {5,4,3,2,1}
Output: 1,2,3,4,5
Explanation: After sorting the array is: 1, 2, 3, 4, 5
Solution
_Don’t jump directly to the solution, try it out yourself first._

Approach:

The algorithm steps are as follows:

* First, we will select the range of the unsorted array using a loop (say i) that indicates the starting index of the range.
* The loop will run forward from 0 to n-1. The value i = 0 means the range is from 0 to n-1, and similarly, i = 1 means the range is from 1 to n-1, and so on.
*  (Initially, the range will be the whole array starting from the first index.)
*  Now, in each iteration, we will select the minimum element from the range of the unsorted array using an inner loop.
*  After that, we will swap the minimum element with the first element of the selected range(in step 1). 
*  Finally, after each iteration, we will find that the array is sorted up to the first index of the range. 
*  Note: Here, after each iteration, the array becomes sorted up to the first index of the range. That is why the starting index of the range increases by 1 after each iteration. This increment is achieved by the outer loop and the starting index is represented by variable i in the following code. And the inner loop(i.e. j) helps to find the minimum element of the range [i…..n-1].

Dry run:

The following dry run will clarify the concepts:

Assume the given array is: {7, 5, 9, 2, 8}

Outer loop iteration 1:
The range will be the whole array starting from the 1st index as this is the first iteration. The minimum element of this range is 2(found using the inner loop).

![sorting](https://takeuforward.org/wp-content/uploads/2023/03/Screenshot-2023-03-13-223901.png) <br>

Outer loop iteration 2:
The range will be from the [2nd index to the last index] as the array is sorted up to the first index. The minimum element of this range is 5(found using the inner loop).

![sort](https://takeuforward.org/wp-content/uploads/2023/03/Screenshot-2023-03-13-224021.png) <br>

Outer loop iteration 3:
The range will be from the [3rd index to the last index]. The minimum element of this range is 7(found using the inner loop).

![sort](https://takeuforward.org/wp-content/uploads/2023/03/Screenshot-2023-03-13-225729.png)

Outer loop iteration 4:
The range will be from the [4th index to the last index]. The minimum element of this range is 8(found using the inner loop).

![img](https://takeuforward.org/wp-content/uploads/2023/03/Screenshot-2023-03-13-225822.png) <br>

So, after 4 iterations(i.e. n-1 iterations where n = size of the array), the given array is sorted.

## Bubble Sort Algorithm

Problem Statement: Given an array of N integers, write a program to implement the Bubble Sorting algorithm.

Examples:

Example 1:
Input: N = 6, array[] = {13,46,24,52,20,9}
Output: 9,13,20,24,46,52
Explanation: After sorting we get 9,13,20,24,46,52


Input: N = 5, array[] = {5,4,3,2,1}
Output: 1,2,3,4,5
Explanation: After sorting we get 1,2,3,4,5

Solution
_Don’t jump directly to the solution, try it out yourself first._

Approach:

The algorithm steps are as follows:

* First, we will select the range of the unsorted array. For that, we will run a loop(say i) that will signify the last index of the selected range. The loop will run backward from index n-1 to 0(where n = size of the array). The value i = n-1 means the range is from 0 to n-1, and similarly, i = n-2 means the range is from 0 to n-2, and so on.
* Within the loop, we will run another loop(say j, runs from 0 to i-1 though the range is from 0 to i) to push the maximum element to the last index of the selected range, by repeatedly swapping adjacent elements.
* Basically, we will swap adjacent elements(if arr[j] > arr[j+1]) until the maximum element of the range reaches the end.
* Thus, after each iteration, the last part of the array will become sorted. Like: after the first iteration, the array up to the last index will be sorted, and after the second iteration, the array up to the second last index will be sorted, and so on.
* After (n-1) iteration, the whole array will be sorted.
* Note: Here, after each iteration, the array becomes sorted up to the last index of the range. That is why the last index of the range decreases by 1 after each iteration. This decrement is achieved by the outer loop and the last index is represented by variable i in the following code. And the inner loop(i.e. j) helps to push the maximum element of range [0….i] to the last index(i.e. index i).

Dry Run:

Iteration 1:
![img](https://lh6.googleusercontent.com/oM3nMhm5vEofXCV_aV1JH1PIQEhmYLgTUGqWNtb0KRGAe_YN0D8XHtNIA9SBYCDzjrMzUXjgwroBDvRPeEpeSwfOYcvxmNCgxPO8D91O4tyAX8zE6mTPpZxH31NR-xr-SsDCUtek) <br>

Iteration 2:
![img](https://lh4.googleusercontent.com/LHJEryke4hIsjf2u3Mefyo7_MU7HxX3qcCgxYiTyGVaL8c1n1jU9lIOlTazZxNbNa4bUIIM_NAAFYt5iWFqDL1Y1JEOEgymIlvH7b4yMt7BSUcWrsya1hsCPS1dFDmyHw6rG2_SH) <br>

Iteration 3:
![img](https://lh3.googleusercontent.com/VmYabkBnLRYPfarWlQ7pTFHbI5ODTqZ2TdMTx6H2sgHgyEwI7EC9YKvf36qGbKPkQ2qm4hVUHYlnw8T4YLyNFgqtqAozZuOaCWkV5Ye5WN-tS_fVgZ2j6EzbewtHuKhmKZ8jUKt6) <br>

Iteration 4:
![img](https://lh3.googleusercontent.com/Juw-bqmSz6H85bDRedC7l5SppP0DOsTDpyOj7t5xYJGj_WLDWMe3NneyEzNg5HPIZBsj3Ve2f7lb4KpdjM4cKfaGuwKE3-jLMtJY5a75oOaZsJq39cLjPCoquvjqyar24QIhj6T9) <br>

Iteration 5:
![img](https://lh3.googleusercontent.com/i72GuG_M25X940lzQHlFx3zSMR8R-jWoYvsIOc-hGCvd9bW8Ch4q2JW3edrQ3t1BN-wkLPXlRsjBuHurWmMPPge9vUSp58yPT4b32POGQ6B3qVv1l6WWanPQu2222QGbtcm-Cvxr) <br>

## Insertion Sort Algorithm
Problem Statement: Given an array of N integers, write a program to implement the Insertion sorting algorithm.

Examples:

Example 1:
Input: N = 6, array[] = {13,46,24,52,20,9}
Output: 9,13,20,24,46,52
Explanation: 
After sorting the array is: 9,13,20,24,46,52


Example 2:
Input: N=5, array[] = {5,4,3,2,1}
Output: 1,2,3,4,5
Explanation: After sorting the array is: 1,2,3,4,5
Solution
_Don’t jump directly to the solution, try it out yourself first._

Approach: 

* Select an element in each iteration from the unsorted array(using a loop).
* Place it in its corresponding position in the sorted part and shift the remaining elements accordingly (using an inner loop and swapping).
* The “inner while loop” basically shifts the elements using swapping.
Dry Run:

The purple color represents the unsorted array.
The yellow color represents the current element that needs to be placed in the appropriate position.
The green color represents the sorted array.
Outer loop iteration 1(selected index i = 0): The element at index i=0 is 13 and there is no other element on the left of 13. So, currently, the subarray up to the first index is sorted as it contains only element 13.<br>

![img](https://takeuforward.org/wp-content/uploads/2023/03/Screenshot-2023-03-14-141316.png) <br>
Outer loop iteration 2(selected index i = 1):

The selected element at index i=1 is 46. Now, we will try to move leftwards and put 46 in its correct position. Here, 46 > 13 and so 46 is already in its correct position. Now, the subarray up to the second index is sorted.<br>
![img](https://takeuforward.org/wp-content/uploads/2023/03/Screenshot-2023-03-14-141418.png) <br>

Outer loop iteration 3(selected index i = 2):

The selected element at index i=2 is 24. Now, we will try to move leftwards and put 24 in its correct position. Here, the correct position for 24 will be index 1. So, we will insert 24 in between 13 and 46. We will do it by swapping 24 and 46. Now, the subarray up to the third index is sorted.<br>
![img](https://takeuforward.org/wp-content/uploads/2023/03/Screenshot-2023-03-14-141514.png) <br>

Outer loop iteration 4(selected index i = 3):

The selected element at index i=3 is 52. Now, we will try to move leftwards and put 52 in its correct position. Here, the correct position for 52 will be index 3. So, we need not swap anything. Now, the subarray up to the fourth index is sorted.<br>

![img](https://takeuforward.org/wp-content/uploads/2023/03/Screenshot-2023-03-14-141606.png) <br>

Outer loop iteration 5(selected index i = 4):

The selected element at index i=4 is 20. Now, we will try to move leftwards and put 20 in its correct position. Here, the correct position for 20 will be index 1. So, we need to swap adjacent elements until 20 reaches index 1. Now, the subarray up to the fifth index is sorted.<br>
![img](https://takeuforward.org/wp-content/uploads/2023/03/Screenshot-2023-03-14-141708.png) <br>

Outer loop iteration 6(selected index i = 5):

The selected element at index i=5 is 9. Now, we will try to move leftwards and put 9 in its correct position. Here, the correct position for 9 will be index 0. So, we need to swap adjacent elements until 9 reaches index 0. Now, the whole array is sorted.<br>
![img](https://takeuforward.org/wp-content/uploads/2023/03/Screenshot-2023-03-14-142052.png) <br>

## Merge Sort Algorithm
Problem:  Given an array of size n, sort the array using Merge Sort.

Examples:

Example 1:
Input: N=5, arr[]={4,2,1,6,7}
Output: 1,2,4,6,7,


Example 2:
Input: N=7,arr[]={3,2,8,5,1,4,23}
Output: 1,2,3,4,5,8,23
Solution
_Don’t jump directly to the solution, try it out yourself first._

Solution : 

Intuition: 

Merge Sort is a divide and conquers algorithm, it divides the given array into equal parts and then merges the 2 sorted parts. 
There are 2 main functions :
merge(): This function is used to merge the 2 halves of the array. It assumes that both parts of the array are sorted and merges both of them.
mergeSort(): This function divides the array into 2 parts. low to mid and mid+1 to high where,
 low = leftmost index of the array
 high = rightmost index of the array
 mid = Middle index of the array 
We recursively split the array, and go from top-down until all sub-arrays size becomes 1.
Approach : 

Approach:

* We will be creating 2 functions mergeSort() and merge().
* mergeSort(arr[], low, high):
* In order to implement merge sort we need to first divide the given array into two halves. Now, if we carefully observe, we need not divide the array and create a separate array, but we will divide the array’s range into halves every time. For example, the given range of the array is 0 to 4(0-based indexing). Now on the first go, we will divide the range into half like (0+4)/2 = 2. So, the range of the left half will be 0 to 2 and for the right half, the range will be 3 to 4. Similarly, if the given range is low to high, the range for the two halves will be low to mid and mid+1 to high, where mid = (low+high)/2. This process will continue until the range size becomes.
* So, in mergeSort(), we will divide the array around the middle index(rather than creating a separate array) by making the recursive call :
* 1. mergeSort(arr,low,mid)   [Left half of the array]
* 2. mergeSort(arr,mid+1,high)  [Right half of the array]
* where low = leftmost index of the array, high = rightmost index of the array, and mid = middle index of the array.
* Now, in order to complete the recursive function, we need to write the base case as well. We know from step 2.1, that our recursion ends when the array has only 1 element left. So, the leftmost index, low, and the rightmost index high become the same as they are pointing to a single element.
* Base Case: if(low >= high) return;

merge(arr[], low, mid, high):
* In the merge function, we will use a temp array to store the elements of the two sorted arrays after merging. Here, the range of the left array is low to mid and the range for the right half is mid+1 to high.
* Now we will take two pointers left and right, where left starts from low and right starts from mid+1.
* Using a while loop( while(left <= mid && right <= high)), we will select two elements, one from each half, and will consider the smallest one among the two. Then, we will insert the smallest element in the temp array.
* After that, the left-out elements in both halves will be copied as it is into the temp array.
* Now, we will just transfer the elements of the temp array to the range low to high in the original array.

## Recursive Bubble Sort Algorithm
Problem Statement: Given an array of N integers, write a program to implement the Recursive Bubble Sort algorithm.

Examples:

Example 1:
Input: N = 6, array[] = {13,46,24,52,20,9}
Output: 9,13,20,24,46,52
Explanation: After sorting we get 9,13,20,24,46,52

Example 2:
Input: N = 5, array[] = {5,4,3,2,1}
Output: 1,2,3,4,5
Explanation: After sorting we get 1,2,3,4,5
Solution
_Don’t jump directly to the solution, try it out yourself first._

Solution:
We will solve this problem using recursion instead of using the loop.

Approach: 
* In the iterative method, we usually select a range(using a loop), and for each range, we repeatedly swap(using another loop) the adjacent elements(if arr[i] > arr[i+1]) until the maximum element in that range reaches the end.

* The flow of the algorithm goes like this: in the first iteration, we select the range 0 to n-1 and swap adjacent elements(if arr[i] > arr[i+1]) until the maximum element reaches the (n-1)th index. Similarly, in the second iteration, the second maximum element reaches the (n-2)th index. So, the sorting basically occurs in the backward direction.  After (n-1) such iterations we get the sorted array.

* Now, in the recursive approach, we will just select the range recursively instead of using any loop. This is the only change we will do the recursive bubble sort algorithm and the rest of the part will be completely the same as it was in the case of iterative bubble sort.

The approach will be the following:

* First, call the recursive function with the given array and the range of n(size of the array).
* Inside that recursive function, repeatedly swap 2 adjacent elements if arr[j] > arr[j+1].
* Here, the maximum element of the unsorted array reaches the end of the unsorted array after each recursive call.
* Each time after step 2, call the recursion again decreasing the range by 1.
* The recursion will continue until the range(i.e. the size) of the array is reduced to 1.
* Base Case: if(n == 1) return;

## Recursive Insertion Sort Algorithm
Problem Statement: Given an array of N integers, write a program to implement the Recursive Insertion Sort algorithm.

Examples:

Example 1:
Input: N = 6, array[] = {13,46,24,52,20,9}
Output: 9,13,20,24,46,52
Explanation: After sorting we get 9,13,20,24,46,52

Example 2:
Input: N = 5, array[] = {5,4,3,2,1}
Output: 1,2,3,4,5
Explanation: After sorting we get 1,2,3,4,5
Solution
_Don’t jump directly to the solution, try it out yourself first._

Solution:
We will solve this problem using recursion instead of using the loop.

Approach: 
In the iterative method, we did the following:

* Take an element from the unsorted array(using an outer loop).
* Place it in its corresponding position in the sorted part(using an inner loop).
* Shift the remaining elements accordingly.
* Now, in the recursive approach, we will just select the element recursively instead of using any loop. This is the only change we will do the recursive insertion sort algorithm and the rest of the part will be completely the same as it was in the case of iterative insertion sort.

The approach will be the following:

* First, call the recursive function with the given array, the size of the array, and the index of the selected element(let’s say i).
* Inside that recursive function, take the element at index i from the unsorted array.
* Then, place the element in its corresponding position in the sorted part(using swapping).
* After that, Shift the remaining elements accordingly.
* Finally, call the recursion increasing the index(i) by 1.
* The recursion will continue until the index reaches n(i.e. All the elements are covered).
* Base Case: if(i == n) return;

## Quick Sort Algorithm
Problem Statement:  Given an array of n integers, sort the array using the Quicksort method.

Examples:

Example 1:
Input:  N = 5  , Arr[] = {4,1,7,9,3}
Output: 1 3 4 7 9 

Explanation: After sorting the array becomes 1, 3, 4, 7, 9

Example 2:
Input: N = 8 , Arr[] = {4,6,2,5,7,9,1,3}
Output: 1 2 3 4 5 6 7 9
Explanation: After sorting the array becomes 1, 3, 4, 7, 9
Solution

Intuition:

Quick Sort is a divide-and-conquer algorithm like the Merge Sort. But unlike Merge sort, this algorithm does not use any extra array for sorting(though it uses an auxiliary stack space). So, from that perspective, Quick sort is slightly better than Merge sort.

This algorithm is basically a repetition of two simple steps that are the following:

* Pick a pivot and place it in its correct place in the sorted array.
* Shift smaller elements(i.e. Smaller than the pivot) on the left of the pivot and larger ones to the right.
* Now, let’s discuss the steps in detail considering the array {4,6,2,5,7,9,1,3}:

Step 1: The first thing is to choose the pivot. A pivot is basically a chosen element of the given array. The element or the pivot can be chosen by our choice. So, in an array a pivot can be any of the following:

* The first element of the array
* The last element of the array
* Median of array
* Any Random element of the array
* After choosing the pivot(i.e. the element), we should place it in its correct position(i.e. The place it should be after the array gets sorted) in the array. For example, if the given array is {4,6,2,5,7,9,1,3}, the correct position of 4 will be the 4th position.

Note: Here in this tutorial, we have chosen the first element as our pivot. You can choose any element as per your choice.

Step 2: In step 2, we will shift the smaller elements(i.e. Smaller than the pivot) to the left of the pivot and the larger ones to the right of the pivot. In the example, if the chosen pivot is 4, after performing step 2 the array will look like: {3, 2, 1, 4, 6, 5, 7, 9}. 

From the explanation, we can see that after completing the steps, pivot 4 is in its correct position with the left and right subarray unsorted. Now we will apply these two steps on the left subarray and the right subarray recursively. And we will continue this process until the size of the unsorted part becomes 1(as an array with a single element is always sorted).

So, from the above intuition, we can get a clear idea that we are going to use recursion in this algorithm.

To summarize, the main intention of this process is to place the pivot, after each recursion call, at its final position, where the pivot should be in the final sorted array.

Approach:

Now, let’s understand how we are going to implement the logic of the above steps. In the intuition, we have seen that the given array should be broken down into subarrays. But while implementing, we are not going to break down and create any new arrays. Instead, we will specify the range of the subarrays using two indices or pointers(i.e. low pointer and high pointer) each time while breaking down the array.

The algorithm steps are the following for the quickSort() function:

* Initially, the low points to the first index and the high points to the last index(as the range is n i.e. the size of the array). 
* After that, we will get the index(where the pivot should be placed after sorting) while shifting the smaller elements on the left and the larger ones on the right using a partition() function discussed later.
* Now, this index can be called the partition index as it creates a partition between the left and the right unsorted subarrays.
* After placing the pivot in the partition index(within the partition() function specified), we need to call the function quickSort() for the left and the right subarray recursively. So, the range of the left subarray will be [low to (partition index – 1)] and the range of the right subarray will be [(partition index + 1) to high]. 
* This is how the recursion will continue until the range becomes 1.


# Week-2 problems 
1. https://www.codechef.com/problems/CRDGAME3
2. http://codeforces.com/problemset/problem/233/A
3. https://www.codechef.com/problems/CRDGAME3
4. http://codeforces.com/problemset/problem/233/A
5. https://leetcode.com/explore/learn/card/sorting/
6. https://leetcode.com/problems/how-many-numbers-are-smaller-than-the-current-number/
7. https://leetcode.com/problems/sort-the-students-by-their-kth-score/
8. https://leetcode.com/problems/sorting-the-sentence/
9. https://leetcode.com/problems/delete-greatest-value-in-each-row/
10. https://leetcode.com/problems/reducing-dishes/
11. https://leetcode.com/problems/earliest-possible-day-of-full-bloom/
12. https://leetcode.com/problems/find-players-with-zero-or-one-losses/
13. https://leetcode.com/problems/sort-characters-by-frequency/
14. https://leetcode.com/problems/divide-two-integers/
15. https://leetcode.com/problems/count-collisions-of-monkeys-on-a-polygon/
16. https://leetcode.com/problems/minimum-operations-to-make-array-equal-ii/
17. https://leetcode.com/problems/prime-in-diagonal/
18. https://leetcode.com/problems/ugly-number/
19. https://leetcode.com/problems/pass-the-pillow/
20. https://leetcode.com/problems/climbing-stairs/