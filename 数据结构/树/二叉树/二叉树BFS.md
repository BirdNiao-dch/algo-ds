广度优先搜索
代码框架：
```cpp
#include <vector>
#include <queue>
struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode (int v):val(v),left(nullptr),right (nullptr){}
};
std::vector<std::vector<int>> levelOrder(TreeNode* root) {
    std::vector<std::vector<int>> result;
    std::queue<TreeNode*> q;
    if (root) q.push(root);                 // ① 根入队（判空）
    while (!q.empty()) {
        int size = q.size();                // ② 当前层节点数
        std::vector<int> level;
        while (size--) {                    // 只弹 size 个
            TreeNode* node = q.front(); q.pop();
            level.push_back(node->val);
            if (node->left)  q.push(node->left);   // ③ 判空入队
            if (node->right) q.push(node->right);
        }
        result.push_back(level);
    }
    return result;                          // ④ 别忘了 return
}
```

解析：
### 三个核心点（这题的全部难点）

**① 为什么用「队列」不是「栈」**

- 队列 **FIFO**（先进先出）→ 先处理的节点（上一层）先完成，它的孩子排到队尾 → 天然按层。
- 栈 **LIFO**（先进后出）→ 会变成「一条路走到底」，那就是 DFS 了。

**② 每层开头先记 `int size = q.size()`**

- 队列里会**同时混着**「当前层」和「下一层」的节点。
- 记下 `size`，只弹 `size` 个 —— 这恰好是当前这一层；弹的过程中入队的，都是下一层。

**③ 判空再入队**

- `if (node->left) q.push(node->left);`
- 叶子节点的孩子是 `nullptr`，不判空会塞进空指针 → 下一轮 `node->val` **解引用空指针崩溃**。

为什么要造一个node？
- 如果不造node：
```cpp
level.push_back(q.front()->val); q.pop();
// 弹出后q.front()已经不是刚才那个节点了，指向下一个
if(q.front()->left)...
```