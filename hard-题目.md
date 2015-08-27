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