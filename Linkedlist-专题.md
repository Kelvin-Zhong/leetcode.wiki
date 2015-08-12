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
####