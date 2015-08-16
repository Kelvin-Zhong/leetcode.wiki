#### 未完成

#### 二叉树最近祖先
这题其实可以很简单，如下
```cpp
    TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {
        if (root == NULL) {
            return NULL;
        } else if (root == p || root == q) {
            return root;
        } 
        TreeNode * left = lowestCommonAncestor(root->left, p, q);
        TreeNode * right = lowestCommonAncestor(root->right, p, q);
        if (left != NULL && right != NULL) {
            return root;
        } else if (left != NULL) {
            return left;
        } else {
            return right;
        }
    }
```

#### valid BST
之所以这么复杂都是因为int overflow
```cpp
    bool rec(TreeNode * root, int left, int right, bool hasl, bool hasr) {
        if (root == NULL)
            return true;
        bool l = true;
        bool r = true;
        if (!hasl && !hasr) {
            l = rec(root->left, left, root->val, false, true);
            r = rec(root->right, root->val, right, true, false);
        } else if (hasl && !hasr) {
            if (root->val <= left) {
                return false;
            }
            l = rec(root->left, left, root->val, true, true);
            r = rec(root->right, root->val, right, true, false);          
        } else if (!hasl && hasr) {
            if (root->val >= right) {
                return false;
            }
            l = rec(root->left, left, root->val, false, true);
            r = rec(root->right, root->val, right, true, true);
        } else {
            if (root->val <= left || root->val >= right)
                return false;
            l = rec(root->left, left, root->val, true, true);
            r = rec(root->right, root->val, right, true, true);
        }
        return l && r;
    }

    bool isValidBST(TreeNode* root) {
        return rec(root, INT_MIN, INT_MAX, false, false);
    }
```

#### Populating Next Right Pointers in Each Node --complete tree  1和2 是否完全树， 回看！！！
注意：这个只适用于完全🌲的情况
关键在于总结出来只有两种情况，而且这两种情况都是只和当前层和下一层有关
可以看到都是``` root->left->next 和 root->right->next```的赋值
```cpp
    void connect(TreeLinkNode *root) {
        if (root == NULL)
            return;
        if (root->left != NULL)
            root->left->next = root->right;
        if (root->right != NULL && root->next != NULL) 
            root->right->next = root->next->left;
        connect(root->left);
        connect(root->right);
    }
```

#### Max Path Sum
这题算是一个代码简洁的难题，很经典
```cpp
    int rec(TreeNode * root, int &ret) {
        if (root == NULL)
            return 0;
        int left = rec(root->left, ret);
        int right = rec(root->right, ret);
        ret = max(ret, left + root->val + right);
        ret = max(ret, left + root->val);
        ret = max(ret, right + root->val);
        ret = max(ret, root->val);
        return max(left + root->val, max(root->val, right + root->val));
    }
    int maxPathSum(TreeNode* root) {
        int ret = INT_MIN;
        rec(root, ret);
        return ret;
    }
```
