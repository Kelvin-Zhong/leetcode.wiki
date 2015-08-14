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
    