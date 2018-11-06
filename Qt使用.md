Welcome to the 0002_Qt_WindowAndDialog wiki!
# _004_windowLayout
主要是Qt中的坐标系统
Qt使用统一的坐标系统来定位窗口部件的位置和大小。
![](https://images2015.cnblogs.com/blog/1053346/201701/1053346-20170119001158921-1142451013.jpg)

* 以屏幕的左上角为原点即(0, 0)点，从左向右为x轴正向，从上向下为y轴正向，这整个屏幕的坐标系统就用来定位顶层窗口；
* 窗口内部也有自己的坐标系统，它依然以左上角作为原点，从左向右为x轴正向，从上向下为y轴正向，原点、x轴、y轴围成的区域叫做Client Area（客户区），在客户区的周围则是标题栏（Windows Title）和边框（Frame）。

![](https://images2015.cnblogs.com/blog/1053346/201701/1053346-20170119004711234-1655997052.png)

从上图可以看出这些成员函数有三类：
* 【QWidget】直接提供的成员函数：x()、y()获得窗口左上角的坐标，width()、height()获得客户区的宽和高
* 【QWidget-geometry()】提供的成员函数：x()、y()获得客户区左上角的坐标，width()、height()获得客户区的宽和高
* 【QWidget的frameGeometry()】提供的成员函数：x()、y()获得窗口左上角的坐标，width()、height()获得包含客户区、标题栏和边框在内的整个窗口的宽和高