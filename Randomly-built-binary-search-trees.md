# 定义
* 经过一定组织形成的有特定结构特征的二叉树
* 支持各种动态集合操作，时间复杂度与树的高度成正比
* 二叉查找（搜索）树，或者是一棵空树，或者是每个结点具有一个关键值，满足：
  1. 若左子树非空，则左子树上所有结点的值均<其根结点的值
  2. 若右子树非空，则右子树上所有结点的值均>其根结点的值
  3. 左右子树均是二叉查找树
* 同一数组由于插入顺序的不同可以对应多棵不同的二叉查找树，但是，都满足**对该树中序遍历会得到一个递增的有序序列**的特点
* 随机化方法，使得二叉树在大多数情况下都是平衡的
# Binary-search-tree sort
![image.png](https://upload-images.jianshu.io/upload_images/10860788-71e6e8cb34c422f4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Tree-Insert time：各结点深度之和，与QuickSort做了相同的比较，只是比较的顺序不一样，所以，
<br>最坏情况：![https://latex.codecogs.com/gif.latex?%5CTheta%20%28n%5E2%29](https://latex.codecogs.com/gif.latex?%5CTheta%20%28n%5E2%29)
<br>平均情况（随机）：![https://latex.codecogs.com/gif.latex?%5COmega%20%28nlgn%29](https://latex.codecogs.com/gif.latex?%5COmega%20%28nlgn%29)
# Randomized BST sort
* 先将数组进行随机化排列，然后在执行BST sort(A)
* 平均Node depth：
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-14d0ce4afcd3b3f4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 并不意味着树的期望高度也是![https://latex.codecogs.com/gif.latex?%5CTheta%20%28lgn%29](https://latex.codecogs.com/gif.latex?%5CTheta%20%28lgn%29)
# Expected tree height
* randomly built BST的期望高度是O(lgn)
* Proof
  1. Prove Jensen's inequality：![https://latex.codecogs.com/gif.latex?f%28E%5BX%5D%29%5Cleq%20E%5Bf%28X%29%5D](https://latex.codecogs.com/gif.latex?f%28E%5BX%5D%29%5Cleq%20E%5Bf%28X%29%5D)，f：凸函数，X：表示BST高度的随机变量
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-d1a00e06fb03a728.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  2. Xn表示n个结点的BST高度的随机变量，![https://latex.codecogs.com/gif.latex?Y_n%3D2%5E%7BX_n%7D](https://latex.codecogs.com/gif.latex?Y_n%3D2%5E%7BX_n%7D)（凸函数）
  3. 目标：![https://latex.codecogs.com/gif.latex?E%5BY_n%5D%3DO%28n%5E3%29](https://latex.codecogs.com/gif.latex?E%5BY_n%5D%3DO%28n%5E3%29)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-0ef4fe0ebbf4e917.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-8e2682ae728b95a5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-11ccbf71aa56871b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-da4ba88be574a275.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  4. 根据1，得到![https://latex.codecogs.com/gif.latex?E%5BX_n%5D%3DO%28lgn%29](https://latex.codecogs.com/gif.latex?E%5BX_n%5D%3DO%28lgn%29)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-4e6d892d254bcfdc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)