# PermCheck
At first I thought "Wow this is easy, I can just recycle the code from the PermMissingElement lesson" and ... a lot of the tests failed... :( So I had to rethink: What are the characteristics of a permutation?
* the smallest value is 1 ("A permutation is a sequence containing each element from 1 to N once, and only once.")
* the biggest value is the same as the array length
* no duplicate numbers
   
I removed the functions to calculate the sums of the array and checked the three conditions listed above with if statements and I got 💯% :-)

# FrogRiverOne
This one was harder to understand than to code... The task is to find out if a given array contains a permutation starting with the number 1 and ending with the number X. To achieve this, I removed the duplicates from the array, removed all values bigger than X and reused the PermCheck function from above to check if the remaining array is a permutation. If true, the function then takes the last element of the mutated array and finds the first occurrence in the original array (indexOf).