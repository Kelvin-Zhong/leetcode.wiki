#### Search Insertion Position
这题最重要在于 ```min(l, r) + 1```, 因为我用的条件是 ```l <= r``` ，因为 ```r = nums.size() - 1```
```cpp
    int searchInsert(vector<int>& nums, int target) {
        int l = 0, r = nums.size() - 1;
        while (l <= r) {
            int mid = (l + r) / 2;
            if (nums[mid] == target)
                return mid;
            if (nums[mid] > target)
                r = mid - 1;
            if (nums[mid] < target)
                l = mid + 1;
        }
        return min(l, r) + 1;
    }
```