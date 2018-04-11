1.arraylist   初始大小为0，add元素时变成了默认10，当加入第11个时，扩容时num*1.5。
resize使用的是elementData = Arrays.copyOf(elementData, newCapacity);



2.hashmap。默认初始化容量是16，装载因子默认是0.75f。扩容是num*2.超过num*0.75就会扩容。
从结构实现来讲，HashMap是数组+链表+红黑树（JDK1.8增加了红黑树部分）实现的，如下如所示。
![](http://tech.meituan.com/img/java-hashmap/hashMap%E5%86%85%E5%AD%98%E7%BB%93%E6%9E%84%E5%9B%BE.png)


