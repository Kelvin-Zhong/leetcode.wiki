#### Two sorted array media:
注意理解，注意start1 + part1之后要 -1 才能带入数组的index里面
```cpp
    double findKth(vector<int>& nums1, int start1, vector<int>& nums2, int start2, int k){
        if (nums1.size() - start1 > nums2.size() - start2)
            return findKth(nums2, start2, nums1, start1, k);
        if (nums1.size() - start1 == 0)
            return nums2[start2 + k - 1];
        if (k == 1)
            return min(nums1[start1], nums2[start2]);
        
        int nums1_size = nums1.size();
        int part1 = min(k / 2, nums1_size - start1), part2 = k - part1; 
        if (nums1[start1 + part1 - 1] < nums2[start2 + part2 - 1]) {
            findKth(nums1, start1 + part1, nums2, start2, k - part1);
        } else if (nums1[start1 + part1 - 1] > nums2[start2 + part2 - 1]) {
            findKth(nums1, start1, nums2, start2 + part2, k - part2);
        } else
            return nums1[start1 + part1 - 1];
    }

    double findMedianSortedArrays(vector<int>& nums1, vector<int>& nums2) {
        int end1 = nums1.size();
        int end2 = nums2.size();
        int total = end1 + end2;
        if (total % 2 == 1)
            return findKth(nums1, 0, nums2, 0, total / 2 + 1);
        else
            return (findKth(nums1, 0, nums2, 0, total / 2 )
                    +
                    findKth(nums1, 0, nums2, 0, total / 2 + 1)) / 2;
    }
```

#### jump II
曾经的难题
```cpp
    int jump(vector<int>& nums) {
        int cur_pos = 0;
        int step_cnt = 0;
        while (cur_pos < nums.size() - 1) {
            if (nums[cur_pos] == 0)
                return -1;
            int next_pos = 0;
            if (cur_pos + nums[cur_pos] >= nums.size() - 1) {
                return step_cnt + 1;
            }
            int t_max = 0;
            for (int i = 1; i <= nums[cur_pos]; i ++) {
                if (t_max < i + nums[cur_pos + i]) {
                    next_pos = cur_pos + i;
                    t_max = i + nums[cur_pos + i];
                }
            }
            cur_pos = next_pos;
            step_cnt ++;
        }
        return step_cnt;
    }
```

#### Merge interval
注意a.start < b.start 不是a.start <= b.start
```cpp
bool cmp(Interval a, Interval b) {
    return a.start < b.start;
}
class Solution {
public:
    vector<Interval> merge(vector<Interval>& intervals) {
        sort(intervals.begin(),intervals.end(),cmp);
        vector<Interval> ret;
        if (intervals.size() == 0)
            return ret;        
        Interval newinterval = intervals[0];
        for (int i = 1; i < intervals.size(); i ++) {
            if (intervals[i].start > newinterval.end) {
                ret.push_back(newinterval);
                newinterval = intervals[i];
            } else {
                newinterval.end = max(newinterval.end, intervals[i].end);
            }
        }
        ret.push_back(newinterval);
        return ret;
    }
};
```

#### Insert Interval
```cpp
    vector<Interval> insert(vector<Interval>& intervals, Interval newInterval) {
        vector<Interval> ret;
        for (int i = 0; i < intervals.size(); i ++) {
            if (intervals[i].end < newInterval.start) {
                ret.push_back(intervals[i]);
            } else if (intervals[i].start > newInterval.end) {
                ret.push_back(newInterval);
                newInterval = intervals[i];
            } else {
                newInterval.start = min(newInterval.start, intervals[i].start);
                newInterval.end = max(newInterval.end, intervals[i].end);
            }
        }
        ret.push_back(newInterval);
        return ret;
    }
```

#### First Missing positive number
这题注意for里面的条件
```cpp
    int firstMissingPositive(vector<int>& nums) {
        for (int i = 0; i < nums.size(); i ++) {
            if (nums[i] != i + 1 && nums[i] - 1 < nums.size() && nums[i] - 1 >= 0 && nums[nums[i] - 1] != nums[i]) {
                int tmp = nums[nums[i] - 1];
                nums[nums[i] - 1] = nums[i];
                nums[i] = tmp;
                i --;
            }
        }
        for (int i = 0; i < nums.size(); i ++) {
            if (nums[i] != i + 1)
                return i + 1;
        }
        return nums.size() + 1;
    }
```

#### Text Justification
这一题还需要继续思考
```cpp
    vector<string> fullJustify(vector<string>& words, int maxWidth) {
        vector<string> ans;
        int begin = 0;
        while (begin < words.size()) {
            int last = begin;
            int linesize = words[begin++].size();
            
            // calculate the numbers of words fited in this line
            while (begin < words.size() && linesize + 1 + words[begin].size() <= maxWidth) {
                linesize += 1 + words[begin].size();
                begin ++;
            }
            
            // calculate the spaces and extra space needed.
            int spaces = 1, extra = 0;
            if (begin < words.size() && begin != last + 1) {
                // number of spaces for every word
                spaces = (maxWidth - linesize) / (begin - last - 1) + 1;
                // first "extra" words have extra 1 space
                extra = (maxWidth - linesize) % (begin - last - 1);
            }
            
            ans.push_back(words[last ++]);
            while (extra --) {
                ans.back().append(spaces + 1, ' ');
                ans.back().append(words[last ++]);
            }
            while (last < begin) {
                ans.back().append(spaces, ' ');
                ans.back().append(words[last ++]);
            }
            ans.back().append(maxWidth - ans.back().size(), ' ');
        }
        return ans;
    }
```