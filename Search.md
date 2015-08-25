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

#### Search Range Index
```cpp
    vector<int> searchRange(vector<int>& nums, int target) {
        vector<int> ret;
        ret.push_back(-1);
        ret.push_back(-1);
        
        // search left range
        int l = 0, r = nums.size() - 1;
        while (l <= r) {
            int mid = (l + r) / 2;
            if (nums[mid] < target) {
                l = mid + 1;
            } else {
                r = mid - 1;
            }
        }
        int left = r + 1;
        
        // search right range
        l = 0, r = nums.size() - 1;
        while (l <= r) {
            int mid = (l + r) / 2;
            if (nums[mid] > target) {
                r = mid - 1;
            } else {
                l = mid + 1;
            }
        }
        int right = l - 1;
        
        if (left > right) {
            return ret;
        }
        ret[0] = left;
        ret[1] = right;
        return ret;
    }
```

#### Search 2d matrix
这题关键在于找到row
```cpp
    bool searchMatrix(vector<vector<int>>& matrix, int target) {
        if (matrix.size() == 0 || matrix[0].size() == 0)
            return false;
        if (matrix[0][0] > target) {
            return false;
        }
        int l = 0, r = matrix.size() - 1;
        while (l <= r) {
            int mid = (l + r) / 2;
            if (matrix[mid][0] == target) {
                return true;
            } else if (matrix[mid][0] < target) {
                l = mid + 1;
            } else {
                r = mid - 1;
            }
        }
        int row = l - 1;
        
        l = 0, r = matrix[0].size() - 1;
        while (l <= r) {
            int mid = (l + r) / 2;
            if (matrix[row][mid] == target) {
                return true;
            } else if (matrix[row][mid] > target) {
                r = mid - 1;
            } else {
                l = mid + 1;
            }
        }
        return false;
    }
```

#### Search rotated array
```cpp
   int search(vector<int>& nums, int target) {
        int l = 0, r = nums.size() - 1;
        while (l <= r) {
            int mid = (l + r) / 2;
            if (nums[mid] == target) {
                return mid;
            }
            // 如果在左半边
            if (nums[mid] >= nums[0]) {
                if (nums[mid] < target || target < nums[0]) {
                    l = mid + 1;
                } else {
                    r = mid - 1;
                }
            } else {
                //注意这里的target 是>= 不只是>
                if (nums[mid] > target || target >= nums[0]) {
                    r = mid - 1;
                } else {
                    l = mid + 1;
                }
            }
        }
        return -1;
    }
```
#### duplicate的情况
这时候还是用nums[l], target, nums[mid]来判断才行
```cpp
    bool search(vector<int>& nums, int target) {
        int l = 0, r = nums.size() - 1;
        while (l <= r) {
            int mid = (l + r) / 2;
            if (nums[mid] == target) {
                return true;
            }
            //这时候要和nums[l]判断
            if (nums[mid] > nums[l]) {
                if (nums[mid] < target || target < nums[l]) {
                    l = mid + 1;
                } else {
                    r = mid - 1;
                }
            } else if (nums[mid] < nums[l]) {
                if (nums[mid] > target || target >= nums[l]) {
                    r = mid - 1;
                } else {
                    l = mid + 1;
                }
            } else {
                l ++;
            }
        }
        return false;
    }
```