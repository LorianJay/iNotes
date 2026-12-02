# 目录  
1.变量、表达式、运算符  
2.数据类型
3.算法与控制语句  
4.函数  
5.异常  
6.常用库  
10.Python  

# 1.变量、表达式、运算符  
**目录:**  
1.1 变量命名规则  
1.2 局部变量和全局变量  
1.3 链式表达式  
1.4 运算符  

## 1.1 变量命名规则  
Python变量的命名规则,区分大小写,变量名字中可以包含英文、下划线、数字,但是不能以数字开头  

## 1.2 局部变量和全局变量  
1.局部变量  
函数内部的变量就是局部变量,它的作用域就是函数内部.当函数结束时,函数内部的局部变量也会一同被销毁  

2.全局变量  
在函数外部定义的变量叫全局变量,全局变量可以在函数内部使用也可以在函数外部使用  

3.global关键字  
如果要想在函数的外部使用函数内部的局部变量,必须在函数内部声明局部变量的时候使用`global`关键字,此时函数结束后被声明了该关键字的变量就不会被销毁了  
例如在函数内部声明`global x`,但并不执行赋值操作,这样的用处就是当我重复调用某个函数时,该函数内部声明的全局变量的值不会被覆盖,还是上一次函数结束后的值.  

4.局部变量名和函数名称  
<font color="#FF00FF">Python中局部变量的名称不要和函数名称相同</font>  

## 1.3 链式表达式  
和Java、C等语言不同的是,Python支持链式的表达式  
Python中的比较运算符支持链式比较,例如:`if(10 < i <=20):...` 表示的意思就是i大于10小于等于20,这种语法是合法的  

## 1.4 运算符  
1.算数运算符
| 运算符 | 说明                                                    |
|:------:|:--------------------------------------------------------|
|   +    | -                                                       |
|   -    | -                                                       |
|   *    | -                                                       |
|   /    | -                                                       |
|   %    | -                                                       |
|   //   | 整除:使两个操作数相除,获取商的整数部分</br>例如12//10=1 |
|  \*\*  | 使两个操作数进行幂运算,获取a的b次幂,例如2\*\*3=8        |

2.比较运算符
| 运算符 |   说明   |
|:------:|:--------:|
|   ==   |   等于   |
|   !=   |  不等于  |
|   >    |   大于   |
|   <    |   小于   |
|   >=   | 大于等于 |
|   <=   | 小于等于 |

3.赋值运算符
| 运算符 |   说明   |
|:------:|:--------:|
|   =    |   赋值   |
|   +=   |    -     |
|   -=   |    -     |
|   /=   |    -     |
|   %=   |    -     |
|  **=   |  幂等于  |
|  //=   | 双除等于 |

4.位运算符
| 运算符 |  说明  |
|:------:|:------:|
|   &    | 与运算 |
|        |        | 或运算 |
|   ^    |  异或  |
|   ~    |  取反  |
|   <<   |  左移  |
|   >>   |  右移  |

5.逻辑运算符
| 运算符 |  说明  |
|:------:|:------:|
|  and   | 逻辑与 |
|   or   | 逻辑或 |
|  not   | 逻辑非 |

6.成员运算符
| 运算符 |          说明           |
|:------:|:-----------------------:|
|   in   |     a在b中返回true      |
| not in |    a不在b中返回true     |
|   is   | a和b是否一样,则返回true |
| not in | a和b不是一样,则返回true |


# 2.数据类型
2.1 内置数据类型分类  
2.2 数值类型  
2.3 字符串  
2.4 列表  
2.5 元组  
2.6 字典  
2.7 集合  
2.8 类  

## 2.1 内置数据类型分类
1.类型分类  
Python中有6中主要的内置数据类型,分别是:数值、字符串、列表、元组、集合、字典  

2.type  
在[[Python#43-常用函数]]中的`type`函数可以查看变量的类型  

## 2.2 数值类型  
1.数值类型
Python中有4中数值类型,分别是:整数类型(int)、浮点类型(float)、复数类型、布尔类型  

2.int  
整数类型

3.Boolean  
布尔类型Python中的布尔类型有两个取值,分别是<font color="#00FF00">True</font>和<font color="#00FF00">False</font>并且首字母必须大写

## 2.3 字符串  
**目录:**  
2.3.1 字符串概述  
2.3.2 切片  

### 2.3.1 字符串概述
1.String  
字符串类型,可以用单引号\`、双引号\`\`、三引号\`\`\`括起来的任意文本  
对于用三引号引用的字符串是不需要写格式符的,也就是说不需要换行,相当于一个文本块  

2.注意事项
* Python中的字符串是不可变序列
* 在Python中字符串是一个字符数组,即它是一个数组

3.字符串索引  
在Python中字符串包含两种序号体系,即正向递增序号和反向递减序号,例如:
|                |     |     |     |     |     |     |
|:--------------:|:---:|:---:|:---:|:---:|:---:|:---:|
| <-反向递减序号 | -6  | -5  | -4  | -3  | -2  | -1  |
|                |  A  |  B  |  C  |  D  |  E  |  F  |
| 正向递增序号-> |  0  |  1  |  2  |  3  |  4  |  5  |
|                |     |     |     |     |     |     |

通过这两种序号方式都可以访问到字符串中的某个字符,例如
```Python
string = "ABCD"
print(string[-1])   #打印结果为D
print(string[1])   #打印结果为B
```

4.字符串比较
Python中比较两个字符串的内容是否相等时可以直接使用==来比较,例如  
```Python
first = "aaa"
second = "aaa"
print(first == second) #输出结果为True
```

5.字符串切片  
Python中字符串也提供<font color="#00FF00">区间访问方式</font>,采用`[head:tail]`的方式,这种访问方式称为切片(类似Java的substring)  
可以用一个变量来接受访问的切片访问的结果,也就是通过字符串的索引值来提取字符串,注意Python中的这种访问方式是含头不含尾的,也就是访问区间为<font color="#00FF00">\[head,tail\)</font>例如
```Python
string = "ABCD"
print(string[0:3])  #输出结果为ABC
print(string[:3])  #输出结果为ABC
```
*提示:如果左侧不写则默认左侧内容为0*  

6.常用方法
* `format(String...) return String` 格式化当前字符串,例如:
```Python
print("String:{0},{1}".format(123, 456)) #输出结果为String:123,456
print("String:{:.1f}".format(123.123)) #输出结果为String:123.2,这里会四舍五入,并且括号里面必须用:.1f来代表一个浮点数的占位符,冒号一定不能少.1代表只保留一位小数.
```
* `lower() return String` 将当前字符串转为小写字符串.
* `upper() return String` 将当前字符串转为大写字符串.
* `isdecimal() return boolean` 如果当前字符串仅由0-9这些数字构成则返回True否则返回False.
* `isdigit() return boolean` 如果当前字符串仅由0-9这些数字构成则返回True否则返回False.
* `isnumeric() return boolean` 如果当前字符串仅由0-9这些数字构成则返回True否则返回False.
* `isalpha() return boolean` 如果字符串中至少有一个字符,并且所有字符都是<font color="#00FF00">字母</font>则返回True,否则返回False.
* `islnum() return boolean` 如果字符串中至少有一个字符,并且所有字符都是<font color="#00FF00">字母或数字</font>则返回True,否则返回False.
* `split(String,int) return String[]` 按照args0分隔字符串,args1代表分隔几次,方法的返回值是一个字符串数组.如果没有args0则默认采用任意形式的空白字符:空格、Tab、换行、回车等.
* `join(String[]) return String` 将args0字符串数组拼接到当前字符串后面.
* `find(String,int,int) return int` 查找当前的字符串中是否能匹配到args0字符串,如果能匹配到则返回匹配到的第一处的索引,如果匹配不到则返回-1,args1表示查找的起点位置索引,args2表示查找的末尾位置索引,并且查找的区间也是左闭右开,即区间为<font color="#00FF00">[args1,args2)</font>
* `find(String) return int` 重载方法,范围为:<font color="#00FF00">[0,len(str))</font>
* `index(String,int,int) return int` 和find方法一样,只不过如果不能在当前字符串中找到目标串则会抛出一个异常.
* `strip() return String` 删除字符串前后的空格或特殊字符.
* `lstrip() return String` 删除字符串前面的空格或特殊字符.
* `rstrip() return String` 删除字符串后面的空格或特殊字符.
* `replace(String,String,int) return String` 将当前字符串中的args0替换为args1,替换的次数为args2次,返回值为String
* `replace(String,String) return String` 重载方法,将当前字符串中的args0替换为args1
* `count(String,int,int) return int`  统计args0字符串在当前字符串中出现的次数,args1代表检索的起始位置,args2代表检索的终止位置,同样还是左闭右开的区间.<font color="#00FF00">[args1,args2)</font>
* `count(String) return int`  重载方法,统计字符串中args0出现的次数

### 2.3.2 切片  
1.概述  
上述的切片讲解的还不够详细,实际上切片一共有三个参数,例如`str[start:stop:step]`分别代表起始位置、终点位置、步长,如果某个位置不写就默认是None  

2.几个等价写法  
```python
obj[:]        # 等价于 obj[slice(None, None, None)]
obj[1:5]      # 等价于 obj[slice(1, 5, None)]
obj[::2]      # 等价于 obj[slice(None, None, 2)]
obj[1:10:2]   # 等价于 obj[slice(1, 10, 2)]
```
start为None表示不设开头、stop为None表示不设结尾、step为None表示步长为1  

3.slice  
在python中`:`其实就是slice,比如看下面这段代码  
```python
class Demo:
    def __getitem__(self, key):
        print(repr(key), type(key))

Demo()[:]
# slice(None, None, None) <class 'slice'>

Demo()[1:5]
# slice(1, 5, None) <class 'slice'>
```

## 2.4 列表  
1.概述  
列表是一种序列类型,创建后可以被随意修改,使用方括号`[]`或`list()`创建,元素间用逗号`,`分隔  
列表中各元素<font color="#00FF00">类型可以不同</font>,无长度限制,列表的访问和字符串的访问是一样的,都是按索引访问,并且支持正向递增和反向递减  

2.两种创建方式  
2.1 `array = [1,2,"3",4.0]`
2.2 `list = list((1,2,"3",4.0))`  

3.常用方法
这里用<font color="#00FF00">list</font>指代列表变量
* `list[index] = [value]` 将[value]复制给list列表中索引为index的元素(修改list中index索引处的元素内容)
* `index(Object) return int` 查找列表中元素为args0的索引,如果有多个元素的值为args0,则返回第一个.如果找不到args0,则会产生ValueError异常.
* `count(Object) return int` 返回args0在列表中出现的次数.
* `del list` 删除列表list
  * 可以通过`del [listVar]`来手动删除一个列表,但是这种方法不常用,因为Python自带垃圾回收机制
* `del list[index]` 删除列表中索引为index的元素
* `pop(index)` 删除列表中索引为index的元素
* `remove(Object)` remove方法是根据元素的值进行删除,而不是索引,该方法会删除列表中第一个等于args0的元素.使用remove删除的时候一定要保证args0是在列表中的,如果不存在于列表中则会产生ValueError异常.
* `clear()` 清空列中中的所有元素,该方法并不会删除列表.
* `sort()` 排序列表,因为列表中的元素的类型是任意的,所以使用该方法必须保证列表中元素是可比较大小的,如果<font color="#00FF00">list = [1,"a"]</font>这种调用sort方法是会报错的.
* `sort(reverse=True)` 重载方法,逆序排序列表
* `reverse()` 逆序排序列表,效果和上面的这个sort方法一样.
* `append(Object)` 添加一个元素到列表中
* `insert(int,Object)` 在args0索引出插入一个args1元素.

4.列表切片  
效果类似于[[Python#23-字符串]]的5.字符串切片  

## 2.5 元组  
1.概述
元素与列表类似,也是用于存放一组相关的数据  
元组使用圆括号`()`创建,并且元组<font color="#00FF00">只能读取其中的元素而不能修改(只读)</font>  

*提示:需要特别注意的是,当定义的元组只有一个元素时,一定要在该元素后面写一个逗号<font color="#00FF00">","</font>否则系统会将其视为单个数据,例如*  
```Python
listOne = (1,)
listTwo = (1)
print(type(listOne)) #输出<class 'tuple'>
print(type(listTwo)) #输出<class 'int'>
```

2.常用方法
因为元组是不可修改的列表,所以[[Python#24-列表]]中不涉及修改的方法都适用于元组  

3.元组的定义方式  
*提示:这里需要结合[[Python#282-魔术方法]]一起理解*  
实际上元祖并不需要依靠圆括号创建`()`,逗号才是元组创建的关键,看下面的例子,并且在取值的时候必须一次性取出  
```python
a = 1, 2,3        # 元组 (1, 2,3)
b = (1, 2)      # 也是元组
c = [1, 2]      # 列表

# 取值
a1 = a
print(a1) #输出(1, 2,3)
a1,a2 = a #报错
a1,a2,a3 = a #此时与a的元素分别对应
```

## 2.6 字典  
1.概述  
字典类型实际上就是Java中的Map类型,声明方式类似Key:Value的形式,但是字典类型不会限制Key和Value的类型,并且字典类型也会对Key进行去重  
字典的Key是不允许修改的,但是字典的value是可以修改的  
Key必须可hash、且必须为不可变数据类型、必须唯一

2.创建方式  
字典数据类型的声明方式,例如:`map = {"1":1,"2":3}`  

3.常用方法  
* `map[Key]` 通过Key来访问字典中的值.
* `map[Key] = value` 通过Key来修改字典中的value
* `get(Object) return Object` 根据args0来获取到字典中的value
* `get(Object,Objecy) return Object` 根据args0来获取到字典中的value,如果获取不到就返回args1.
* `keys() return Object[]` 获取到当前字典的所有Key,返回的类型是列表
* `values() return Object[]` 获取到当前字典的所有value,范湖的类型是列表.


## 2.7 集合
1.概述
集合数据类型的声明方式,例如:`set = {value0,value1,value2}`集合中的每个元素的数据类型任意,集合是一个无序不重复的元素的集合,并且要保证集合中的每个元素是不可变的,例如:
```Python
set = {6,3,7,3}
set = {(1,2),(2,3)} #元组作为元素,由于元组是不可变的,所以满足集合元素不可变的规定.
set = {[1,2],[2,3]} #列表作为元素,由于列表是可变的,所以不满足规定,这里会创建失败,产生TypeError异常.
```

2.创建空集
如果要创建一个空的set集合,只能使用`set()`方法,如果通过花括号的方式声明`set = {}`则Python解释器会将其解释为一个空的字典而不是集合  

3.常用运算符  
| Python符号 |                作用                 |
|:----------:|:-----------------------------------:|
|     &      |                交集                 |
|     \|     |                并集                 |
|     -      |                差集                 |
|     ^      |              对称差集               |
|     ==     |                等于                 |
|     !=     |               不等于                |
|     in     |  a in set 元素a是不是集合set的成员  |
|   not in   | a not in set 元素a不是集合set的成员 |
```Python
set0 = {1}
set1 = {2}
print(set0 | set1) #输出{1,2}
```

## 2.8 类  
**目录:**  
2.8.1 类的基本概念  
2.8.2 魔术方法  
2.8.3 类的继承  
2.8.4 抽象类  

### 2.8.1 类的基本概念
1.定义方式  
Python使用`class`关键字来定义类,类要遵循下述格式  
```python
class [类名]:
    def __init__(self,args0...): #构造函数
    def [method](self,args0...): #自定义方法
```

2.self的含义  
self表示为<font color="#00FF00">自身实例本身</font>  
```python
# coding: utf-8
class Man:
    """示例类"""   # 示例类

    def __init__(self, name):
        self.name = name
        print("Initilized!")

    def hello(self):
        print("Hello " + self.name + "!")

    def goodbye(self):
        print("Good-bye " + self.name + "!")

m = Man("David")
m.hello()
m.goodbye()
# 输出结果为
# Initilized!
# Hello David!
# Good-bye David!
```
*提示:在Python中可以像self.name这样,通过在self后面添加属性名来<font color="#00FF00">生成</font>或访问<font color="#00FF00">实例变量</font>*  
*实例变量是存储在各个实例中的变量*  

### 2.8.2 魔术方法  
**目录**  
2.8.2.1 魔法方法概述  
2.8.2.2 getitem方法  
2.8.2.3 call方法  

#### 2.8.2.1 魔法方法概述  
1.概述  
在Python中有一类特殊的方法,称为魔术方法,例如`__getitem__`、`__len__`、`__getitem__`、`__init__`方法,实际上在[[Python#281-类的基本概念]]中已经接触到了`__init__`方法,那时类的初始化方法  

#### 2.8.2.2 getitem方法  
1.getitem方法详解  
实际上在访问字符串(或列表时),使用诸如str[1]的方法来按索引访问元素,其本质是一个语法糖,即Python会将其转为`str.__getitem__(1)`来将1作为`__getitem__`函数的参数并调用String类的此方法,下面举一个例子,注意`__getitem__`<font color="#00FF00">特殊方法只能有一个参数key,不能存在多个参数</font>  
```python
class MyBox:
    def __getitem__(self, key):
        return f"你取了 {key}"

box = MyBox()
print(box[42])      # 输出：你取了 42
print(box["abc"])   # 输出：你取了 abc
```

2.双下标  
现在对原本的函数稍加改造,之前说过`__getitem__`没办法输入多个参数,所以使用`box[42,"abc"]`来一次性传入多个参数,但其本质是通过传入<font color="#FF00FF">元组</font>来实现的,注意不是列表而是元组,虽然[1,2]这种方式确实是定义列表,但是之前说过这里的`[]`括号是语法糖,本质会转为`box.__getitem__(1,2)`,而`1,2`就是定义元组的语句,注意元组定义无需圆括号`()`,详情见[[Python#25-元组]]    
```python
class MyBox:
    def __getitem__(self, key):
        if isinstance(key, tuple):
            a, b = key
            return f"你取了 {a} 和 {b}"
        return f"你取了 {key}"

box = MyBox()
print(box[42,"abc"])      # 输出:你取了 42 和 abc
```

#### 2.8.2.3 call方法  
1.普通方法的调用  
```python
class PotionFactory:
    def __init__(self, flavor):
        self.flavor = flavor

    def make(self):
        print(f"正在酿造 {self.flavor} 口味的药水...")
        return f"一瓶 {self.flavor} 药水"

strawberry_factory = PotionFactory("草莓")
# 调用普通方法时必须使用对象名.方法()来调用目标方法  
bottle1 = strawberry_factory.make()  
```

2.call方法  
其实call方法的本质就是<font color="#FF00FF">将类名作为方法名称直接调用</font>,默认调用的就是`call`方法,且`call`方法也支持输入参数  
```python
class PotionFactory:
    def __init__(self, flavor):
        self.flavor = flavor

    def __call__(self, count):
        return f"{count} 杯直接倒出来的 {self.flavor} 果汁"

strawberry_factory = PotionFactory("草莓")

# 直接把对象当函数调用默认就会调用
print(strawberry_factory(5)) 
# 输出为:5 杯直接倒出来的 草莓 果汁
```

### 2.8.3 类的继承  
1.基本语法  
```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        return f"{self.name} 发出声音"

class Dog(Animal):          # Dog 继承 Animal
    def speak(self):        # 重写父类方法
        return f"{self.name} 汪汪叫"

d = Dog("旺财")
print(d.speak())            # 旺财 汪汪叫
```

Python是在类名后的括号内写父类,子类没有写`__init__`魔法方法时,自动使用父类的`__init__`,子类的同名方法会覆盖父类方法  

2.调用父类方法  
```python
class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name)   # 调用父类 __init__
        self.breed = breed
```

3.多继承  
```python
class A:
    def hello(self): return "A"

class B:
    def hello(self): return "B"

class C(A, B):   # 按顺序查找：C -> A -> B
    pass

print(C().hello())   # A
```
Python支持多继承,方法查找遵循<font color="#00FF00">MRO</font>(方法解析顺序),可以用`C.__mro__`或`C.mro()`查看顺序,多继承容易产生菱形继承问题,实际中要谨慎使用,优先用组合代替  

4.判断继承关系  
```python
isinstance(d, Animal)      # True,子类实例也是父类类型
issubclass(Dog, Animal)    # True
```

5.私有属性  
```python
class Animal:
    def __init__(self):
        self.__secret = "动物的秘密"   # 双下划线开头
        self._shy = "害羞别看"

class Dog(Animal):
    def show(self):
        print(self.__secret)      # 会报错!
        print(self._shy)          # 可以打印,但最好别用

d = Dog()
d.show()
```
在Python中,对类体内以两个下划线开头、最多一个下划线结尾的属性,例如`__secret`会被自动改写成`_[ClassName]__secret`,其中ClassName是当前属性所在的类  
比如在`Animal`类中写`self.__secret`,实际会变成`self._Animal__secret`  
在`Dog`类中写`self.__secret`,实际会变成`self._Dog__secret`  
所以父类中实际存放的变量是`_Animal__secret`,而子类却去找`_Dog__secret`变量,当然是找不到的  
而以单下划线命名的变量,约定为内部使用`_shy`,子类可以使用`self._shy`进行访问,但最好别用  

6.注意要点  
* 所有类最终继承自`object`
* 子类可以扩展新属性/方法,也可以重写父类方法
* 父类的私有属性(`__x`)不会被直接继承访问(名字被改写成_类名__x)

### 2.8.4 抽象类
1.抽象类  
```python
from abc import ABC, abstractmethod

class Shape(ABC):                    # 继承 ABC
    @abstractmethod
    def area(self):                  # 抽象方法,只声明不实现

class Circle(Shape):
    def __init__(self, r): self.r = r
    def area(self): return 3.14 * self.r ** 2

c = Circle(2)  
```
使用抽象方法必须引入`abc`模块,抽象类需要继承`ABC`类,使用`@abstractmethod`标记抽象方法,抽象类不能实例化,子类必须实现所有抽象方法才可以实例化  

2.抽象方法的实现  
```python
class Shape(ABC):
    @abstractmethod
    def describe(self):
        return "我是一个图形"          # 提供默认实现

class Circle(Shape):
    def describe(self):
        return super().describe() + ":圆"
```
抽象方法本身可以有默认实现,但是子类仍然实现该抽象方法,但是可以通过`super()`来调用父类的抽象方法  

3.抽象属性  
3.1 普通属性  
首先必须先弄清楚`@property`注解的作用,它修饰一个方法,但是访问的时候就像是在访问属性一样,例如原先访问变量`celsius`的方法如下,但是这种访问属性的方式,没办法对属性进行计算、校验等操作  
```python
class Temperature:
    def __init__(self, celsius):
        self.celsius = celsius

t = Temperature(25)
print(t.celsius)  
t.celsius = -300      
```

3.2 @property注解  
如果想在访问属性的时候加上校验逻辑就需要写get/set方法,但是现在使用@property注解,可以将访问一个方法的代码,变成访问一个属性的代码,如果想在赋值的时候也做校验就使用`@[fieldName].setter`注解,其中`fieldName`是属性的名称  
```python
class Temperature:
    def __init__(self, celsius):
        self._celsius = celsius # 这里会走setter

    @property
    def celsius(self):
        return self._celsius

    @celsius.setter
    def celsius(self, v):
        if v < -273.15:
            raise ValueError("低于绝对零度")
        self._celsius = v

t = Temperature(25)
print(t.celsius)      # 25,不需要加方法调用的括号,但其实调用的是celsius()方法
```

3.3 抽象属性  
```python
from abc import ABC, abstractmethod

class TemperatureSensor(ABC):
    @property
    @abstractmethod
    def celsius(self):... 
    #这里的...不是省略,而是Python中的一个实例,叫Ellipsis,表示;这里有个位置,但暂时没内容

class RoomSensor(TemperatureSensor):
    def __init__(self, c):
        self._c = c

    @property
    def celsius(self):
        return self._c

s = RoomSensor(25)
print(s.celsius)      # 25,不需要加括号
```
父类定义抽象属性的时候,顺序必须先是`@property`再是`@abstractmethod`,这就要求子类在继承父类时,必须实现这个抽象方法,也就是必须实现这个带有`@property`注解的方法,这就是抽象属性  





# 3.算法与控制语句  
**目录:**  
3.1 注释  
3.2 选择结构  
3.3 循环结构  
3.4 推导式  

## 3.1 注释  
1.Python中分为单行注释和多行注释  

2.单行注释  
```Python
#单行注释
```

3.多行注释  
```Python
'''
多行注释
'''
```

## 3.2 选择结构  
1.单分支结构  
```Python
#单分支
if(表达式):     #注意在Python中条件表达式的两边可以加或不加括号.
    <语句块>    #注意语句块前面必须要有制表符,Python是通过制表符(缩进)来代替Java中的括号的.
```
*提示:<font color="#00FF00">Python是通过制表符(缩进)来代替Java中的括号的.</font>*  

2.双分支结构  
```Python
#双分支
if(表达式):
    <语句块>
else:
    <语句块>
```

3.多分支结构  
```Python
#多分支
if(表达式):
    <语句块>
elif:
    <语句块>
elif:
    <语句块>
else:
    <语句块>
```

## 3.3 循环结构  
**目录:**  
3.3.1 for循环  
3.3.2 while循环  
3.3.3 continue和break  

### 3.3.1 for循环  
**目录:**  
3.3.1.1 数组型for循环 
3.3.1.2 for循环+range函数  
3.3.1.3 for循环的else  

#### 3.3.1.1 数组型for循环 
```Python
for i in [array]: #代表的意思是,for循环会每次从array数组中依次获取一个元素赋值给变量i,然后执行下面的语句块.当然变量i的名称可以任定.
    <语句块>
```
#### 3.3.1.2 for循环+range函数  
1.range函数简介  
`range(int) return int[]` 产生一个等差数列,数组的下标从0开始,长度为args0.可以用该函数指定for循环中的下标.

2.在for循环中使用range函数  
```python
for i in range(): #这是一种更常见的写法
    <语句块>
```

3.例子  
```python
for i in range(5):
    print(i)
```
*结果:上述代码会打印0-4*  

4.range函数详解  
`range(int,int,int) return int[]` 重载方法,args0为等差数列索引的起始值,等差数列最后一个元素的值为args1-1,args3为等差数列的公差.例如

#### 3.3.1.3 for循环的else 
```python

for i in range():
    <语句块>
else:
    <语句块> 
```
这个语法的作用是,当执行完整个for循环正常执行结束后再执行一次else:后面的语句块.乍一看这个语法很没有道理,但实际上在else语句块中是可以使用变量i的,也可以使用该方法的内部定义的局部变量.如果只是单纯的跳出for循环后执行语句,是无法访问到变量i的.注意如果for循环在执行的过程中执行的break语句,那么算法for没有被正常执行结束,后面的else语句就不会被执行.  


### 3.3.2 while循环  
1.语法结构  
```python
while(表达式):
    <语句块>
else:
    <语句块>
```

### 3.3.3 continue和break  
1.示例  
```Python
for i in [array]
    if(...)
        #doSomething...
        break #退出循环
```
```Python
for i in [array]
    if(...)
        #doSomething...
        continue #跳过本次循环
```

2.while死循环  
如果指定`while(Ture)`则为死循环,在Python中while的条件表达式和C语言一样,可以是数值类似  
任何非0的数值的效果相当于True,即`while(1)`或`while(2-1)`都是死循环  
0值的效果相当于False,例如:`while(0)`或`while(1-1)`都不会执行语句  
同理这个表达式的逻辑也适用于if语句的表达式.

## 3.4 推导式  
1.列表推导式  
列表推导式用于快速生成一个列表  
其基本格式为:`[out_exp_res for out_exp in input_list if condition]`  
* `out_exp_res`:列表生成元素表达式,可以是有返回值的函数,注意变量名一定是从后面的`out_exp`取得的
* `for out_exp in input_list`:迭代input_list将out_exp传入到 out_exp_res表达式中
* `if condition`:条件语句,可以过滤列表中不符合条件的值(如果没有可以不写)

```python
>>> names = ['Bob','Tom','alice','Jerry','Wendy','Smith']
# 注意这里前面的name和后面for后面的name对应,如果不需要转大写,就直接写成
# new_names = [name for name in names if len(name)>3]
>>> new_names = [name.upper() for name in names if len(name)>3]
>>> print(new_names)
['ALICE', 'JERRY', 'WENDY', 'SMITH']
```
上述代码是滤掉长度小于或等于3的字符串列表,并将剩下的转换成大写字母  

2.字典推导式

3.集合推导式

4.元组推导式


# 4.函数  
**目录:**  
4.1 函数的定义  
4.2 导入函数库  
4.3 常用函数  

## 4.1 函数的定义  
**目录:**  
4.1.1 函数的基本定义方式  
4.1.2 可选参数  
4.1.3 可变参数  
4.1.4 函数嵌套定义与调用  
4.1.5 函数lambda定义  
4.1.6 类型提示  

### 4.1.1 函数的基本定义方式 
1.函数定义方式  
```Python
def function(args0,args1...):
    <函数体>
    return <返回值> 
```  

2.注意事项  
* Python中函数的返回值类型不需要在方法头处声明  
* 如果函数没有return关键字,也就是方法没有返回值,此时Python会自动返回一个空参数  
* 如果函数不写return语句,那么函数体将不能为空,否则会报错
* 如果想指定返回一个空,则写上return语句但不写返回值就行

### 4.1.2 可选参数  
1.函数定义  
```Python
def function(args0,args1...,agrs3=1,args4="String"): 
    <函数体>
    return <返回值>
```

在非可选参数的后面,即这里的args0,args1为非可选参数即方法调用时<font color="#00FF00">必须指明具体值的参数</font>  
再其后面可以有<font color="#FF00FF">可选参数</font>,例如args3和args4,除了声明形式参数之外,这两个参数还直接用赋值符号给了一个默认值,这种参数就称作可选参数,在调用函数时,如果没有指定可选参数,则函数会自动使用参数的默认值  


### 4.1.3 可变参数  
1.*args接收无名字的位置参数  
```Python
def function(*args): #可变参数args,这个可变参数实际上就是一个数组(元组)
    <函数体>
    return <返回值>
```

```python
def test_args(*args):
    print(args)

test_args(1, 2, 3, "hello")  # 输出: (1, 2, 3, 'hello')
```

2.**kwargs接收有名字的关键字参数  
```python
def test_kwargs(**kwargs):
    print(kwargs)
    
test_kwargs(name="张三", age=18, city="北京") 
# 输出: {'name': '张三', 'age': 18, 'city': '北京'}
```
接收任意个、有名字的参数(即键值对key=value),它会把它们打包成一个字典  


### 4.1.4 函数嵌套定义与调用  
```Python
def function():
    function2() #在这里也可以调用
    def function2(): #嵌套函数
        function() #可以在function2函数体内调用function,当然这两个函数自已递归调用自已都是可以的.
    function2() #可以在function函数体内调用function2()
    return <返回值>
```

### 4.1.5 函数lambda定义  
1.概述  
Python中`lambda`是用来定义<font color="#00FF00">匿名函数</font>的关键字,一般用于编写简短、一次性的函数  

2.定义格式  
`[point] = lambda [parameter_list]: [expression]`  
* `point`是指针,后续可以使用该指针访问这个函数
* `parameter_list`是参数列表,和正常的函数参数列表一样
* `expression`一行表达式,此处只能是表达式不能是语句,且表达式作为函数的返回值

### 4.1.6 类型提示  
1.类型提示的由来  
在Python3.5之后,Python也可以拥有类型提示的能力,这帮助维护大型项目  

2.基本语法  
在变量或参数后面加冒号`:`  
在函数后面加箭头`->`表示返回值  
```python
# 1.变量类型提示
age: int = 18
name: str = "张三"

# 2.函数参数与返回值类型提示
def add(a: int, b: int) -> int:
    return a + b

# 3.类属性提示
class Model:
    channels: int
    learning_rate: float = 0.001
```

3.复杂类型的提示  
```python
# Python3.9之后可以不引入该模块
from typing import List, Dict, Tuple, Optional, Union, Any

# List:表示列表,里面装的都是int
def process_data(data: List[int]) -> None:
    pass

# Dict:表示字典,键是str,值是float
scores: Dict[str, float] = {"张三": 95.5, "李四": 88.0}

# Optional:表示这个参数可以是某类型,也可以是 None
def get_name(user_id: int) -> Optional[str]:
    return "张三" if user_id == 1 else None

# Union:表示可以是多种类型中的一种(新版本也可以用 | 替代)
def get_id(value: Union[int, str]) -> int:
    pass

# Any:表示任意类型（放弃提示）
def print_anything(data: Any) -> None:
    print(data)
```

## 4.2 导入函数库  
1.函数库导入和使用方法
`import [library]` 导入一个函数库,在Python中要使用一个函数库中的函数时必须在函数前加上库名,例如我导入了math库,如果我要使用math库中的pow方法则必须这样调用<font color="#00FF00">math.pow()</font>

2.静态导入
`from [library] import [method]` 导入一个函数库的一个方法,使用这种方式导入类似Java中的静态导入.使用这种方法会导入目标函数库的某个方法,此时再使用函数库中的方法时就不需要在函数名前加上函数库名了  
比如含有语句`from math import pow`,此时直接调用<font color="#00FF00">pow()</font>即可,不需要加上函数库的前缀名称  

3.导入全部函数  
特别地,当上述的[method]为\*时,即`from [library] import *`相当于把目标函数库的所有方法一次性全部导入  
*提示:这种用法一般不推荐使用*  

4.导入函数库并起别名  
`import [library] as m` 导入一个函数库,并给函数库一个别名,假如指定`import math as m` 此时调用math库中的方法,只需要<font color="#00FF00">m.abs()</font>即可  



## 4.3 常用函数  
* `print(String...) return void` 控制台输出,不同类型的内容不能通过+进行拼接,+只能实现字符串与字符串的拼接,该方法内部是一个可变参数,会依次把变量输出到标准输出流,从而解决多个类型不同的变量的打印.并且该方法会给每个输出的参数之间添加一个空格.
* `print(String,end="something")` 重载方法,可以通过end="..."来指定print语句的结尾符号,如果不指定默认就是\n换行.
* `input(String) return String` 从标准输入流中读取用户的输入,并且在阻塞读取输入之前先打印args0,提示用户当前输入所代表的含义,并且方法的返回值是一个**字符串**
* `eval(String) return int` 将一个字符串转为int类型
* `round(float,int) return float` 将一个浮点值四舍五入,args0为待四舍五入的浮点值,args1为小数点位的个数,函数方法返回一个浮点值.
* `format(float,String) return String` 格式化一个数值,args0可以是int也可以是float,args1为格式化的格式.方法的返回值为String类型.
* 例子:`format(number, ".2%")` 代表将float浮点值number保留两位小数,并且添加一个%作为结尾结尾,如果想要3位小数就将保留3位小数,如果改成.0就不会产生小数点了.
* `len(T[]) return int` 返回args0数组的长度,agrs0也可以传入列表、元组.
* `range(int) return int[]` 产生一个等差数列,数组的下标从0开始,长度为args0.可以用该函数指定for循环中的下标.
* `range(int,int,int) return int[]` 重载方法,args0为等差数列索引的起始值,等差数列最后一个元素的值为args1-1,args3为等差数列的公差.例如:`range(100,0,-1)`注意没有规定说args0必须小于args1,这里产生的序列为100,99,98...1
* `chr(int) return char` 将一个整型转为字符型.
* `ord(char) return int` 该函数是chr的反函数,即获取到args0对应的ASCII码值.
* `type(Object) return Type` 判断args0参数的数据类型.
* `set(Object[]) return set` 创建一个集合,Python中允许通过set方法将一个可迭代的数据类型转为set集合,例如:<font color="#00FF00">字符串、列表、元组、range()</font>等
* `list(Object[]) return list` 创建一个列表,注意必须传入一个可迭代的集合,也就是必须是一个数组,下面的几个方法都是如此.
* `tuple(Object[]) return tuple` 创建一个元组
* `dict(key = value,key = value) return dict` 创建一个字典
* `max(Object) return Object` args0为一个列表,返回列表中的最大值,注意列表中的各个元素之间必须是可比较的.
* `max(Object) return Object` args0为一个列表,返回列表中的最小值,注意列表中的各个元素之间必须是可比较的.



# 5.异常  
**目录:**  
5.1 捕获异常  

## 5.1 捕获异常  
```Python
try: #捕获语句块中所产生的所有异常
    <语句块>
except:
    <语句块>/pass #语句块这里可以放产生异常后要执行的语句,如果填的是pass则代表不做任何操作.
```

# 6.常用库  
6.1 Turtle库  
6.2 Time库  
6.3 Random库  
6.4 Random库  
6.5 numpy库  
6.6 IO流  
6.7 jieba库  
6.8 worldcloud库  
6.9 openpyxl库  
6.10 Tkinter  
6.11 PyTorch  

## 6.1 Turtle库  
1.概述  
首先导入函数库`import turtle`  
Turtle库实际上就是小时候用的小海龟,turtle库是由一个窗口构成的,窗口内就是一个画布,画布上有一个小海龟,小海龟最有它的起始坐标和朝向.

2.常用方法  
* `setup(int,int,int,int)` 该方法用于设置turtle画布的大小和位置,args0表示画布的宽度,args1表示画布的高度,args2表示窗口在屏幕x轴上的坐标,args3表示窗口在屏幕上y轴的坐标.args2和args3是可省略的,如果省略则默认会在屏幕的中心.
* `forwar(float)` 向当前画笔方向移动args0像素长度
* `backward(float)` 向当前画笔反方向移动args0像素长度
* `right(float)` 当前画笔朝向顺时针转动args0度
* `left(float)` 当前画笔朝向逆时针转动args0度
* `penup()` 提起画笔,若调用该命令之后,画笔的所有移动都不会绘画,直到下次调用pendown()方法为止.
* `pendown()` 放下画笔,和penup()方法的作用正好相反.
* `speed(int)` 调整画笔的速度,args0的范围为[0,10],注意0和10的速度是一样的.
* `circle(int)` 画圆,半径为正(负)表示圆心在画笔的左边(右边),也就是在画笔朝向的左侧(右侧)画圆.
* `circle(int,int)` args1为画圆弧为多少度的圆,默认值是360°,如果传90就会画四分之一个半圆.
* `pensize(int)` 设置画笔的粗细
* `pencolor(String)` 设置画笔的颜色,传入一个String值代表画笔的颜色,可以传入green、red这种字符串,也可以传入一个代表16进制值的字符串,例如#ffffff.
* `pencolor(float,float,float)` 重载方法,传入一个代表RGB三元组的浮点值,用这三个浮点值参数来指定对应的RBG值.
* `fillcolor(String)` 绘制图形的填充颜色
* `write(String)` 在画笔处写入文字
* `write(String,font=(String,int,String))` 重载方法,通过args1参数来设置字体,args1.0参数代表选择哪种字体,args1.1代表字体的大小,args1.2代表字体的特殊格式,例如normal、bold等.例如:`write("Hello World",font=("Arial",20,"normal"))` <font color="#009933">#表示在箭头处书写一个Hello World,并且指定字体为Arial,字体Size为20,字体的格式为普通.</font>
* `begin_fill()` 准备填充图形,也就是说如果画笔接下来画的线条能构成一个封闭区域,那么就用指定的颜色填充该区域.
* `end_fill()` 填充完成
* `hideturtle()` 隐藏箭头显示
* `showturtle()` 显示箭头

## 6.2 Time库  
1.概述  
首先导入函数库`import time`
time库提供各种操作时间的函,一般有两种表示时间的方式
(1)时间戳的方式(相对于1970.1.1 00:00:00以秒计算的偏移量),时间戳是唯一的
(2)以数组的形式表示

2.Time库常用方法  
* `localtime(float) return struct_time` 这个函数的作用是将时间戳args0所代表的时间(从1970.1.1 00:00:00开始),转换为当前时区的时间结构,返回的是一个元组.如果没有提供args0参数,系统默认会以当前时间的时间戳作为参数.
* `time() return float` 该方法会把从纪元以来的秒数作为一个float值返回. 
* `ctime(float) return String` 将一个时间戳转换为一个时间的字符串.<font color="#00FF00">Thu Dec  8 20:11:46 2022</font>
* `sleep(int)` 让程序休眠args0秒
* `strftime(String,float)` 将args1时间戳所代表的时间,按照args0指定的格式进行输出.例如:
```Python
struct_time = time.strftime("%Y-%m-%d %H:%M:%S,%A,%B",time.localtime())
print(struct_time) #输出的结果为2022-12-01 21:04:39,Thursday,December
```
* `gmtime(float) return struct_time` 函数将一个时间戳转换为UTC时区.<font color="#00FF00">time.struct_time(tm_year=2022, tm_mon=12, tm_mday=8, tm_hour=12, tm_min=13, tm_sec=19, tm_wday=3, tm_yday=342, tm_isdst=0)</font>

## 6.3 Random库  
1.概述
首先导入函数库`import random`  
用于生成伪随机数
* random常用方法:
* `random() return float` 生成一个<font color="#00FF00">[0,1)</font>之间的随机浮点数
* `uniform(float,float) return float` 生成一个<font color="#00FF00">[args0,args1)</font>之间的随机浮点数
* `randint(int,int) return float` 生成一个<font color="#00FF00">[args0,args1)</font>之间的随机整型
* `randrange(int,int,int) return int` 生成一个<font color="#00FF00">[args0,args1)</font>之间的随机整型,并且随机数的步长为args2.意思是从args0开始下一个可能的随机数是args0+args2.再下一个是args0+args2*2一直下去.例如:`random.randrange(1,100,2)`最终能生成的随机数只有可能是<font color="#00FF00">1,3,5,7...100</font>.
* `choice(T[]) return T` 从args0数组中随机选取一个元素并返回.
* `choice(T[],k=int) return T[]` 从args0数组中随机选取k个元素并返回,注意这里是Python的语法,args1必须是以k=int的形式指定个数,例如k=3这种形式.另外该方法随机选取是允许有重复的.
* `shuffle(T[]) return void` 将数组中的元素打乱,会修改原有序列,注意该方法没有返回值,是直接修改原数组对象顺序,例子
  ```Python
  import random
  array = [1,2,3,4,5]
  random.shuffle(array)
  print(array) #输出打乱之后的array数组顺序
  ```
* `sample(T[],k=int) return T[]` 该方法类似choice,但是该方法返回的是args0的子序列,即该方法从args0中随机选取args1个元素构成子序列并返回,所以该方法的元素是不允许有重复的.条件:<font color="#00FF00">args1<len(args0)</font>

## 6.4 GPIO库
1.概述
首先导入函数库`import RPI.GPIO`  
Python实际上也是可以控制硬件的,比如树莓派这种,要控制树莓派必须先导入GPIO库,然后做相应的操作  

## 6.5 numpy库  
**目录:**  
6.5.1 numpy和matplotlib概述  
6.5.2 numpy  
6.5.3 matplotlib  

### 6.5.1 简介  
1.numpy概述
首先安装`pip install numpy`  
导入函数库`import numpy`  
numpy库是用于做科学计算所使用的包

2.matplotlib概述 
首先安装`pip install matplotlib`
导入函数库`import matplotlib.pyplot`
matplotlib库是Python中用于绘图的包,使用matplotlib可以轻松实现绘制图形和实现数据的可视化  

3.numpy库和matplotlib库常用方法:
* `numpy.linspace(int,int,int) return T` 生成X轴的数据,args0为X轴坐标的起点,args1为X轴坐标的终点,args2为X轴上有多少个点.
* `numpy.pi`
* `numpy.sqrt()` 计算各个元素的平方根
* `numpy.square()` 计算各个元素的平方
* `numpy.exp()` 计算各个元素的指数e的x次方e^x
* `numpy.pow()` 对数组中的每个元素进行给定次数的指数值x^a
* `numpy.sin()` 正弦函数
* `numpy.cos()` 余弦函数
* `numpy.tan()` 正切函数
* `matplotlib.pyplot.plot(T,T,String)` 绘制(args0,args1)曲线,args2为曲线颜色,例如:r--代表红色,b-- 代表蓝色
* `matplotlib.pyplot.title(String)` 给函数一个标题,支持数学表达式
* `matplotlib.pyplot.show()` 展示

### 6.5.2 numpy
**目录:**
6.5.2.1 numpy进行算术运算  
6.5.3.2 N维数组  
6.5.4.3 广播  
6.5.5.4 访问元素  
6.5.5.5 常用方法  

#### 6.5.2.1 numpy进行算术运算  
```python
x = np.array([1.0,2.0,3.0])
y = np.array([2.0,4.0,6.0])
x + y # 对应元素相加,输出为([3,6,9])
x - y # 对应元素相减
```

#### 6.5.3.2 N维数组  
1.创建N维矩阵  
numpy不仅可以生成一维数组,还可以生成多维数组  
```python
A = np.array([1,2],[3,4])
print(A)
# 输出结果为
# 1 2
# 3 4

A.shape
# 输出结果为 (2,2)

A.dtype
# 输出结果为dtype('int64')
```
上述代码生成了一个2x2的矩阵,矩阵A的形状可以通过shape来查看,矩阵元素的数据类型可以通过dtype查看  

2.N维矩阵的算术运算  
```python
B = np.array([3,0],[0,6])
A + B
# 输出结果为
# 4 2 
# 3 10

A * B
# 输出结果为
# 3 0
# 0 24

A * 10
# 输出结果为
# 10 20 
# 30 40
```

#### 6.5.4.3 广播  
1.概述
在[[Python#653-n维数组]]的例子中发现,2*2的矩阵A可以和10进行乘法运算,在这个例子中标量10被扩展成了2x2的形状,然后再与矩阵A进行乘法运算,这个功能就称之为<font color="#FF00FF">广播</font>  

2.例子  
```python
A = np.array([1,2],[3,4])
B = np.array([10,20])
A * B
# 输出结果为
# 10 40 
# 30 80
```
在上述例子中,一维数组B变成了和二维数组A相同的形状,然后再进行计算,实际上它这里是这么算得  
1 2 10 20 = 10 20 
3 4 10 20 = 30 80 

#### 6.5.5.4 访问元素  
1.手动访问
元素的索引从0开始  
```python
X = np.array([51,55],[14,19],[0,4])
print(X)
# 输出结果为
# 51 55
# 14 19
# 0 4

X[0]
# 访问第0行,输出结果为 array([51,55])

X[0][1]
# 访问(0,1)元素,输出结果为55 实际上这里的访问和数组很类似
```

2.使用for访问
```python
for row in X:
    print(row)

# 输出结果为
# 51 55
# 14 19
# 0 4
```

3.使用数组访问各个元素  
```python
X = X.flatten() #将X转为一维数组
print(X)
# 输出结果为[51 55 14 19 0 4]

X[np.array([0,2,4])] # 获取索引为0、2、4的元素
# 输出结果为array([51,14,0]) 
```
*提示:这种标记法要学会,使用np.array([0,2,4])的这种方式创建一个数组,该数组的值就作为访问X数组的索引*

4.获取大于15的元素  
*提示:这里使用类似上面3的技巧*
```python
X > 15
# 输出结果为 array([True,True,False,True,False,False],dtype=bool)

X[X > 15]
# 输出结果为 array([51,55,19])
```
*提示:先使用X>15从X中筛选出所有满足大于15的元素,并创建一个用于访问的新数组,再用该数组去访问X本身*  

#### 6.5.5.5 常用方法  
* `np.ndim(args)` 查看数组维数
* `A.shape` 查看数组A的形状
* `A[0].shapde` 查看数组A第0维的形状
* `np.dot(A,B)` 将数组A和数组B进行乘法运算,注意如果直接用A\*B则是两个数组的各个元素对应相乘

### 6.5.3 matplotlib  
**目录:**  
6.5.3.1 绘制sin图形  
6.5.3.2 追加cos图形  
6.5.3.3 显示图形  

#### 6.5.3.1 绘制简单图形  
1.绘制sin函数的代码  
```python
# coding: utf-8
import numpy as np
import matplotlib.pyplot as plt

# 生成数据
x = np.arange(0, 6, 0.1)
y = np.sin(x)

# 绘制图形
plt.plot(x, y)
# 注意这里的代码和原版不一样,因为Linux环境下的图形设置相关,所以这里改为将结果保存为一张图片
plt.savefig("sin_graph.png")
```

2.解释  
这里使用arrange方法生成了[0,0.1,0.2...,5.8,5.9]的数据x,然后对x的各个元素应用sin函数,将x的数据传给plt.plot方法,然后绘制图形,最终输出为一张图片  
![sin图形](resources/Python/1.png)  

#### 6.5.3.2 追加cos图形  
1.追加cos函数的代码  
```python
# coding: utf-8
import numpy as np
import matplotlib.pyplot as plt

# 生成数据
x = np.arange(0, 6, 0.1) # 以0.1为单位,生成0到6的数据
y1 = np.sin(x)
y2 = np.cos(x)

# 绘制图形
plt.plot(x, y1, label="sin")
plt.plot(x, y2, linestyle = "--", label="cos")
plt.xlabel("x") # x轴的标签
plt.ylabel("y") # y轴的标签
plt.title('sin & cos')
plt.legend()
plt.savefig("sin_cos_graph.png")
```

2.解释  
在刚才的sin图形的基础上追加cos函数的图形,并尝试使用pyplot的添加标题和X轴标签名等其他功能  
![cos图形](resources/Python/2.png)  

#### 6.5.3.3 显示图形  
1.显示图形的代码  
```python
# coding: utf-8
import matplotlib.pyplot as plt
from matplotlib.image import imread

img = imread('../dataset/lena.png') #读入图像,路径要正确
plt.imshow(img)

plt.show()
```

2.结果  
![效果](resources/Python/3.png)  
按照道理来说,上述图像就会显示你选择的那个图形,但是现在我这里的Linux环境暂时不太好整  

## 6.6 IO流  
1.概述  
Python按文件中数据的组织形式把文件分为文本文件和二进制文件两类
文本文件存储的是常见的字符串,常规字符串是指记事本或其它编辑器能正常显示、编辑并且人类能够直接阅读和理解的字符串
二进制文件把对象内容以字节串(byte)进行存储,需要使用专门的软件打开,常见的例如图像文件、音频文件等等  

2.常用方法  
`open(String,String,String) return File` 打开一个文件,args0为文件的路径,args1为打开文件的格式,args2指定文件的编码.其中args1的取值为:
| 打开模式 |                           含义                            |
|:--------:|:---------------------------------------------------------:|
|    r     |  只读默认,如果文件不存在返回FileNotFoundError异常,默认值  |
|    w     |     覆盖写模式,文件不存在则创建,存在则完全覆盖源文件      |
|    x     | 创建写模式,文件不存在则创建,存在则返回异常FileExistsError |
|    a     |  追加写模式,文件不存在则创建,存在则在源文件最后追加内容   |
|    b     |                      二进制文本模式                       |
|    t     |                    文本文件模式,默认值                    |
|    +     |     与r/w/x/a一同使用,在原功能基础上同时增加读写功能      |
* `close()` 关闭文件的IO流
* 使用with as代码块中关闭文件,在with as代码块结束后自动释放资源,这种语法格式就类似Java的新增语法try(InputStream...)catch例如:
```Python
with open("path...") as file #读取path路径的文件,并且命名变量未file,使用with as代码块是不需要我们设置文件的打开操作,也不需要我们手动关闭文件的,会自动关闭.
    data = file.read()
```
* `read(int) return String` 从文件中读取整个文件内容,如果给出参数,读取前size长度的字符串或字节流,如果不给参数则读取整个文件.
* `readline(int) return String` 从文件中读入一行内容,如果给出参数,读取该行前size长度的字符串或字节流,该方法可以多次调用以此来读取多行.
* `readlines(int) return String[]` 从文件中读入所有行,以每行为元素形成一个列表,也就是该将读取的每行的内容放入一个列表中,可以通过返回值的索引来访问每行的内容,如果指定了args0则会读取指定的字节数.
* `write(String)` 向文件写入一个字符串或字节流(字节流只能是二进制文件)
* `writelines(String[])` 将一个字符串列表写入文件

## 6.7 jieba库
1.概述
首先安装`pip install jieba`
导入函数库`import jieba`
jieba是优秀的中文分词第三方库,jieba支持三种分词模式:①分词模式②全模式③搜索引擎模式  
jieba支持繁体分词、支持自定义词典  

2.三种模式  
* 精确模式:试图将句子最精确地切开,适合文本分析.
* 全模式:把句子中所有的可以分词的词语扫描出来,速度非常快,但不能解决歧义.
* 搜索引擎模式:在精确模式的基础上,对长词再次切分,提高召回率,适合用于搜索引擎分词.

3.常用函数
* `lcut(String,cut_all=True) return String[]` args0为需要分词的字符串,cut_all代表我们所采取的分词模式,该方法的返回值是一个列表

## 6.8 worldcloud库
1.概述
首先安装`pip install jieba`
导入函数库`import jieba`

## 6.9 openpyxl库
1.概述
导入函数库`from openpyxl import load_workbook`

2.例子
```Python
workbook = load_workbook("path") #加载Excel文件
sheet = workbook.active #获取到活跃的表,因为一个Excel文件可以有多少工作表的缘故,获取到当前正打开的某个工作区.
print(sheet["A2"].value) # 打印表格中A2的数据
```

## 6.10 Tkinter
1.概述
导入函数库`import tkinter`
Tkinter是Python自带的GUI图形编程的模块  

2.常用方法
```Python
import tkinter
root = tkinter.Tk()
root.title("Title") #设置窗口标题
root.geometry("600x400") #设置窗口大小为600x400
root.config(bg="red") #设置背景颜色为红色

#1、button
def listener():
    print("按钮被点击")

button = tkinter.Button(root, text="background",
                        width=15, height=2, command=listener) #创建一个button,args0为窗口对象,args1为按钮的文字,args2位按钮的宽度,args3位按钮的高度,args4为按钮点击之后的监听函数
button.place(x=200, y=100) #设置按钮的位置

root.mainloop() #进入消息循环,这样窗口就会等待用户的关闭事件
```

## 6.11 PyTorch  
1.安装  
注意由于当前使用虚拟环境,所以需要对pyproject.toml文件进行如下编辑  
```toml
[[tool.uv.index]]
name = "pytorch-cu128"
url = "https://download.pytorch.org/whl/cu128"
explicit = true

# 第二个源:你的私有包仓库
[[tool.uv.index]]
name = "my-private"
url = "https://your-private-repo.example.com/simple"
explicit = true

[tool.uv.sources]
torch = [{ index = "pytorch-cu128" }]
torchvision = [{ index = "pytorch-cu128" }]
some-private-pkg = [{ index = "my-private" }]
```

1.1 tool.uv.index解释  
`[[tool.uv.index]]`可以写多个,每个块定义一个新的仓库地址  
`name`必须唯一,它给这个源起一个名称,方便后面在`[tool.uv.sources]`中引用  
`url`指定
`explicit = true`关键,它表示这个源不会被自动搜索

1.2 tool.uv.sources解释  
告诉UV谁去哪个源找,这里明确了`torch`和`torch`这两个包,只能从`pytorch-cu128`这个源解析和安装

1.3 安装pytorch依赖  
在pyproject.toml文件中添加完源之后还不算正式安装,只有出现在`dependencies`中的内容才算当前项目的依赖,所以此时推荐先`add`再`sync`  
`add`命令会把依赖写进`dependencies`中,执行`uv add torch torchvision`然后再执行`uv sync`即可完成依赖安装

1.4 安装其它依赖  
比如执行`uv add pandas`会自动去默认的PyPI下载`pandas`不会去碰当前配置的PyTorch CUDA源头




# 10.Python  
**目录:**  
10.1 内置编辑器  
10.2 pip  
10.3 uv  

## 10.1 内置编辑器
1.概述  
Python内置的编辑器叫IDLE,是默认安装的

2.界面  

## 10.2 pip  
1.概述  
pip是一个包管理工具,主要用来安装、更新和卸载Python的第三方库  

2.常用命令  
* `python -m pip install --upgrade pip` 升级pip
* `pip install [library]` 通过pip安装(下载)一个Python库
  * `library`:库的名称
* `pip list` 查看当前安装的Python库
* `pip show [library]` 查看某个库的详细信息
  * `library`:库的名称
* `pip install --upgrade [library]` 更新指定库

3.在Linux上使用pip  
系统Python由apt管理,为了避免pip安装的包覆盖系统依赖,Linux会阻止你直接向系统环境安装第三方库  
所以需要给Python<font color="#00FF00">安装创建虚拟环境的能力</font>,可以在不污染系统Python环境的情况下学习和开发,在Linux中Python的运行环境分为两种  
(1) 系统环境,Kubuntu自己使用的Python及其依赖,尽量不要随意修改  
(2) 虚拟环境,为学习项目创建一个独立的Python环境,第三方库安装在里面,不会直接覆盖系统环境中的库

3.1 安装虚拟环境支持  
`sudo apt install python3-venv`

3.2 创建虚拟环境目录  
使用venv这种方式,相当于每个项目都有不同的环境,所以是基于项目的  
`cd "/home/lorianjay/root/software/dev/Project/Python Project/DeepLearning"` 进入目标项目(工作目录)  

3.3 创建虚拟环境  
`python3 -m venv .venv` 此时会在目录下生成`.venv`文件夹,它保存这个项目的虚拟环境

3.4 激活虚拟环境  
`source .venv/bin/activate`  

3.5 在虚拟环境中安装pip  
`python -m pip install numpy`  

3.6 退出虚拟环境  
`deactivate`  

## 10.3 uv  
1.概述  
uv有两个功能,管理不同的Python版本和项目的依赖,nv本身包含全局缓存,安装时默认使用`clone`所以它会重用那些已经下好的依赖,而不需要每个不同的虚拟环境都重复下载相同的依赖,从而帮助节省空间  
*提示:使用UV之后就不要再手动使用python创建虚拟环境了*  

2.安装  
[uv官方地址](https://github.com/astral-sh/uv)  
* `curl -LsSf https://astral.sh/uv/install.sh | sh`进行uv安装,注意这是Linux专用的命令  
* `uv self update`更新uv

2.1 安装目录  
安装目录会在安装成功后打印到控制台,一般为`~/.local/bin`下的`uv`和`uvx`命令

2.2 卸载  
卸载UV需要执行下述命令  
```shell
uv cache clean
rm -r "$(uv python dir)"
rm -r "$(uv tool dir)"
```

3.Python版本相关  
* `uv python list` 显示UV支持的所有的Python版本
* `uv python install [pythonVersion:cpython-3.14.4]` 安装某个Python版本
* `uv run -p [pythonVersion:3.13.18] [pythonFile]` 临时运行一个Python文件
* `uv run -p [pythonVersion:3.13.18] python` 使用交互界面使用Python

4.Python依赖相关  
4.1 创建UV工程  
以后创建新项目都需要使用UV来创建了,到新的项目下执行`uv init -p [pythonVersion:3.13.18]`命令初始化UV项目,当然也可以使用PyCharm来创建,推荐使用这种方式  
创建完成之后文件目录结构大概为
```shell
├── .git
├── .gitignore
├── .idea
├── pyproject.toml
├── .python-version ->存放Python版本
├── README.md
└── src
```

4.2 同步环境  
初始化项目之后现在还是没办法执行python脚本,因为还没有虚拟环境,通过执行`uv sync`来同步虚拟环境,UV会自动创建`.venv`文件夹

4.3 安装依赖  
`uv add [libName]` 执行该命令安装依赖,不需要再使用`pip install`命令了  
安装好的工程(项目级)依赖会被记录在pyproject.toml文件的`dependencies`内容中
`uv remove [libName]` 执行该命令删除依赖

4.4 依赖树  
执行`uv tree`显示依赖树  

5.添加镜像源  
将清华镜像添加到`~/.config/uv/uv.toml`文件的内容中,这个文件默认不存在需要手动创建  
```toml
[[index]]
url = "https://pypi.tuna.tsinghua.edu.cn/simple"
default = true
```

6.安装工具  
假设现在要使用ruff工具来检查代码是否符合规范,但是现在的环境中没有安装ruff  
第一个办法是把相用的工具当作依赖引入进来,比如执行`uv add ruff --dev`来引入ruff依赖,后面的`--dev`参数是避免打包项目的时候把ruff也一起打包,相当于限定作用域为dev环境,安装完成后就可以使用该工具了  
但是这种办法将工具和代码耦合了,ruff本质还是工具,所以使用第二种方法,执行`uv toll install [toolName]`将想要安装的工具(依赖)直接安装到<font color="#00FF00">系统中</font>,这里还是安装ruff工具,此时的ruff就是脱离工程独立运行的进程了,它作为命令存放到`~/.local/bin/ruff`,用该命令安装的工具是整个系统可用的,而且它会为每个工具建立自已的虚拟环境,所以不需要担心库之间的冲突  
<font color="#FF00FF">所以其实工具就是依赖</font>  

6.1 查看已经安装的工具  
`uv tool list` 查看已经安装的工具  
`uv tool uninstall [toolName]` 卸载工具  

7.打包项目  
现在将项目打包为一个可运行的程序,需要先在pyproject.toml文件中添加一个section
```yoml
[project.scripts]
[scriptName = "pythonFile:functionName"]
lstm = "lstm:main"
```
其中scriptName是打包后的运行的脚本名称,比如这里打包后的脚本名称是`lstm`,后面的pythonFile:functionName指定要运行哪个Python脚本的哪个函数  

`uv build`编辑好文件后执行该命令,把整个工程打包成whl文件,打包后的文件会放到项目的dist目录下,以.whl后缀结尾的文件,然后这个whl文件就可以发布到Python的软件仓库,有点像maven仓库,发布之后就可以使用上面介绍过的`uv tool install`或`uv add`命令来安装这个依赖  

7.1 举例  
假设这里进行打包,然后这里执行`uv tool install dist/lstm.whl`,因为在pyproject.toml文件中指定要生成一个叫`lstm`的可执行脚本,所以现在就可以直接使用`lstm`命令来执行该脚本文件了(因为tool安装是系统级的)
然后可以执行`uv tool uninstall lstm`来卸载这个工具  
