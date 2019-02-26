# PermCheck
At first I thought "Wow this is easy, I can just recycle the code from the PermMissingElement lesson" and ... a lot of the tests failed... :( So I had to rethink: What are the characteristics of a permutation?
* the smallest value is 1 ("A permutation is a sequence containing each element from 1 to N once, and only once.")
* the biggest value is the same as the array length
* no duplicate numbers
   
I removed the functions to calculate the sums of the array and checked the three conditions listed above with if statements and I got 💯% :-)

# FrogRiverOne
This one was harder to understand than to code... The task is to find out if a given array contains a permutation starting with the number 1 and ending with the number X. To achieve this, I removed the duplicates from the array, removed all values bigger than X and reused the PermCheck function from above to check if the remaining array is a permutation. If true, the function then takes the last element of the mutated array and finds the first occurrence in the original array (indexOf).

# Missing Integer
First I removed all the unnecessary entries from the array, which are all duplicates and negative values. Then I checked for the following conditions:
* are there only negative values in the original array? => mutated array.length === 0
* is the smallest value bigger than 1?   

The two cases above return 1, because one is the smallest missing integer.    
The third check is if the mutated array consists of only consecutive numbers. If so the function returns the next biggest number.    
If not another function (findSmallestInt) is called to find the missing integer recursively. I remembered the logic on "how to find an entry in a telephone book" from university and I applied it to this problem. So the function splits the array in 2 and checks the first half of the array for missing numbers. If a number is missing the first half is divided again and checked for missing numbers again until the missing numbers is found. If there is no missing number in the first half, the second half is checked.        
Missing Number check: I checked if the numbers are consecutive and if not then there must be a number missing, so the missing number check is if(consNumCheck === false)