## 概要 
第五章讲的product以及coproduct是组合基础类型的两种最基本的方式. 而事实上许多在编程中常常被使用的数据结构都可以用这种组合的方式产生. 不仅数据结构能够通过组合产生, 复合数据结构的属性也能够通过组合基本数据结构的属性产生. 
## 摘录

* pairs are not strictly commutative, a pair (Int, Bool) cannot be substituted for a pair (Bool, Int), but they are isomorphic up to swap:
$$
swap :: (a, b) \to (b, a)
swap (x, y) = ( y, x )
$$
* the creation of a product type is a binary operation on types. 
* associative up to isomorphism: (a, (b, c) == ((a, b), c)
* **Set(the category of set) is a monoidial category**. It's a category but also a monoid where the set is the set in category and binary operator is product
## 随笔