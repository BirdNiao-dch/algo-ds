#### 一、是什么
Binary Search Tree
二叉树满足关系：左子树全部<根<右子树全部
```cpp
        8
      /   \
     3     10
    / \      \
   1   6      14
      / \
     4   7
```

#### 二、BST 插入
步骤：
- BST 为空：root -> 新生成的节点
- BST 不为空：
	- 从根结点开始比较，找到合适的位置，生成新的结点
	- 并把结点的地址写入父结点相应的地址域当中

```cpp
BSTree* insert(BSTree* root,int val) {
	if (root == nullptr) {
		return new BSTree(val);
	}
	BSTree* parent = nullptr;
	BSTree* cur = root;
	while (cur != nullptr) {
		if (val > cur->data) {
			parent = cur;
			cur = cur->right;
		}
		else if (val < cur->data) {
			parent = cur;
			cur = cur->left;
		}
		else {
			return root;
		}
	}
	if (val > parent->data) {
		parent->right = new BSTree(val);
	}
	else {
		parent->left = new BSTree(val);
	}
	return root;
}
int main() {

	return 0;
}
```

#### 三、BST 查找

```cpp
class Solution {
public:
    TreeNode* searchBST(TreeNode* root, int val) {
        if (root == nullptr) return nullptr;
        TreeNode* cur = root;
        while (cur != nullptr) {
            if (cur->val > val) {
                cur = cur->left;
            }
            else if (cur->val < val) {
                cur = cur->right;
            }
            else if(cur->val == val)
                return cur;
        }
        return nullptr;
    }
};
```