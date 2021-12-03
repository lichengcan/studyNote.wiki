1.map/set集合中的元素不能有重复。
2.每添加一个元素时，先调用hashcode方法算出当前元素的hash值，与集合中table表中已存放的hash值进行比较，当没有时，进行添加，若有时则进行覆盖。
[重写hashcode和equals方法](https://segmentfault.com/a/1190000002655085)