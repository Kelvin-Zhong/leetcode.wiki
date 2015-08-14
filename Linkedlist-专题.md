#### 未完成
1. Remove Duplicates from Sorted List II
2. Linked List Cycle II
3. Reorder List
4. Reverse Linked List II
5. Partition List
6. Copy List with Random Pointer
7. Reverse Nodes in k-Group

#### Reverse Linked List
#####recursive
```cpp
    ListNode* reverseList(ListNode* head) {
        if (head == NULL || head->next == NULL) 
            return head;
        //here the argument in the function should be head->next, not head.
        ListNode * tmp_head = reverseList(head->next);
        //here dont use tmp_head->next, instead, use head->next->next, otherwise it wont work
        head->next->next = head;
        head->next = NULL;
        return tmp_head;
    }
```
#####iterative
这个方法比较经典，很简单，比我之前的好多了
```cpp
    ListNode* reverseList(ListNode* head) {
        ListNode * pre = NULL;
        while (head != NULL) {
            ListNode * tmp = head->next;
            head->next = pre;
            pre = head;
            head = tmp;
        }
        return pre;
    }
```
#### Palindrome Linked List
经典的题目, 关键在于reverse 后半部分
然后注意中间的取点是(length + 1) / 2，判断条件要start1/2都要
```cpp
    bool isPalindrome(ListNode* head) {
        if (head == NULL)
            return true;
        int length = 0;
        ListNode * node = head;
        while (node != NULL) {
            node = node->next;
            length ++;
        }
        
        node = head;
        int n = (length + 1)/ 2;
        for (int i = 0; i < n; i ++) {
            node = node->next;
        }

        ListNode * start2 = reverseListNode(node);
        ListNode * start1 = head;
        
        while (start1 != NULL && start2 != NULL) {
            if (start1->val != start2->val) {
                return false;
            }
            start1 = start1->next;
            start2 = start2->next;
        } 
        return true;
    }
```