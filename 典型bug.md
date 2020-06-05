# C++
## 数组越界操作
1. 代码示例
```c++
array[invalid_index].setMemberValue = value;
```
1. 后果：偶发死机。但死机的位置不确定，非常难定位。
1. 定位手段：pageheap 工具。
1. 防范手段：段言、检查非法参数