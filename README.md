# climbing-stairs
class Solution(object):     def climbStairs(self, n):         if n &lt;= 2:             return n          # Start from step 3 up to n using dynamic programming         first, second = 1, 2         for _ in range(3, n + 1):             third = first + second             first, second = second, third          return second 
