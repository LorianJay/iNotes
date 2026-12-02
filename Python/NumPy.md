在NumPy中使用逗号`,`来分割不同的维度,对于一维数组arr[行]、对于二维数组arr[行,列]、对于三维数组arr[维度0, 维度1, 维度2]
在原本的Python语法中,使用冒号叫做切片[start:stop:step],原始语法没有逗号这一说[[/Python/Python#232-切片]],在NumPy中特有的方法叫做<font color="#FF00FF">花式索引</font>,这种方法直接把一个装好索引的数组列表传入维度中,NumPy就会把这些特定位置的元素抽出来  

```python
import numpy as np
# 创建一个4x2x3的三维数组,数值随便填
data = np.arange(24).reshape((4, 2, 3))
idx = [0,2]
# 第一维传入[0,2],NumPy会将第0个矩阵和第2个矩阵从三维数组中挑出
# 第二维和第三维:全选的意思是,将这两个矩阵的两行三列全都要
res = data[idx, :, :]
```
上述`res`的内容相当于是从data中的引用,所以如果res中的值发生改变,data中的值也会同步发生改变
