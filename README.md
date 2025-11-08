# Two-sum
class Solution:     def twoSum(self, nums, target):         num_map = {}  # stores number: index pairs         for i, num in enumerate(nums):             complement = target - num             if complement in num_map:                 return [num_map[complement], i]             num_map[num] = i         
