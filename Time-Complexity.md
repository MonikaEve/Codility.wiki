# FrogJmp

This is the first lesson I scored 100% initially :-) At first I wanted to solve the challenge with a while loop, but once I have finished coding the solution and started testing it, I realized that it's quite slow for X=1, Y=1000000000 and D=1. Before submitting I changed my solution to get the required amount of jumps mathematically. This is way faster and actually easier. What I've learned:  
* Test the first solution
* Improve it 
* Test again
* Write reusable functions (I finally made my interval and integer checks reusable).   

Test Cases:
* X and D = 1, Y = 1000000000
* X= 1, Y and D = 1000000000
* X=10, Y=99, D=10
* X=10, Y=82, D=30

# PermMissingElement
To be honest: This task confused me quite a bit and I made the following assumptions:  
* if the array is empty [] the function should return 1 
* if the array has one only one element, which is the number 1 then the function should return 2
* if the array has only one element, which is bigger than 1 (I used two in my test case), the function should return 1
* if there is a duplicate value in the array, the function should return 0
* if the values are outside the given interval, the function should return 0
        
Luckily those assumptions were correct. For my first attempt I chose to solve the problem with a loop and XOR operator. After I've done some research I found the mathematical approach, which I find a lot better.   

Test Cases:
* []
* [1]
* [2]
* [0,1]     

Improvement to reusable function:   
The function that checks if every element of an array is in a given interval now uses the Math.min() and Math.max() functions instead of array.Prototype.every();

# Tape Equilibrium
This was going quite well. I initially got 50% because the logic worked, but my performance test failed, because I wrote inefficient and too complicated code. So I calculated the differences between the left and the right side correctly, but I stored all the results in a new array and returned the min value. The fix contains an if statement which checks if the previous smallest difference is bigger than the current one and if it is, the value is overwritten. No useless array. 