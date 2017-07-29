refer: 

- 1. https://my.oschina.net/u/728887/blog/148119
- 2. http://blog.codinglabs.org/articles/theory-of-mysql-index.html

***

refer: 
- http://darrenzhu.iteye.com/blog/2050087
- https://en.wikipedia.org/wiki/B-tree#Terminology


B-Tree中的"阶"
阶，指的是，该B-Tree中的节点最多可以包含多少个子节点

一个m阶的B-Tree，会有如下特性

	 1. 该树中的每一个节点，最多只能拥有m个子节点
	 2. 每一个非叶子节点(除了根节点)，至少含有 [m/2]个子节点 ( 函数[m/2]的意思是，向上取整)
	 3. 如果根节点不是叶子节点，那么它至少会有2个子节点
	 4. 一个非叶子节点，如果用有 k个子节点，那么该节点必须包含 k-1个 key。
		即： 
		 节点的子节点数目 = 节点的关键字数+1

	 5. 所有的叶子节点，都只能出现在同一个 层级，不能出现在不同的层级上
    

如果一个节点，有3个子节点，那么，它必须有两个key，比如是： a1, a2
- 最左边的子节点的值，都会小于a1
- 中间的子节点的值，在 a1 与 a2之间
- 最后边的子节点的值，会大于 a2