# OddOccurencesInArray  
For this lesson I applied the lessons learned from the previous one and started with comments and with fringe cases. However I did not get 100% initially. My code performed poorly on the performance test. I used a foreach loop in combination with if statements. At first I thought that looping through the array was the problem, so I did some research on loops and found out that:
* for loops are the fastest loops
* for, while or foreach loops should be used, if the original array is manipulated
* the map function should be used if a copy of the original array will be used later on
* the reduce function returns a single value after it iterated through all elements

In this case I need the odd occurrence (a single value) in an array full of pairs and one odd occurrence. So using the reduce function and returning the accumulator value it created should be perfectly fine. But how can I find the odd occurrence? I did some research on that and found a python solution using the XOR operator. Luckily I read earlier that Javascript supports bitwise operators, so my search was done. The reduce function with a XOR operator did the job.     
[XOR - Bitwise Operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Bitwise_Operators#(Bitwise_NOT))      
[Reduce function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/Reduce)
