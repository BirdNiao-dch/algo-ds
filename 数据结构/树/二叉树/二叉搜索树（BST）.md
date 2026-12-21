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
	// 如果树为空,则初始化节点
	if(root == nullptr){
		root = new BSTree(val);
		return;
	}
	// 寻找插入的位置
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
	// 执行插入操作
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

图中pre即示例代码中的parent
![[Pasted image 20261221184750.png]]
在代码实现中，需要注意以下两点。

- 二叉搜索树不允许存在重复节点，否则将违反其定义。因此，若待插入节点在树中已存在，则不执行插入，直接返回。
- 为了实现插入节点，我们需要借助节点 `pre` 保存上一轮循环的节点。这样在遍历至 `None` 时，我们可以获取到其父节点，从而完成节点插入操作。
**使用 ![[Pasted image 20261221185538.png|66]] 时间。**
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
二叉搜索树的查找操作与二分查找算法的工作原理一致，都是每轮排除一半情况。循环次数最多为二叉树的高度，当二叉树平衡时，**使用 ![[Pasted image 20261221185538.png|66]] 时间。**
#### 四、BST删除

- 根据目标结点的子结点数量，分0,1,2三种情况
	- 子结点为0时，是叶结点，可直接删除
	- 子结点为1时，将待删除结点替换为其子结点
	- **子结点为2时**，无法直接删除，需要一个结点替换，为保证BST树“左子树<根结点<右子树”的性质，**这个结点可以是右子树的最小结点或左子树的最大结点**

假设我们选择右子树的最小节点（中序遍历的下一个节点），则删除操作流程如图所示
1. 找到待删除节点在**“中序遍历序列”中的下一个节点**，记为 `tmp` 
2. 用 `tmp` 的值覆盖待删除节点的值，并在树中递归删除节点 `tmp` 
![[Pasted image 20261221190212.png|549]]
![[Pasted image 20261221190238.png|531]]
![[Pasted image 20261221190316.png|505]]
![[Pasted image 20261221190157.png|528]]
```cpp
struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode (int v):val(v),left(nullptr),right(nullptr){}
};
class Solution {
public:
    TreeNode* deleteNode(TreeNode* root, int key) {
        if (root == nullptr) return nullptr;
        TreeNode* cur = root, * pre = nullptr;
        while (cur != nullptr) {
            if (cur->val == key)
                break;
            pre = cur;
            if (cur->val < key)
                cur = cur->right;
            else
                cur = cur->left;
        }
        // 没找到
        if (cur == nullptr)
            return root;
        // 0或1个子结点，改变父节点的指向
        if (cur->left == nullptr || cur->right == nullptr) {
            // 取顶替 cur 的孩子：有左取左，否则取右（都没有则为 nullptr）:如果待替换节点的左孩子不为空，则将左孩子赋给child，反之将右孩子赋给child
            TreeNode* child = cur->left != nullptr ? cur->left : cur->right; 
            // 如果cur不是根节点
            if (cur != root) {
            // pre是待删节点cur的父节点，如果cur是pre的左孩子，则替换pre的左指针域，反之替换其右指针域
                if (pre->left == cur)
                    pre->left = child;
                else
                    pre->right = child;
            }
            // 如果cur是根节点，直接替换它
            else
                root = child;
            delete cur;
        }
        // 2个子结点：找右子树最左（中序后继）当替身，抄值后递归删掉替身
        else {
            TreeNode* tmp = cur->right;
            while (tmp->left != nullptr)
                tmp = tmp->left;
            int tmpVal = tmp->val;
            root = deleteNode(root, tmp->val);
            cur->val = tmpVal;
        }
        return root;
    }
};
```
**使用 ![[Pasted image 20261221185538.png|66]] 时间。**