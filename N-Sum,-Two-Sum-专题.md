####未完成

#### Two Sum
##### hash map 做法：
````cpp
    vector<int> twoSum(vector<int>& nums, int target) {
        unordered_map<int, int> table;
        vector<int> ret;
        for (int i = 0; i < nums.size(); i ++) {
            if ( table.find(target - nums[i]) != table.end()) {
                ret.push_back(table[target - nums[i]] + 1);
                ret.push_back(i + 1);
                return ret;
            }
            table[nums[i]] = i;
        }
        return ret;
    }
````
这题其实也可以作为用双指针的范例, 但是因为返回的要是index不是数值，所以效果不好。
    
#### 3 sum
for 循环，对每一个数字用一次双指针
注意的是 这个的位置
```cpp
if(i != 0 && nums[i] == nums[i-1])
    continue;
```
还有 这个的摆放位置
```cpp
                    l ++;
                    r --;
                    while (l <= k - 1 && nums[l-1] == nums[l])
                        l ++;
                    while (r >= 1 && nums[r+1] == nums[r])
                        r --;
```
```cpp
    vector<vector<int>> threeSum(vector<int>& nums) {
        vector<vector<int>> ret;
        sort(nums.begin(), nums.end());
        int k = nums.size();
        for (int i = 0; i < k - 2; i ++) {
            if(i != 0 && nums[i] == nums[i-1])
                continue;
            int l = i + 1, r = k - 1; 
            int target = -nums[i];
            while (l < r) {
                int tmp_sum = nums[l] + nums[r];
                if (tmp_sum == target) {
                    vector<int> sum_v;
                    sum_v.push_back(nums[i]);
                    sum_v.push_back(nums[l]);
                    sum_v.push_back(nums[r]);
                    ret.push_back(sum_v);
                    l ++;
                    r --;
                    while (l <= k - 1 && nums[l-1] == nums[l])
                        l ++;
                    while (r >= 1 && nums[r+1] == nums[r])
                        r --;
                } else if (tmp_sum < target) {
                    l ++;
                } else {
                    r --;
                }
            }
        }
        return ret;
    }
```

#### 3 sum closest
这题关键在于别想复杂， 如下：
之前想得太复杂了，其实就和其他sum一样的
```cpp
                if (t_sum >= target) {
                    r --;
                } else {
                    l ++;
                }

```
```cpp
    int threeSumClosest(vector<int>& nums, int target) {
        sort(nums.begin(), nums.end());
        int min_gap = INT_MAX;
        int ret = 0;
        int size = nums.size();
        for (int i = 0; i < size - 2; i ++) {
            if (i != 0 && nums[i-1] == nums[i])
                continue;
            int l = i + 1, r = size - 1;
            while (l < r) {
                int t_sum = nums[i] + nums[l] + nums[r];
                if (abs(t_sum - target) < min_gap) {
                    min_gap = abs(t_sum - target);
                    ret = t_sum;
                }
                if (t_sum >= target) {
                    r --;
                } else {
                    l ++;
                }
            }
        }
        return ret;
    }
```