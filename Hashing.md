# Introduction
## Definition
* 根据**关键码值**(Key value)而直接进行访问的数据结构。也就是说，它通过把关键码值**映射**到表中一个位置来访问记录，以加快查找的速度。这个映射函数叫做**散列函数**，存放记录的数组叫做**散列表**。
* 记录的存储位置=f(关键字)
* 采用散列技术将记录存储在一块**连续的存储空间**中，这块连续存储空间称为散列表或哈希表（Hash table）
* 实现**字典操作**的一种有效的数据结构，基本的字典操作平均只需要O(1)时间（理想）
* 数组的特点是：寻址容易，插入和删除困难；<br>链表的特点是：寻址困难，插入和删除容易。<br>散列表=数组+链表
* 问题：**冲突**，多个关键字映射到数组的同一个下标（**链接法，开放寻址法**）
* 应用：Hash主要用于**信息安全领域**中加密算法，它把一些不同长度的信息转化成杂乱的128位的编码,这些编码值叫做Hash值. 也可以说，Hash就是找到一种数据内容和数据存放地址之间的映射关系。
### Symbol-table problem
* 查找：通过散列函数计算记录的散列地址，并按此散列地址访问该记录
* 删除：将散列函数计算的散列地址中元素的值置为NIL
* 插入：将散列地址中元素的值置为要插入的值
* 插入，删除——>**动态集合**

![image.png](https://upload-images.jianshu.io/upload_images/10860788-b1cd1661810a61a1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
### Direct-access table
* U：关键字全域
* K：实际关键字
* 假设没有两个元素具有相同的关键字
* **关键字**即是数组下标（计数排序）
* 问题：关键字的范围很大，而实际存储的值很少，浪费很多空间

![image.png](https://upload-images.jianshu.io/upload_images/10860788-66e95b585a961cab.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Hash functions
* 使用散列函数h将关键字k映射到h(k)，即槽(slot)的位置
* h将关键字的全域U映射到散列表T[0..m-1]的槽位上：h:U->{0,1,...,m-1}，这里散列表的大小m一般比|U|小得多
* 具有关键字k的元素被散列到槽h(k)上，h(k)是关键字k的散列值
* 散列函数缩小了数组下标的范围，减小了数组的大小。|U|->m

![image.png](https://upload-images.jianshu.io/upload_images/10860788-a9f25d4960e556da.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
## 好的散列函数的特点
* （近似地）满足**简单均匀散列**假设：每个关键字都被等可能地散列到m个槽位中的任何一个，并与其它关键字已散列到哪个槽位无关
  1. 一般无法检查这一条件是否成立
  2. 无法知道关键字散列所满足的概率分布
  3. 各关键字可能并不完全独立
* 相近符号散列到相同槽的概率最小化
* 键本身的一些**分布特性**不能影响均匀性
## Division method
* **m个槽，即hash table的大小**，假设所有关键字都是自然数，散列函数：**h(k)=k mod m**
* 要避免选择m的某些值（m不能含有小的因子d）
  * d=2时，如果所有的键值都是偶数，h(k)就是偶数，奇数槽就不会被使用，影响均匀性
  * **m不应为2的幂**，如果m=2^r，h(k)就是k的r个最低位数字，所以k的其余位就没有被用到
* m的一个较好的选择：**一个不太接近2/10的整数幂的素数**
* Annoyance: 除法，素数对于计算机来说都是**不方便**的

![image.png](https://upload-images.jianshu.io/upload_images/10860788-531b58a71a0054de.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
## Multiplication method
* 只需要用到乘法运算
* A是等长于计算机字长的奇数
* A：w位，k：w位，A*k：2w位，mod 2^w：保留低w位，rsh(w-r)：保留高r位， 右移后高位填0

![image.png](https://upload-images.jianshu.io/upload_images/10860788-307e5782e875a071.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* **Example**

![image.png](https://upload-images.jianshu.io/upload_images/10860788-99e0a6012bc5690c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
## Universal hashing（全域散列法）
### A weakness of hashing
* **缺点**：对于任何一种hash方程，总是能找到一组keys，使得这n个keys全部被散列到同一个槽中。
* **Solution**：**随机**选择散列函数，使之独立于要存储的关键字——**平均情况**性能较好。
* 全域散列——一系列散列函数的集合
### Universal hashing
* 定义：U：关键字全域，H：hash function的有限集合，目标：将U映射到{0，1，2，3，，，m-1}
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-a9f0afdf34d6ee49.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
### Universality is good
* 定理：n个任意的关键字被hash到m个槽中
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-99967ca17bd039e3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 证明
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-4c21b9e1f721ce9a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-d8b33f279f05d5ef.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
### Constructing a set of universal hash functions
* m素数
* 将关键字k表示成一个r+1位的**m进制**数
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-992b55348ec30df3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Randomized strategy
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-27d5d70103828f16.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Universality of dot-product hash functions
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-8535ec9c02337642.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-85e6c306129779f5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Fact from number theory
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-997ba75e88efb49e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Back to the proof
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-f59ff0284ac99742.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-d86b086ca2b116c8.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Resolving collisions
## chaining（链接法）
* 把散列到同一个槽中的元素都放在一个链表中，槽i中有一个指针，它指向存储所有散列到i的元素的链表的表头
* 最坏情况：所有的键被散列到同一个槽
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-09ed1ad9cb692696.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 平均情况：
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-80c50317ee3c24db.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Search cost:
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-b362511ebaa7b7bf.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
## open addressing（开放寻址法）
* 所有的元素都存放在散列表里，每个表项或包含动态集合的一个元素，或包含NIL，**不需要额外的关联地址**
* 散列表可能会被填满，以至于不能插入任何新的元素——load factor绝对不会超过1（n<m）
* Idea
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-317bdd75fa96aadb.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Example
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-b5111010742c6536.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Probing strategies
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-c846e0a797262178.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-5e101f747f4a0e8b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Analysis
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-a3415e9d6cc8982c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Proof
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-36a980259b180e03.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-5a11704314050790.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Implications
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-430bd93e4474827d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Perfect hashing（完全散列）
* 关键字集合是**静态**的（没有删除，插入操作）
* 表的大小与键数一致
* 不出现一个槽里堆大量键的情况
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-1703f0879241365a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 两级的散列方法，每级上都使用全域散列——第二级没有冲突
* 如果有ni个项被散列到第一级的槽i中，然后第二级的槽的数量就是ni^2，即这ni个项就会分别被散列到ni^2个位置，level-2将会很sparse
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-65ba252b98bb063d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* level-2 analysis
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-fb05fc203b07f56c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-7ded7589bd439809.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* Analysis of storage
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-6afb1f7391d3bf27.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)