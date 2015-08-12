#### Reverse Linked List
#####recursive

#####iterative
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