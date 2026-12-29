---
title: python
date: 2018-01-02 08:33:16
categories:
- A_初级
toc: true # 是否启用内容索引
---

# 黑马python教程

**参考**-128

> - [python语法基础](https://www.bilibili.com/video/BV1sHU9BmEne/?cid=34278674060&spm_id_from=333.788.videopod.episodes&vd_source=bd4c7d99d71adf64d6e88c65370e0247&p=4)

<img src="/img/2026-11-14_11-13-36.png" style="zoom:50%;" />

## 入门

**python环境安装**

> - 下载：[python官网下载](https://www.python.org/downloads/windows/)
> - 安装：右键管理员安装，勾选add to path，选择customize自定义安装，勾选install for all users，安装到D盘

**PyCharm开发工具**

> - 下载：[官网下载](https://www.jetbrains.com/zh-cn/pycharm/download/?section=windows)
> - 安装：右键管理员安装，打开新项目时，右上角设置当前目录env,勾选 "Inherit global site-packages"（可选，能复用全局已装的包）

**pip**

一、标准库

> - 内置标准库：time,math,random,csv,re,gzip，socket
> - 第三方标准库：PyPI仓库，读pepi。是官方和社区共同维护的仓库。有openai,requests,numpy,scipy,flask,matplotlib,pandas,streamlit,fastapi,pylab,lxml

二、第三方标准库安装

> - 安装：pip install openai
>
> - 常用命令：pip -V,pip list,pip show openai
>
>   pip install requests          # 安装
>   pip install requests==2.31.0  # 安装指定版本
>   pip uninstall requests        # 卸载
>   pip list                      # 查看已安装的库
>   pip install -i https://pypi.tuna.tsinghua.edu.cn/simple requests   # 用国内镜像加速

## 基础语法

> - 输入输出
> - 数据结构
> - 函数
> - 文件读写
> - 异常处理
> - 模块和包

### **初级语法**

1.1 第一个程序与注释

```python
# 这是单行注释，以 # 开头，程序不会执行

"""
这是多行注释
用三个双引号包起来
可以写很多行
"""

print("Hello, Python!")   # 打印一句话到屏幕，注释也可以写在代码后面
```

1.2 变量与赋值

变量就像一个"贴了名字的盒子"，用来存数据，**不需要提前声明类型**。

```python
name = "小明"      # 变量 name 里存了一个字符串
age = 18           # 变量 age 里存了一个整数
height = 1.75      # 变量 height 里存了一个小数

age = 19           # 变量可以随时改值
a, b, c = 1, 2, 3  # 同时给多个变量赋值
x = y = 0          # 多个变量赋同一个值

print(name, age)   # 输出：小明 19
```

**命名规则**：只能由字母、数字、下划线组成；不能以数字开头；区分大小写（`age` 和 `Age` 是两个变量）；不能用关键字（如 `if`、`for`）。推荐"小写字母+下划线"风格，如 `student_name`。

1.3 基本数据类型

```python
a = 10           # int   整数
b = 3.14         # float 浮点数（小数）
c = "你好"        # str   字符串（用引号包起来的文字）
d = True         # bool  布尔值，只有 True 和 False
e = None         # NoneType 空值，表示"什么都没有"

print(type(a))   # <class 'int'>，type() 可以查看变量的类型
print(type(c))   # <class 'str'>
```

1.4 类型转换

```python
age = "18"
print(int(age) + 1)     # 19，int() 把字符串转成整数

score = "99.5"
print(float(score))     # 99.5，float() 转成小数

num = 100
print("考了" + str(num) + "分")   # str() 转成字符串才能和文字拼接

print(bool(0))          # False，0、空字符串、None 都会转成 False
print(bool("abc"))      # True
```

1.5 运算符

```python
# 算术运算符
print(7 + 2)    # 9   加
print(7 - 2)    # 5   减
print(7 * 2)    # 14  乘
print(7 / 2)    # 3.5 除（结果一定是小数）
print(7 // 2)   # 3   整除（只留整数部分）
print(7 % 2)    # 1   取余数（常用来判断奇偶）
print(7 ** 2)   # 49  乘方（7的2次方）

# 比较运算符，结果是 True 或 False
print(5 > 3)    # True
print(5 == 3)   # False，注意：== 是比较，= 是赋值
print(5 != 3)   # True，!= 表示不等于

# 逻辑运算符
print(True and False)   # False，and 两边都真才真
print(True or False)    # True，or 有一边真就真
print(not True)         # False，not 取反

# 赋值运算符（简写）
n = 10
n += 5      # 等价于 n = n + 5
print(n)    # 15
```

1.6 字符串常用操作

```python
s = "hello python"

print(len(s))        # 12，len() 求长度（包含空格）
print(s[0])          # h，索引从 0 开始，取第 1 个字符
print(s[-1])         # n，负数索引从末尾数，-1 是最后一个
print(s[0:5])        # hello，切片：取索引 0 到 4（不含 5）
print(s[6:])         # python，从索引 6 取到结尾

print(s.upper())           # HELLO PYTHON，全大写
print(s.replace("python", "world"))  # hello world，替换
print("a,b,c".split(","))  # ['a', 'b', 'c']，按逗号拆成列表
print("-".join(["a", "b", "c"]))     # a-b-c，用 - 把列表拼成字符串

# 字符串拼接
name = "小明"
print("你好" + name)          # 你好小明
print("你好" * 3)             # 你好你好你好，字符串可以重复
```

1.7 条件语句 if

**Python 用缩进（4 个空格）表示代码归属，缩进错了程序就错。**

```python
score = 85

if score >= 90:
    print("优秀")          # 条件成立才执行这行
elif score >= 60:
    print("及格")          # 上面不成立，再看这个条件
else:
    print("不及格")        # 所有条件都不成立时执行

# 条件可以组合
age = 20
if age >= 18 and score >= 60:
    print("成年且及格")
```

1.8 循环语句

```python
# for 循环：把序列里的东西一个个取出来
for ch in "abc":
    print(ch)           # 依次输出 a、b、c

# range() 生成数字序列，常和 for 搭配
for i in range(5):          # 0,1,2,3,4（不含 5）
    print(i)

for i in range(1, 6):       # 1~5（起点含，终点不含）
    print(i)

for i in range(0, 10, 2):   # 0,2,4,6,8（第 3 个参数是步长）
    print(i)

# while 循环：条件为真就一直执行
count = 0
while count < 3:
    print("第", count, "次")
    count += 1          # 别忘了改变条件，否则死循环

# break 立即结束整个循环；continue 跳过本次、进入下一次
for i in range(10):
    if i == 3:
        continue        # 跳过 3
    if i == 6:
        break           # 到 6 就停止
    print(i)            # 输出 0 1 2 4 5
```

------

### **输入输出**

2.1 print() 输出

```python
print("你好")                    # 输出并自动换行
print("你好", "世界")            # 你好 世界，多个值默认用空格分隔
print("你好", "世界", sep="-")   # 你好-世界，sep 指定分隔符
print("不换行", end="")          # end 指定结尾，默认是换行 \n
print("接着上一行")              # 输出：不换行接着上一行
```

2.2 格式化输出（重点掌握 f-string）

```python
name = "小明"
age = 18
score = 95.5

# 方式一：f-string（Python 3.6+，最推荐，前面加 f，变量放 {} 里）
print(f"我叫{name}，今年{age}岁，考了{score}分")
print(f"明年{age + 1}岁")            # {} 里还能写表达式
print(f"保留两位小数：{score:.2f}")  # 95.50
print(f"百分比：{0.856:.1%}")        # 85.6%

# 方式二：format()（了解即可）
print("我叫{}，今年{}岁".format(name, age))

# 方式三：% 格式化（老代码常见，认识即可）
print("我叫%s，今年%d岁" % (name, age))
```

2.3 input() 输入

**最重要的坑：`input()` 拿到的永远是字符串，做数学运算前必须转换类型！**

```python
name = input("请输入你的名字：")   # 括号里是提示语，程序会停下来等你输入
print(f"你好，{name}")

age = input("请输入年龄：")
age = int(age)                   # 字符串转整数，才能加减
print(f"明年你{age + 1}岁")

# 也可以写成一行
height = float(input("请输入身高(米)："))
print(f"你的身高是{height}米")

# 一次输入多个值：用 split() 拆分
a, b = input("输入两个数，用空格隔开：").split()
print(int(a) + int(b))
```

2.4 综合小案例：简单计算器

```python
num1 = float(input("请输入第一个数："))
num2 = float(input("请输入第二个数："))
op = input("请输入运算符(+ - * /)：")

if op == "+":
    print(f"结果：{num1 + num2}")
elif op == "-":
    print(f"结果：{num1 - num2}")
elif op == "*":
    print(f"结果：{num1 * num2}")
elif op == "/":
    print(f"结果：{num1 / num2}")
else:
    print("不支持的运算符")
```

------

### **数据结构**

Python 有四种最常用的内置数据结构，先记住一句话概括：

- **列表 list**：一排编号的格子，能增能删能改，最常用。
- **元组 tuple**：打了封印的列表，创建后不能改。
- **字典 dict**：像查词典，通过"键"找"值"。
- **集合 set**：不重复、无序的元素筐，擅长去重和判断在不在。

3.1 列表 list：最常用，用 `[]` 表示

```python
# 创建
fruits = ["苹果", "香蕉", "橙子"]
nums = [1, 2, 3, 4, 5]
empty = []                     # 空列表

# 查：索引和切片（规则和字符串一样）
print(fruits[0])        # 苹果
print(fruits[-1])       # 橙子
print(nums[1:4])        # [2, 3, 4]
print(len(fruits))      # 3，元素个数
print("苹果" in fruits) # True，in 判断是否存在

# 增
fruits.append("西瓜")        # 末尾追加一个
fruits.insert(1, "葡萄")     # 在索引 1 处插入
fruits.extend(["桃", "梨"])  # 把另一个列表的元素逐个加进来

# 改
fruits[0] = "红苹果"         # 直接按索引赋值

# 删
fruits.remove("香蕉")        # 按值删除（只删第一个匹配的）
last = fruits.pop()          # 删除并"返回"最后一个元素
first = fruits.pop(0)        # 删除并返回索引 0 的元素

# 排序
nums = [3, 1, 4, 1, 5, 9, 2]
nums.sort()                  # 直接修改原列表，升序
nums.sort(reverse=True)      # 降序
new_nums = sorted(nums)      # sorted() 返回新列表，原列表不变

# 遍历（最常用写法）
for fruit in fruits:
    print(fruit)

for i, fruit in enumerate(fruits):   # 同时拿索引和值
    print(i, fruit)

# 列表推导式：一行生成列表（进阶但实用）
squares = [x ** 2 for x in range(5)]          # [0, 1, 4, 9, 16]
evens = [x for x in range(10) if x % 2 == 0]  # [0, 2, 4, 6, 8]
```

3.2 元组 tuple：不可修改，用 `()` 表示

```python
point = (3, 5)
colors = ("红", "绿", "蓝")
single = (1,)          # 注意：只有一个元素时必须加逗号，否则是 int

print(point[0])        # 3，可以索引、切片、遍历，和列表一样
# point[0] = 10        # 报错！元组创建后不能修改

# 解包：把元组里的值一次性拆给多个变量（非常常用）
x, y = point
print(x, y)            # 3 5

# 经典应用：交换两个变量
a, b = 1, 2
a, b = b, a
print(a, b)            # 2 1
```

**什么时候用元组？** 数据固定不变时（如坐标、颜色、日期），防止被误改。

3.3 字典 dict：键值对，用 `{key: value}` 表示

```python
# 创建：键 → 值，就像"姓名：小明"这样的对应关系
student = {"name": "小明", "age": 18, "score": 95}

# 查
print(student["name"])          # 小明，按键取值
# print(student["gender"])      # 报错！键不存在
print(student.get("gender"))            # None，get() 更安全
print(student.get("gender", "未知"))    # 未知，可给默认值

# 增 / 改（写法相同：键存在就是改，不存在就是增）
student["age"] = 19             # 修改
student["gender"] = "男"        # 新增

# 删
del student["score"]
age = student.pop("age")        # 删除并返回值

# 判断与统计
print("name" in student)        # True
print(len(student))             # 键值对个数

# 遍历（三种方式）
for key in student:                     # 遍历键
    print(key, student[key])

for value in student.values():          # 只遍历值
    print(value)

for key, value in student.items():      # 键和值都要（最常用）
    print(f"{key} = {value}")
```

**键的要求**：必须是不可变类型（字符串、数字、元组），列表不能当键；键不能重复。

3.4 集合 set：不重复、无序，用 `{}` 表示

```python
s = {1, 2, 3, 3, 2}
print(s)                 # {1, 2, 3}，自动去重
# print(s[0])            # 报错！集合无序，不能用索引

s.add(4)                 # 添加元素
s.remove(2)              # 删除元素（不存在会报错）
s.discard(100)           # 删除元素（不存在也不报错）
print(3 in s)            # True，成员判断非常快

# 最常用场景一：给列表去重
nums = [1, 2, 2, 3, 3, 3]
unique = list(set(nums))
print(unique)            # [1, 2, 3]

# 最常用场景二：集合运算
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}
print(a & b)   # {3, 4}          交集：两边都有
print(a | b)   # {1,2,3,4,5,6}   并集：合起来去重
print(a - b)   # {1, 2}          差集：a 有而 b 没有
```

3.5 嵌套使用与选择建议

数据结构可以互相嵌套，这是真实程序最常见的形态：

```python
# 列表里放字典：一个班级所有学生
students = [
    {"name": "小明", "score": 95},
    {"name": "小红", "score": 88},
]
for stu in students:
    print(f"{stu['name']} 考了 {stu['score']} 分")

# 字典里放列表：一个学生的多科成绩
scores = {"小明": [90, 85, 92], "小红": [88, 91, 79]}
print(scores["小明"][0])     # 90，先按键取列表，再按索引取元素
```

**选择口诀**：一堆同类东西用**列表**；固定不动用**元组**；要通过名字查找用**字典**；要去重或判断在不在用**集合**。

------

### **函数**

函数就是"把一段代码打包起个名字"，需要时喊名字就执行，避免重复写。

4.1 定义与调用

```python
# def 函数名(参数):
#     函数体（缩进）
#     return 返回值（可选）

def say_hello():
    print("你好！")

say_hello()          # 调用函数，必须加括号

def greet(name):                 # name 是参数（形式参数）
    print(f"你好，{name}！")

greet("小明")        # 输出：你好，小明！
greet("小红")        # 同一个函数，传不同值得不同结果
```

4.2 返回值 return

```python
def add(a, b):
    return a + b         # 把结果"交回"给调用者

result = add(3, 5)       # 用变量接住返回值
print(result)            # 8
print(add(10, 20))       # 30，返回值可以直接用

# return 和 print 的区别：print 只是显示，return 才能把结果拿去做后续计算
# 没有 return 的函数，默认返回 None

# 返回多个值（本质是返回元组）
def get_info():
    return "小明", 18

name, age = get_info()   # 解包接收
print(name, age)         # 小明 18
```

4.3 参数的四种形式

```python
# 1. 位置参数：按顺序一一对应
def introduce(name, age):
    print(f"{name}，{age}岁")

introduce("小明", 18)

# 2. 默认参数：不传就用默认值（默认参数必须放最后）
def greet(name, greeting="你好"):
    print(f"{greeting}，{name}")

greet("小明")                  # 你好，小明
greet("小明", "早上好")        # 早上好，小明

# 3. 关键字参数：按名字传，顺序无所谓
introduce(age=20, name="小红")

# 4. 不定长参数：参数个数不确定时
def total(*args):              # *args 把所有位置参数收成一个元组
    print(args)                # 例如 (1, 2, 3, 4)
    return sum(args)

print(total(1, 2, 3, 4))       # 10

def show_info(**kwargs):       # **kwargs 把所有关键字参数收成一个字典
    print(kwargs)

show_info(name="小明", age=18) # {'name': '小明', 'age': 18}
```

4.4 变量作用域

```python
x = 100                # 全局变量：函数外定义，到处都能读

def test():
    y = 10             # 局部变量：函数内定义，只在函数内有效
    print(x)           # 可以读全局变量 → 100
    print(y)

test()
# print(y)             # 报错！函数外访问不到局部变量

def change():
    global x           # 想在函数里修改全局变量，要用 global 声明
    x = 200

change()
print(x)               # 200
```

4.5 lambda 匿名函数

适合"只用一次的小函数"，常配合 `sorted` 等使用：

```python
# 普通写法
def add(a, b):
    return a + b

# lambda 写法：lambda 参数: 返回值
add = lambda a, b: a + b
print(add(3, 5))               # 8

# 实用场景：按字典的某个键排序
students = [{"name": "小明", "score": 95}, {"name": "小红", "score": 88}]
students.sort(key=lambda s: s["score"])   # 按 score 升序
print(students[0]["name"])                # 小红
```

4.6 常用内置函数

```python
nums = [3, 1, 4, 1, 5]
print(len(nums))          # 5，长度
print(max(nums))          # 5，最大值
print(min(nums))          # 1，最小值
print(sum(nums))          # 14，求和
print(sorted(nums))       # [1, 1, 3, 4, 5]，排序返回新列表
print(abs(-7))            # 7，绝对值
print(round(3.14159, 2))  # 3.14，四舍五入保留2位
print(type(nums))         # 查看类型
print(isinstance(3, int)) # True，判断是不是某类型

# enumerate 和 zip 是遍历好帮手
names = ["小明", "小红"]
scores = [95, 88]
for name, score in zip(names, scores):   # 两个列表配对遍历
    print(name, score)
```

4.7 综合案例：写一个成绩统计函数

```python
def analyze_scores(scores):
    """传入分数列表，返回统计结果字典"""   # 这叫文档字符串，说明函数用途
    return {
        "count": len(scores),
        "total": sum(scores),
        "average": sum(scores) / len(scores),
        "highest": max(scores),
        "lowest": min(scores),
    }

result = analyze_scores([90, 85, 92, 78])
print(f"平均分：{result['average']:.1f}，最高分：{result['highest']}")
# 输出：平均分：86.2，最高分：92
```

------

### 文件读写

5.0文件夹

```python
import os
# 如果文件夹不存在，则创建
if not os.path.exists('test.txt'):
    os.mkdir('test.txt')
```

5.1 打开文件：open() 与模式

```python
# open(文件路径, 模式, encoding="utf-8")
f = open("test.txt", "w", encoding="utf-8")
f.write("你好，文件！")
f.close()        # 用完必须关闭，否则内容可能没保存上
```

三种常用模式的区别，直接看代码注释：

```python
open("test.txt", "r")   # r = 只读（默认模式）
                        # 文件不存在：报错
                        # 文件已存在：从头读取

open("test.txt", "w")   # w = 写入
                        # 文件不存在：自动创建
                        # 文件已存在：【清空原内容】再写，要小心！

open("test.txt", "a")   # a = 追加
                        # 文件不存在：自动创建
                        # 文件已存在：保留原内容，在末尾接着写
```

**记忆口诀**：`r` 只看不改，`w` 推倒重写，`a` 往后接着写。另外 `encoding="utf-8"` 一定要写，否则中文可能乱码。

5.2 with 语句：推荐写法

`with` 会在代码块结束后**自动关闭文件**，不怕忘记 `close()`：

```python
# 写文件
with open("test.txt", "w", encoding="utf-8") as f:
    f.write("第一行\n")       # \n 是换行符，write 不会自动换行
    f.write("第二行\n")

# 读文件
with open("test.txt", "r", encoding="utf-8") as f:
    content = f.read()
    print(content)
```

5.3 读文件的三种方式

```python
# 方式一：read() 一次性读全部，得到一个大字符串（适合小文件）
with open("test.txt", "r", encoding="utf-8") as f:
    text = f.read()

# 方式二：readlines() 读全部行，得到列表（每行是一个元素，带换行符）
with open("test.txt", "r", encoding="utf-8") as f:
    lines = f.readlines()
    print(lines)          # ['第一行\n', '第二行\n']

# 方式三：逐行遍历（最推荐，大文件也不占内存）
with open("test.txt", "r", encoding="utf-8") as f:
    for line in f:
        print(line.strip())   # strip() 去掉行尾的换行符和空白
```

5.4 写文件与追加

```python
# w 模式：覆盖写入
with open("scores.txt", "w", encoding="utf-8") as f:
    f.write("小明,95\n")

# a 模式：追加，不清空旧内容（适合日志、持续记录）
with open("scores.txt", "a", encoding="utf-8") as f:
    f.write("小红,88\n")

# writelines() 一次写多行（不会自动加换行，要自己带 \n）
lines = ["小刚,90\n", "小美,92\n"]
with open("scores.txt", "a", encoding="utf-8") as f:
    f.writelines(lines)
```

5.5 读不存在的文件会报错

```python
try:
    with open("not_exist.txt", "r", encoding="utf-8") as f:
        print(f.read())
except FileNotFoundError:
    print("文件不存在，请先创建")
```

5.6 综合案例：成绩记录本（串起全部五章）

这个小程序用到了：变量、输入输出、列表字典、函数、文件读写。

```python
def add_score():
    """输入一名学生成绩，追加保存到文件"""
    name = input("姓名：")
    score = input("成绩：")
    with open("scores.txt", "a", encoding="utf-8") as f:
        f.write(f"{name},{score}\n")
    print("已保存！")

def show_scores():
    """读取文件，展示所有成绩并计算平均分"""
    students = []                          # 列表存字典
    try:
        with open("scores.txt", "r", encoding="utf-8") as f:
            for line in f:
                line = line.strip()
                if not line:               # 跳过空行
                    continue
                name, score = line.split(",")   # 按逗号拆分
                students.append({"name": name, "score": int(score)})
    except FileNotFoundError:
        print("还没有任何记录")
        return

    total = 0
    for stu in students:
        print(f"{stu['name']}：{stu['score']}分")
        total += stu["score"]
    print(f"平均分：{total / len(students):.1f}")

# 主菜单循环
while True:
    print("\n1.添加成绩  2.查看成绩  3.退出")
    choice = input("请选择：")
    if choice == "1":
        add_score()
    elif choice == "2":
        show_scores()
    elif choice == "3":
        print("再见！")
        break
    else:
        print("输入无效")
```

### 异常处理

6.1 什么是异常

程序运行过程中出错，Python 会“抛出异常”并中断执行。例如：

```python
# print(10 / 0)          # ZeroDivisionError: 除数不能为 0
# print(int("abc"))      # ValueError: 无法把 "abc" 转成整数
# print([1, 2][5])       # IndexError: 索引超出范围
# print({"a": 1}["b"])   # KeyError: 字典里没有这个键
# print(undefined_var)   # NameError: 变量没有定义
```

异常不处理，程序就直接崩溃退出。**异常处理就是提前告诉程序：出错了该怎么办，别崩。**

6.2 try / except 基本结构

```python
try:
    num = int(input("请输入一个整数："))
    print(f"你输入的是 {num}")
except ValueError:
    print("输入的不是整数！")
```

执行逻辑：`try` 里的代码正常执行就跳过 `except`；一旦出错，立刻跳到对应的 `except` 里执行，**程序不会崩溃**。

6.3 捕获多种异常

```python
try:
    a = int(input("被除数："))
    b = int(input("除数："))
    print(f"结果：{a / b}")
except ValueError:
    print("请输入数字！")
except ZeroDivisionError:
    print("除数不能为 0！")

# 多个异常也可以用括号写在一起，处理方式相同
try:
    a = int(input("输入数字："))
    print(10 / a)
except (ValueError, ZeroDivisionError):
    print("输入有误：要么不是数字，要么是 0")
```

6.4 获取异常信息：as e

```python
try:
    num = int("abc")
except ValueError as e:
    print(f"出错了：{e}")     # 输出：出错了：invalid literal for int() with base 10: 'abc'
```

6.5 捕获所有异常：except Exception

```python
try:
    result = 10 / 0
except Exception as e:            # Exception 是所有普通异常的父类，能兜住全部
    print(f"发生未知错误：{e}")
```

**建议**：新手调试可以用 `except Exception` 兜底，但正式代码应尽量写具体异常名，否则会把真正的问题也一起藏掉，很难排查。

6.6 else 与 finally

```python
try:
    num = int(input("输入一个数字："))
except ValueError:
    print("不是数字")
else:
    print(f"转换成功，数字是 {num}")   # try 没出错才执行
finally:
    print("无论如何都会执行")          # 不管成功失败都会执行
```

`finally` 最典型的用途是**释放资源**（关闭文件、断开连接）：

```python
f = open("test.txt", "w", encoding="utf-8")
try:
    f.write("写入内容")
finally:
    f.close()          # 即使写入出错，文件也一定会被关闭
```

6.7 主动抛出异常：raise

有时候不是程序出错，而是“数据不符合业务要求”，需要自己抛错：

```python
def check_age(age):
    if age < 0:
        raise ValueError("年龄不能为负数")   # 主动抛出异常
    return f"年龄合法：{age}"

try:
    print(check_age(-5))
except ValueError as e:
    print(f"校验失败：{e}")     # 校验失败：年龄不能为负数
```

6.8 自定义异常

业务复杂时，可以定义自己的异常类型，让错误更清晰：

```python
class BalanceError(Exception):        # 继承 Exception 就成了异常类
    """余额不足异常"""
    pass

def withdraw(balance, amount):
    if amount > balance:
        raise BalanceError(f"余额不足：余额 {balance}，想取 {amount}")
    return balance - amount

try:
    print(withdraw(100, 200))
except BalanceError as e:
    print(e)          # 余额不足：余额 100，想取 200
```

6.9 assert 断言

`assert` 用于调试时检查“某个条件必须成立”，不成立就抛 `AssertionError`：

```python
def divide(a, b):
    assert b != 0, "除数不能为 0"    # 条件为假就报错
    return a / b

print(divide(10, 2))     # 5.0
# divide(10, 0)          # AssertionError: 除数不能为 0
```

6.10 综合案例：健壮的输入函数

以后输入数字时，用它替代裸 `int(input())`，程序再也不会因为乱输入而崩：

```python
def get_int(prompt):
    """反复询问，直到用户输入一个合法整数"""
    while True:
        try:
            return int(input(prompt))
        except ValueError:
            print("输入无效，请输入整数！")

age = get_int("请输入年龄：")
print(f"明年你 {age + 1} 岁")
```

------

### 模块和包

7.1 什么是模块

**一个 `.py` 文件就是一个模块**。模块里可以放变量、函数、类，别的程序用 `import` 就能拿来用。

Python 自带大量标准库（安装好就有），也可以自己写模块，或用 pip 装第三方模块。

7.2 import 的三种写法

```python
# 写法一：导入整个模块，用"模块名.函数名"调用
import math
print(math.sqrt(16))        # 4.0，开平方
print(math.pi)              # 3.141592653589793

# 写法二：从模块里只导入需要的名字，直接调用
from math import sqrt, pi
print(sqrt(25))             # 5.0
print(pi)                   # 3.141592653589793

# 写法三：起别名，名字太长时好用
import math as m
print(m.sqrt(9))            # 3.0

from math import sqrt as 开方   # 别名甚至可以用中文（不推荐但合法）
print(开方(49))              # 7.0
```

**注意**：`from math import *` 虽然能把所有名字导进来，但会污染命名空间、看不出函数来自哪里，不推荐使用。

7.3 常用标准库示例

```python
# random：随机数
import random
print(random.randint(1, 10))              # 1~10 之间的随机整数（含两端）
print(random.choice(["石头", "剪刀", "布"]))  # 从列表随机取一个
nums = [1, 2, 3, 4, 5]
random.shuffle(nums)                      # 打乱顺序（原地修改）
print(nums)

# datetime：日期时间
from datetime import datetime, date
now = datetime.now()
print(now.strftime("%Y-%m-%d %H:%M:%S"))  # 2026-12-19 10:30:00 这种格式
print(date.today())                       # 只要今天日期

# os：和操作系统交互
import os
print(os.getcwd())               # 当前工作目录
print(os.listdir("."))           # 列出当前目录下的文件
os.makedirs("data", exist_ok=True)   # 创建文件夹，已存在也不报错

# json：读写 json 数据（前后端、配置文件常用）
import json
data = {"name": "小明", "scores": [90, 85]}
text = json.dumps(data, ensure_ascii=False)   # 字典 → JSON 字符串
print(text)                                   # {"name": "小明", "scores": [90, 85]}
print(json.loads(text))                       # JSON 字符串 → 字典

with open("test.txt", "w", encoding="utf-8") as f:
    json.dumps(data, f, ensure_ascii=False) # json数据写入到文件中
```

7.4 自己写模块并导入

新建两个文件，放在**同一个文件夹**里。

第一个文件 `mytools.py`（这就是一个模块）：

```python
"""我的工具模块"""

author = "小明"

def add(a, b):
    return a + b

def is_even(n):
    return n % 2 == 0
```

第二个文件 `main.py`（使用这个模块）：

```python
import mytools                     # 导入同目录下的 mytools.py，不要加 .py

print(mytools.author)              # 小明
print(mytools.add(3, 4))           # 7
print(mytools.is_even(10))         # True

from mytools import add            # 也可以只导一个函数
print(add(1, 2))                   # 3
```

7.5 if **name** == "**main**" 的作用

每个模块都有内置变量 `__name__`：

- 文件被**直接运行**时，`__name__` 等于 `"__main__"`
- 文件被**别人 import** 时，`__name__` 等于模块名（如 `"mytools"`）

所以这句代码表示“只有直接运行本文件时才执行下面这段”，避免被导入时偷偷执行测试代码：

```python
# 写在 mytools.py 末尾
def add(a, b):
    return a + b

if __name__ == "__main__":
    # 直接运行 python mytools.py 时执行，用来做自测
    print("自测：", add(1, 2))     # 输出 自测： 3
```

7.6 包 package：一个文件夹装多个模块

当模块多了，用文件夹组织起来，这个文件夹就是**包**。传统做法是文件夹里放一个 `__init__.py`（可以是空文件），告诉 Python“这是一个包”。

目录结构示例：

```python
# 目录结构
# myproject/
#   main.py
#   utils/
#     __init__.py
#     math_tool.py
#     text_tool.py
```

`utils/math_tool.py`：

```python
def square(n):
    return n * n
```

`utils/text_tool.py`：

```python
def shout(text):
    return text.upper() + "!"
```

`main.py` 里这样使用：

```python
# 方式一：导入整个包里的模块
from utils import math_tool
print(math_tool.square(5))         # 25

# 方式二：直接导入函数
from utils.text_tool import shout
print(shout("hello"))              # HELLO!

# 方式三：用点号一路写下去
import utils.math_tool
print(utils.math_tool.square(3))   # 9
```

在 `utils/__init__.py` 里预先写好导入，可以简化外部调用：

```python
# utils/__init__.py 内容
from .math_tool import square
from .text_tool import shout
```

之后在 `main.py` 里就能简写成：

```python
from utils import square, shout
print(square(4))        # 16
print(shout("hi"))      # HI!
```

### 综合案例

项目结构

```text
score_system/
  main.py               ← 程序入口，负责菜单和交互
  score_pkg/            ← 自定义包
    __init__.py
    validators.py       ← 输入校验 + 自定义异常
    storage.py          ← 文件读写（json）
    report.py           ← 统计分析
  students.json         ← 数据文件（首次运行自动生成）
```

模块一：validators.py（输入校验 + 异常）

```python
"""输入校验模块：负责把用户乱输入的情况挡在外面"""

class ScoreError(Exception):
    """自定义异常：成绩不符合业务规则时抛出"""
    pass

def get_text(prompt):
    """反复询问，直到输入非空文本"""
    while True:                      # while True + return 跳出循环
        text = input(prompt).strip() # strip() 去掉首尾空格
        if text:
            return text
        print("  × 内容不能为空，请重新输入")

def get_int(prompt, low=None, high=None):
    """反复询问，直到输入合法整数；可限制范围 [low, high]"""
    while True:
        try:
            value = int(input(prompt))        # 可能抛 ValueError
        except ValueError:
            print("  × 请输入整数")
            continue                         # 本次作废，重新问

        if low is not None and value < low:
            print(f"  × 不能小于 {low}")
            continue
        if high is not None and value > high:
            print(f"  × 不能大于 {high}")
            continue
        return value

def check_score(score):
    """业务规则校验：不合法就主动 raise 自定义异常"""
    if not 0 <= score <= 100:
        raise ScoreError(f"成绩必须在 0~100 之间，收到的是 {score}")
    return score
```

模块二：storage.py（文件读写）

```python
"""数据存储模块：负责把学生数据存成 json 文件、再从文件读回来"""

import json
import os

DEFAULT_FILE = "students.json"

def load(filename=DEFAULT_FILE):
    """读取全部学生，返回列表（每个元素是字典）。文件不存在或损坏时返回空列表"""
    if not os.path.exists(filename):     # 文件都不在，直接返回空
        return []

    try:
        with open(filename, "r", encoding="utf-8") as f:
            data = json.load(f)          # JSON 文本 → Python 字典/列表
    except json.JSONDecodeError:
        print(f"  ! 文件 {filename} 内容损坏，将以空数据启动")
        return []
    except OSError as e:
        print(f"  ! 读取失败：{e}")
        return []

    return data if isinstance(data, list) else []

def save(students, filename=DEFAULT_FILE):
    """把学生列表整体覆盖写入文件，返回 True 表示成功"""
    try:
        with open(filename, "w", encoding="utf-8") as f:
            # ensure_ascii=False 让中文正常显示，indent=2 让格式好读
            json.dump(students, f, ensure_ascii=False, indent=2)
        return True
    except OSError as e:
        print(f"  ! 保存失败：{e}")
        return False
```

模块三：report.py（统计与排序）

```python
"""统计模块：只做计算，不碰输入输出，方便复用和测试"""

def summary(students):
    """返回统计结果字典；没有数据时返回 None"""
    if not students:
        return None

    scores = [s["score"] for s in students]      # 列表推导式取出所有分数
    passed = [x for x in scores if x >= 60]      # 及格的分数

    return {
        "count": len(scores),
        "total": sum(scores),
        "average": round(sum(scores) / len(scores), 1),
        "highest": max(scores),
        "lowest": min(scores),
        "pass_rate": round(len(passed) / len(scores) * 100, 1),
    }

def rank(students):
    """按成绩从高到低排序，返回新列表（不改动原数据）"""
    return sorted(students, key=lambda s: s["score"], reverse=True)

def level(score):
    """把分数转成等级，返回元组（等级, 说明）"""
    if score >= 90:
        return "A", "优秀"
    elif score >= 80:
        return "B", "良好"
    elif score >= 60:
        return "C", "及格"
    else:
        return "D", "不及格"
```

模块四：`__init__.py`（包的入口）

```python
"""score_pkg 包：学生成绩管理系统的功能模块集合"""

from .validators import get_text, get_int, check_score, ScoreError
from .storage import load, save
from .report import summary, rank, level

# 定义 __all__ 后，from score_pkg import * 只会导出这些名字
__all__ = [
    "get_text", "get_int", "check_score", "ScoreError",
    "load", "save",
    "summary", "rank", "level",
]
```

主程序：main.py（交互流程）

```python
"""学生成绩管理系统 —— 程序入口"""

from score_pkg import (
    get_text, get_int, check_score, ScoreError,   # 第七章：导入自定义包
    load, save,                                   # 第五章 + 第六章：文件与异常
    summary, rank, level,                         # 第四章：函数
)

DATA_FILE = "students.json"

def add_student(students):
    """新增或更新学生成绩"""
    name = get_text("姓名：")
    score = get_int("成绩(0-100)：", 0, 100)

    try:
        check_score(score)                # 可能抛自定义异常
    except ScoreError as e:
        print(f"  × {e}")
        return

    for stu in students:                  # 字典遍历：同名就更新
        if stu["name"] == name:
            old = stu["score"]
            stu["score"] = score
            save(students)
            print(f"  √ 已更新 {name}：{old} → {score}")
            return
    else:
        # for 正常走完没 return，说明没找到同名学生
        students.append({"name": name, "score": score})   # 列表 + 字典
        save(students)
        print(f"  √ 已添加 {name}：{score} 分")

def delete_student(students):
    """按姓名删除"""
    name = get_text("要删除的姓名：")
    for i, stu in enumerate(students):    # 需要索引才能删
        if stu["name"] == name:
            students.pop(i)               # 按索引删除
            save(students)
            print(f"  √ 已删除 {name}")
            return
    print(f"  × 没有找到 {name}")

def show_all(students):
    """按姓名排序后列出全部学生"""
    if not students:
        print("  （暂无数据）")
        return

    for i, stu in enumerate(students, start=1):
        tag, desc = level(stu["score"])   # 元组解包
        print(f"  {i:>2}. {stu['name']:<6} {stu['score']:>5} 分   {tag} {desc}")

def show_ranking(students):
    """显示排名榜"""
    if not students:
        print("  （暂无数据）")
        return

    for i, stu in enumerate(rank(students), start=1):
        print(f"  第{i}名  {stu['name']}  {stu['score']} 分")

def show_report(students):
    """显示统计报告"""
    info = summary(students)
    if info is None:
        print("  （暂无数据）")
        return

    print("  ----- 统计报告 -----")
    print(f"  人数：{info['count']} 人")
    print(f"  总分：{info['total']} 分")
    print(f"  平均分：{info['average']} 分")
    print(f"  最高分：{info['highest']} 分")
    print(f"  最低分：{info['lowest']} 分")
    print(f"  及格率：{info['pass_rate']}%")
    print("  --------------------")

def show_menu():
    print("\n===== 学生成绩管理系统 =====")
    print("  1. 添加 / 修改成绩")
    print("  2. 删除成绩")
    print("  3. 查看全部")
    print("  4. 查看排名")
    print("  5. 查看统计报告")
    print("  0. 退出")
    print("============================")

def main():
    students = load(DATA_FILE)             # 启动就把历史数据读进内存
    print(f"已加载 {len(students)} 条记录")

    actions = {                            # 字典当"菜单分发表"
        "1": add_student,
        "2": delete_student,
        "3": show_all,
        "4": show_ranking,
        "5": show_report,
    }

    while True:                            # 主循环
        show_menu()
        choice = input("请选择：").strip()

        if choice == "0":
            print("数据已保存在", DATA_FILE, "，再见！")
            break                          # 退出循环，结束程序
        elif choice in actions:
            try:
                actions[choice](students)  # 函数是一等公民，可从字典取出调用
            except Exception as e:         # 兜底：任何意外都不让程序崩
                print(f"  ! 操作出错：{e}")
        else:
            print("  × 无效选项，请输入 0-5")

if __name__ == "__main__":                 # 直接运行才启动，被 import 不启动
    try:
        main()
    except KeyboardInterrupt:              # 用户按 Ctrl+C 时优雅退出
        print("\n程序已中断，数据已保存")
    except Exception as e:
        print(f"程序异常退出：{e}")
```

运行效果示例

```text
已加载 0 条记录

===== 学生成绩管理系统 =====
  1. 添加 / 修改成绩
  2. 删除成绩
  3. 查看全部
  4. 查看排名
  5. 查看统计报告
  0. 退出
============================
请选择：1
姓名：小明
成绩(0-100)：95
  √ 已添加 小明：95 分
请选择：1
姓名：小明
成绩(0-100)：abc
  × 请输入整数
成绩(0-100)：200
  × 不能大于 100
成绩(0-100)：98
  √ 已更新 小明：95 → 98
请选择：5
  ----- 统计报告 -----
  人数：1 人
  总分：98 分
  平均分：98.0 分
  最高分：98 分
  最低分：98 分
  及格率：100.0%
  --------------------
请选择：0
数据已保存在 students.json ，再见！
```

## 进阶语法

> - 面向对象基础
> - 闭包
> - 装饰器
> - 正则

###  编程进阶

1.1 推导式：一行批量生成数据

```python
# 列表推导式：[表达式 for 变量 in 可迭代对象 if 条件]
squares = [x ** 2 for x in range(6)]
print(squares)                       # [0, 1, 4, 9, 16, 25]

evens = [x for x in range(10) if x % 2 == 0]
print(evens)                         # [0, 2, 4, 6, 8]

# 带 if-else：注意 if-else 写在 for 前面
labels = ["及格" if s >= 60 else "不及格" for s in [55, 90, 61]]
print(labels)                        # ['不及格', '及格', '及格']

# 字典推导式
scores = {"小明": 95, "小红": 58}
print({k: v for k, v in scores.items() if v >= 60})    # {'小明': 95}
print({v: k for k, v in scores.items()})               # {95: '小明', 58: '小红'} 键值互换

# 集合推导式：自动去重
words = ["apple", "Apple", "banana"]
print({w.lower() for w in words})    # {'apple', 'banana'}

# 生成器表达式：[] 换成 ()，不一次性生成全部结果（省内存）
gen = (x ** 2 for x in range(5))
print(gen)                           # <generator object ...>
print(sum(gen))                      # 30，遍历时才逐个计算
```

**怎么选**：数据要反复用 → 列表推导式；数据量大且只用一次 → 生成器表达式。

1.2 生成器与 yield

普通函数 `return` 一次就结束；生成器函数用 `yield`，**可以暂停在中间，一次吐出一个值**。

```python
def count_down(n):
    while n > 0:
        yield n          # 吐出一个值后暂停，下次从这行继续
        n -= 1

for num in count_down(3):
    print(num)           # 3 2 1

g = count_down(2)
print(next(g))           # 2
print(next(g))           # 1
# print(next(g))         # StopIteration：取完了

# 实际价值：逐行处理大文件，不会把整个文件读进内存
def read_lines(path):
    with open(path, "r", encoding="utf-8") as f:
        for line in f:
            line = line.strip()
            if line:                  # 过滤空行
                yield line

# for line in read_lines("huge.log"):   # 几个 G 也不会撑爆内存
#     print(line)
```

1.3 三元表达式

```python
score = 75

# 值1 if 条件 else 值2
result = "及格" if score >= 60 else "不及格"
print(result)            # 及格

# 嵌套（超过两层就该改用 if 语句，否则难读）
level = "优秀" if score >= 90 else ("及格" if score >= 60 else "不及格")
print(level)             # 及格
```

1.4 可变对象、不可变对象与拷贝

新手最容易踩的坑之一。

```python
# 不可变：int、float、str、tuple —— "修改"其实是造了个新对象
a = "hello"
b = a
b = b + "!"
print(a, b)              # hello hello!，a 没变

# 可变：list、dict、set —— 赋值只是多了一个指向同一对象的名字
x = [1, 2, 3]
y = x                    # y 和 x 是同一个列表
y.append(4)
print(x)                 # [1, 2, 3, 4]，x 也变了！

# 浅拷贝：只复制外层
import copy
x = [1, 2, 3]
y = x.copy()             # 或 x[:] 或 copy.copy(x)
y.append(99)
print(x, y)              # [1, 2, 3] [1, 2, 3, 99]

# 嵌套时浅拷贝会失效
nested = [[1, 2], [3, 4]]
shallow = nested.copy()
shallow[0].append(999)
print(nested)            # [[1, 2, 999], [3, 4]]，内层被改了！

# 深拷贝：递归复制所有层级
deep = copy.deepcopy(nested)
deep[0].append(888)
print(nested)            # [[1, 2, 999], [3, 4]]，不再受影响
```

**默认参数陷阱**（高频面试题）：

```python
def add_item(item, box=[]):        # 错误：默认值只在定义时创建一次
    box.append(item)
    return box

print(add_item(1))    # [1]
print(add_item(2))    # [1, 2]  ← 期望是 [2]，却累积了

def add_item_ok(item, box=None):   # 正确：用 None 占位
    if box is None:
        box = []
    box.append(item)
    return box

print(add_item_ok(1))  # [1]
print(add_item_ok(2))  # [2]
```

1.5 参数解包

```python
def show(a, b, c):
    print(a, b, c)

args = [1, 2, 3]
show(*args)              # 1 2 3，* 把列表拆成位置参数

kwargs = {"a": 1, "b": 2, "c": 3}
show(**kwargs)           # 1 2 3，** 把字典拆成关键字参数

# 合并
print([*[1, 2], *[3, 4]])            # [1, 2, 3, 4]
print({**{"a": 1}, **{"b": 2}})      # {'a': 1, 'b': 2}

# 仅限关键字参数：* 之后的参数必须写名字传
def create_user(name, *, age, city="北京"):
    print(name, age, city)

create_user("小明", age=18)          # 小明 18 北京
# create_user("小明", 18)            # 报错
```

1.6 常用内置函数组合技

```python
nums = [4, 1, 7, 3]

print(list(map(lambda x: x * 2, nums)))        # [8, 2, 14, 6] 逐个处理
print(list(filter(lambda x: x > 3, nums)))     # [4, 7] 筛选

print(any(x > 6 for x in nums))                # True，有一个成立就行
print(all(x > 0 for x in nums))                # True，全部成立才真

names, scores = ["小明", "小红"], [95, 88]
print(list(zip(names, scores)))                # [('小明', 95), ('小红', 88)]

# sorted 多条件排序：成绩降序，成绩相同按姓名升序
students = [{"name": "小明", "score": 90},
            {"name": "小红", "score": 90},
            {"name": "小刚", "score": 95}]
print([s["name"] for s in sorted(students, key=lambda s: (-s["score"], s["name"]))])
# ['小刚', '小明', '小红']
```

1.7 LEGB 作用域（闭包的前置知识）

Python 找变量按 **L → E → G → B** 顺序：

```python
x = "G"                  # G: Global 全局

def outer():
    x = "E"              # E: Enclosing 外层函数作用域

    def inner():
        x = "L"          # L: Local 当前函数
        print(x)

    inner()

outer()                  # 输出 L：先找自己函数里的

print(len("abc"))        # B: Built-in 内置函数，最外层兜底
```

1.8 类型注解（了解即可）

```python
def greet(name: str, times: int = 1) -> str:
    return f"你好，{name}！" * times

scores: list[int] = [90, 85]
info: dict[str, int] = {"age": 18}
```

注解不影响运行，但能让编辑器提示更准、代码更好读。

------

### 面向对象基础

2.1 类与对象

**类 = 图纸，对象 = 按图纸造出来的实例。** 面向对象就是"把数据和操作数据的方法打包在一起"。

```python
class Student:
    def __init__(self, name, score):    # 构造方法，创建对象时自动调用
        self.name = name                # self 代表"这个对象自己"
        self.score = score

    def introduce(self):                # 方法，第一个参数必须是 self
        print(f"我叫{self.name}，考了{self.score}分")

s1 = Student("小明", 95)    # 自动执行 __init__
s2 = Student("小红", 88)

s1.introduce()              # 我叫小明，考了95分
s2.introduce()              # 我叫小红，考了88分
print(s1.name)              # 小明，点号访问属性
```

**`self` 到底是什么？** 调用 `s1.introduce()` 时，Python 实际执行 `Student.introduce(s1)`，`self` 就是 `s1`。

2.2 实例属性 vs 类属性

```python
class Student:
    school = "第一中学"          # 类属性：所有对象共享一份

    def __init__(self, name):
        self.name = name        # 实例属性：每个对象各一份

s1, s2 = Student("小明"), Student("小红")
print(s1.school, s2.school)     # 第一中学 第一中学
print(Student.school)           # 类名也能访问

Student.school = "第二中学"     # 改类属性，所有对象都变
print(s1.school)                # 第二中学

s1.name = "小刚"                # 改实例属性，只影响自己
print(s1.name, s2.name)         # 小刚 小红
```

**注意**：别用可变对象（如 `[]`）当类属性，会和"默认参数陷阱"一样被所有对象共享。

2.3 三种方法

```python
class Circle:
    def __init__(self, r):
        self.r = r

    def area(self):                      # 实例方法：最常用，用 self
        return 3.14159 * self.r ** 2

    @classmethod
    def from_diameter(cls, d):           # 类方法：第一个参数是 cls（类本身）
        return cls(d / 2)                # 常用作"另一种构造方式"

    @staticmethod
    def is_valid(r):                     # 静态方法：self 和 cls 都不需要
        return r > 0

c = Circle(2)
print(round(c.area(), 2))                # 12.57
print(Circle.from_diameter(10).r)        # 5.0
print(Circle.is_valid(-1))               # False
```

2.4 封装：私有属性与 @property

```python
class BankAccount:
    def __init__(self, balance):
        self.__balance = balance          # 双下划线 = 私有，外部不能直接改

    @property                             # 把方法变成属性，读取时不加括号
    def balance(self):
        return self.__balance

    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("存款金额必须大于 0")
        self.__balance += amount

account = BankAccount(100)
print(account.balance)      # 100，像属性一样读
# print(account.__balance)  # 报错，外部访问不到

account.deposit(50)
print(account.balance)      # 150
```

2.5 继承与 super()

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        print(f"{self.name} 发出声音")

class Dog(Animal):                    # 括号里写父类 = 继承
    def __init__(self, name, breed):
        super().__init__(name)        # 调用父类 __init__，别忘写
        self.breed = breed

    def speak(self):                  # 重写父类方法
        print(f"{self.name}（{self.breed}）汪汪叫")

class Cat(Animal):
    def speak(self):
        print(f"{self.name} 喵喵叫")

dog = Dog("旺财", "柴犬")
dog.speak()                # 旺财（柴犬）汪汪叫
print(dog.name)            # 旺财，继承来的属性
```

2.6 多态

同一句调用，不同类型对象表现不同：

```python
animals = [Dog("旺财", "柴犬"), Cat("咪咪")]

for a in animals:
    a.speak()              # 同一个 a.speak()，结果不同
# 旺财（柴犬）汪汪叫
# 咪咪 喵喵叫
```

2.7 特殊方法（魔术方法）

双下划线包起来的方法，让对象支持 `print()`、`len()`、`==` 等操作。

```python
class Book:
    def __init__(self, title, pages):
        self.title = title
        self.pages = pages

    def __str__(self):                  # print(obj) 显示什么
        return f"《{self.title}》共 {self.pages} 页"

    def __repr__(self):                 # 调试显示（列表里打印也用它）
        return f"Book({self.title!r}, {self.pages})"

    def __len__(self):                  # len(obj)
        return self.pages

    def __eq__(self, other):            # obj1 == obj2 怎么比
        return self.title == other.title

b = Book("Python入门", 300)
print(b)                              # 《Python入门》共 300 页
print(len(b))                         # 300
print(b == Book("Python入门", 999))    # True，只比书名
print([b])                            # [Book('Python入门', 300)]
```

2.8 面向对象小案例

```python
class Employee:
    def __init__(self, name, salary):
        self.name = name
        self.salary = salary

    def annual_pay(self):
        return self.salary * 12

    def __str__(self):
        return f"{self.name}（月薪 {self.salary}）"

class Manager(Employee):
    def __init__(self, name, salary, bonus):
        super().__init__(name, salary)
        self.bonus = bonus

    def annual_pay(self):               # 重写：经理有年终奖
        return super().annual_pay() + self.bonus

for p in [Employee("小明", 8000), Manager("小红", 15000, 50000)]:
    print(f"{p} 年薪 {p.annual_pay()}")
# 小明（月薪 8000） 年薪 96000
# 小红（月薪 15000） 年薪 230000
```

------

### 闭包

3.1 从嵌套函数说起

```python
def outer():
    msg = "我在外层"

    def inner():
        print(msg)      # 内部函数使用了外部函数的变量

    inner()

outer()                 # 我在外层
```

3.2 闭包的定义

**闭包 = 内部函数 + 它引用的外部变量。** 典型写法：外层函数返回内层函数，而不是直接调用。

```python
def make_greeter(greeting):
    def greet(name):                  # 内层函数用到了外层的 greeting
        return f"{greeting}，{name}！"
    return greet                      # 返回函数本身（不加括号）

hello = make_greeter("你好")
morning = make_greeter("早上好")

print(hello("小明"))       # 你好，小明！
print(morning("小明"))     # 早上好，小明！
```

关键：`make_greeter` 执行完后，`greeting` 并没有消失，而是被闭包"记住"了。

```python
# 验证闭包确实保存了变量
print(hello.__closure__)                        # (<cell at 0x...>,)
print(hello.__closure__[0].cell_contents)       # 你好
```

3.3 nonlocal：在闭包里修改外部变量

```python
def make_counter():
    count = 0

    def counter():
        nonlocal count          # 声明"我要改外层的 count"
        count += 1
        return count

    return counter

c = make_counter()
print(c())    # 1
print(c())    # 2

c2 = make_counter()             # 完全独立的另一个计数器
print(c2())   # 1
```

不加 `nonlocal` 会报 `UnboundLocalError`，因为 `count += 1` 让 Python 把它当成局部变量。

3.4 闭包的价值：用函数保存状态

```python
def make_accumulator(start=0):
    total = start

    def add(n):
        nonlocal total
        total += n
        return total

    return add

acc = make_accumulator(100)
print(acc(10))    # 110
print(acc(20))    # 130
```

相比"用全局变量存状态"，闭包能让每个实例互不干扰：`c` 和 `c2` 是两个独立计数器。

3.5 闭包陷阱：循环里创建函数

```python
# 错误示范
funcs = []
for i in range(3):
    funcs.append(lambda: i)      # 捕获的是变量 i 本身，不是当前值

print([f() for f in funcs])      # [2, 2, 2]

# 正确写法一：用默认参数固定当前值
funcs = []
for i in range(3):
    funcs.append(lambda i=i: i)
print([f() for f in funcs])      # [0, 1, 2]

# 正确写法二：再包一层函数
def make_func(i):
    return lambda: i

print([f() for f in [make_func(i) for i in range(3)]])   # [0, 1, 2]
```

3.6 实战：过滤器工厂

```python
def make_filter(threshold):
    """返回一个判定函数：分数是否达标"""
    def check(score):
        return score >= threshold
    return check

pass_60 = make_filter(60)
pass_90 = make_filter(90)

scores = [55, 72, 88, 95]
print([s for s in scores if pass_60(s)])   # [72, 88, 95]
print([s for s in scores if pass_90(s)])   # [95]
```

------

### 装饰器

4.1 前置知识：函数是一等公民

```python
def say_hi():
    print("hi")

f = say_hi          # 不加括号 = 函数本身
f()                 # hi

def run(func):      # 函数可以当参数
    func()

run(say_hi)         # hi
```

4.2 最简装饰器

**装饰器 = 接收一个函数、返回一个新函数**，不修改原函数代码就给它"加料"。

```python
def log_decorator(func):
    def wrapper():
        print(f"--- 开始 {func.__name__} ---")
        func()                              # 调用原函数
        print(f"--- 结束 {func.__name__} ---")
    return wrapper

@log_decorator          # 等价于 hello = log_decorator(hello)
def hello():
    print("你好")

hello()
# --- 开始 hello ---
# 你好
# --- 结束 hello ---
```

4.3 适配任意函数：*args 与 **kwargs

原函数可能有参数、有返回值，所以 wrapper 要"原样转发"：

```python
def log_decorator(func):
    def wrapper(*args, **kwargs):
        print(f"调用 {func.__name__}，参数 {args} {kwargs}")
        result = func(*args, **kwargs)       # 把参数原样传进去
        print(f"{func.__name__} 返回 {result}")
        return result                        # 别忘把结果返回出去
    return wrapper

@log_decorator
def add(a, b):
    return a + b

print(add(3, 5))
# 调用 add，参数 (3, 5) {}
# add 返回 8
# 8
```

4.4 functools.wraps：保留原函数信息

```python
import functools

def log_decorator(func):
    @functools.wraps(func)      # 关键：把原函数的元信息复制到 wrapper
    def wrapper(*args, **kwargs):
        return func(*args, **kwargs)
    return wrapper

@log_decorator
def add(a, b):
    """两数相加"""
    return a + b

print(add.__name__)     # add（不加 wraps 会变成 wrapper）
print(add.__doc__)      # 两数相加
```

**写装饰器的固定习惯：wrapper 上永远加 `@functools.wraps(func)`。**

4.5 带参数的装饰器（三层结构）

```python
import functools

def retry(times=3):                  # 第 1 层：接收装饰器自己的参数
    def decorator(func):             # 第 2 层：接收被装饰的函数
        @functools.wraps(func)
        def wrapper(*args, **kwargs):    # 第 3 层：接收函数调用时的参数
            for i in range(1, times + 1):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    print(f"第 {i} 次失败：{e}")
            print("重试全部失败")
        return wrapper
    return decorator

@retry(times=3)
def may_fail():
    print("尝试执行")
    raise ValueError("模拟失败")

may_fail()
# 尝试执行 / 第 1 次失败 / 尝试执行 / 第 2 次失败 / 尝试执行 / 第 3 次失败 / 重试全部失败
```

**记忆方法**：`@retry(times=3)` 先执行 `retry(times=3)` 拿到真正的装饰器，再用它装饰函数。

4.6 多个装饰器的叠加顺序

```python
def deco_a(func):
    @functools.wraps(func)
    def wrapper(*a, **k):
        print("A 进入")
        r = func(*a, **k)
        print("A 退出")
        return r
    return wrapper

def deco_b(func):
    @functools.wraps(func)
    def wrapper(*a, **k):
        print("B 进入")
        r = func(*a, **k)
        print("B 退出")
        return r
    return wrapper

@deco_a
@deco_b
def task():
    print("执行任务")

task()
# A 进入 → B 进入 → 执行任务 → B 退出 → A 退出
```

**结论**：离函数近的先包装（`b` 先包），执行时最外层（`a`）最先进入。像穿衣服：先穿内衣再穿外套，脱的时候外套先脱。

4.7 内置装饰器

第二章用过的 `@property`、`@classmethod`、`@staticmethod` 本身就是 Python 自带的装饰器，原理完全相同。

4.8 实战：三个高频装饰器

```python
import functools
import time

# ① 计时器
def timer(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        print(f"{func.__name__} 耗时 {(time.perf_counter() - start):.4f} 秒")
        return result
    return wrapper

@timer
def slow_sum(n):
    return sum(range(n))

slow_sum(1000000)       # slow_sum 耗时 0.0xxx 秒

# ② 缓存（记忆化）：相同参数不重复计算
def memoize(func):
    cache = {}                          # 被闭包保存，长期存活
    @functools.wraps(func)
    def wrapper(*args):
        if args not in cache:
            cache[args] = func(*args)
        return cache[args]
    return wrapper

@memoize
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)

print(fib(50))          # 瞬间出结果，否则要算很久

# ③ 权限校验
def require_admin(func):
    @functools.wraps(func)
    def wrapper(user, *args, **kwargs):
        if user.get("role") != "admin":
            print("权限不足，拒绝执行")
            return None
        return func(user, *args, **kwargs)
    return wrapper

@require_admin
def delete_all(user):
    print(f"{user['name']} 执行了删除操作")

delete_all({"name": "小明", "role": "user"})    # 权限不足
delete_all({"name": "小红", "role": "admin"})   # 小红 执行了删除操作
```

注：缓存功能标准库已有现成的 `@functools.lru_cache`，实际项目优先用它。

------

### 正则表达式

5.1 re 模块的六个核心函数

```python
import re

text = "我的电话是 13812345678，备用号 13987654321"

# match：从开头匹配，只找一个
print(re.match(r"\d+", "123abc").group())    # 123
print(re.match(r"\d+", "abc123"))            # None（开头不是数字）

# search：全文扫描，找第一个
print(re.search(r"\d{11}", text).group())    # 13812345678

# findall：找出所有，返回列表
print(re.findall(r"\d{11}", text))           # ['13812345678', '13987654321']

# finditer：找出所有，返回迭代器（能拿位置）
for m in re.finditer(r"\d{11}", text):
    print(m.group(), m.start(), m.end())

# sub：替换
print(re.sub(r"\d{4}", "****", "13812345678"))    # ****5678

# split：按模式拆分
print(re.split(r"[,，\s]+", "苹果,香蕉 橙子，葡萄"))
# ['苹果', '香蕉', '橙子', '葡萄']
```

**`match` 和 `search` 的区别**：`match` 只认开头，`search` 全文找。

5.2 必会元字符

```python
import re

# . 任意一个字符（默认不含换行）
print(re.findall(r"a.c", "abc a-c"))          # ['abc', 'a-c']

# \d 数字  \w 字母数字下划线  \s 空白（\D \W \S 是反义）
print(re.findall(r"\d+", "a1b22c333"))        # ['1', '22', '333']
print(re.findall(r"\w+", "hi 小明_1 !"))       # ['hi', '小明_1']，默认支持中文
print(re.findall(r"\s", "a b\tc"))            # [' ', '\t']

# ^ 开头   $ 结尾
print(re.findall(r"^\d+", "123abc"))          # ['123']
print(re.findall(r"\d+$", "abc123"))          # ['123']

# [] 字符集：里面任意一个字符都行
print(re.findall(r"[aeiou]", "hello"))        # ['e', 'o']
print(re.findall(r"[0-9a-f]+", "色 #ff8800"))  # ['ff8800']

# | 或
print(re.findall(r"cat|dog", "cat dog cow"))  # ['cat', 'dog']

# \b 单词边界：避免把 cat 匹配进 category
print(re.findall(r"\bcat\b", "cat category"))  # ['cat']
```

5.3 量词与贪婪匹配

```python
import re

# * 0+次   + 1+次   ? 0或1次
print(re.findall(r"ab*", "a ab abb"))          # ['a', 'ab', 'abb']
print(re.findall(r"ab+", "a ab abb"))          # ['ab', 'abb']
print(re.findall(r"colou?r", "color colour"))  # ['color', 'colour']

# {m,n} 指定次数
print(re.findall(r"\d{2,4}", "1 22 333 4444 55555"))
# ['22', '333', '4444', '5555']

# 贪婪（默认尽量多） vs 非贪婪（加 ? 尽量少）
html = "<b>加粗</b><i>斜体</i>"
print(re.findall(r"<.*>", html))     # ['<b>加粗</b><i>斜体</i>']  一口全吃
print(re.findall(r"<.*?>", html))    # ['<b>', '</b>', '<i>', '</i>']
```

5.4 分组与提取

```python
import re

# () 分组，group(1) 取第 1 组
text = "今天是 2026-12-19"
m = re.search(r"(\d{4})-(\d{2})-(\d{2})", text)
print(m.group(0))     # 2026-12-19，整段
print(m.group(1))     # 2026
print(m.groups())     # ('2026', '12', '19')，一次取全部组

# 命名分组 (?P<名字>...)：可读性更好
m = re.search(r"(?P<year>\d{4})-(?P<month>\d{2})-(?P<day>\d{2})", text)
print(m.group("year"))      # 2026
print(m.groupdict())        # {'year': '2026', 'month': '12', 'day': '19'}

# findall 遇到分组：只返回分组内容
print(re.findall(r"(\w+)@(\w+)\.com", "a@qq.com b@gmail.com"))
# [('a', 'qq'), ('b', 'gmail')]

# 替换时用 \1 \2 引用分组
print(re.sub(r"(\d{4})-(\d{2})-(\d{2})", r"\3/\2/\1", text))
# 今天是 19/12/2026
```

5.5 预编译与常用 flags

```python
import re

# 反复使用时先 compile，效率更高、写法更清爽
PHONE = re.compile(r"^1[3-9]\d{9}$")
print(PHONE.match("13812345678") is not None)     # True

# re.I 忽略大小写
print(re.findall(r"python", "Python PYTHON", re.I))    # ['Python', 'PYTHON']

# re.S 让 . 也能匹配换行
print(bool(re.search(r"a.*c", "a\nb\nc", re.S)))       # True

# re.M 让 ^ $ 匹配每行首尾
print(re.findall(r"^\w+", "one\ntwo\nthree", re.M))    # ['one', 'two', 'three']
```

5.6 实战：四个高频场景

```python
import re

# ① 验证手机号
def check_phone(s):
    return bool(re.fullmatch(r"1[3-9]\d{9}", s))

print(check_phone("13812345678"))    # True
print(check_phone("1381234567"))     # False

# ② 验证邮箱
EMAIL = re.compile(r"^[\w.+-]+@[\w-]+\.[\w.]+$")
print(bool(EMAIL.match("xiaoming@qq.com")))     # True
print(bool(EMAIL.match("xiaoming@@qq.com")))    # False

# ③ 提取 URL 的域名和路径
url = "https://www.example.com/user/123?tab=info"
m = re.match(r"https?://(?P<host>[^/]+)(?P<path>/[^?]*)", url)
print(m.group("host"), m.group("path"))         # www.example.com /user/123

# ④ 手机号脱敏
def mask_phone(text):
    return re.sub(r"(1[3-9]\d)\d{4}(\d{4})", r"\1****\2", text)

print(mask_phone("联系 13812345678"))
# 联系 138****5678
```

5.7 三个常见坑

```python
import re

# 坑一：正则可以不加 r，但强烈建议加，避免反斜杠被 Python 先解释
print(re.findall(r"\d+", "a123"))     # ['123']，正确习惯

# 坑二：要匹配特殊字符本身必须转义
print(re.findall(r"\d+\.\d+", "3.14"))    # ['3.14']，\. 才是真正的点
print(re.findall(r"1\+1", "1+1"))         # ['1+1']

# 坑三：match 只匹配开头，全文匹配用 search 或 fullmatch
print(re.match(r"\d+", "abc123"))         # None
print(re.search(r"\d+", "abc123"))        # 匹配到 123
print(re.fullmatch(r"\d+", "abc123"))     # None
```

------

### 综合案例

日志分析工具：把前面全部知识点串成一个真实可用的小工具：用正则解析日志、用类建模、用闭包做过滤、用装饰器做计时与重试。

项目结构

```text
log_tool/
  main.py                  ← 入口
  access.log               ← 示例日志
  logkit/                  ← 自定义包
    __init__.py
    decorators.py          ← 装饰器
    parser.py              ← 正则解析 + LogEntry 类
    filters.py             ← 闭包过滤器工厂
    analyzer.py            ← 统计类 + 报告类（继承/多态）
```

示例数据 access.log

```text
127.0.0.1 - - [19/Dec/2026:10:00:01] "GET /index.html HTTP/1.1" 200 1024 0.021
10.0.0.5 - - [19/Dec/2026:10:00:02] "GET /api/user HTTP/1.1" 200 512 0.150
10.0.0.5 - - [19/Dec/2026:10:00:03] "POST /api/login HTTP/1.1" 401 128 0.032
192.168.1.7 - - [19/Dec/2026:10:00:04] "GET /api/order HTTP/1.1" 500 64 1.230
10.0.0.9 - - [19/Dec/2026:10:00:05] "GET /api/user HTTP/1.1" 200 489 0.078
127.0.0.1 - - [19/Dec/2026:10:00:06] "DELETE /api/user/3 HTTP/1.1" 403 32 0.011
192.168.1.7 - - [19/Dec/2026:10:00:07] "GET /about.html HTTP/1.1" 200 2048 0.043
10.0.0.9 - - [19/Dec/2026:10:00:08] "POST /api/order HTTP/1.1" 500 64 2.410
```

模块一：decorators.py

```python
"""装饰器模块：计时、重试、调用日志"""

import functools
import time

def timer(func):
    """打印函数执行耗时"""
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        cost = (time.perf_counter() - start) * 1000
        print(f"[耗时] {func.__name__} 用时 {cost:.2f} ms")
        return result
    return wrapper

def retry(times=2):
    """失败自动重试（带参数的装饰器，三层结构）"""
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            last_error = None
            for i in range(1, times + 1):
                try:
                    return func(*args, **kwargs)
                except (OSError, ValueError) as e:
                    last_error = e
                    print(f"[重试] {func.__name__} 第 {i} 次失败：{e}")
            raise last_error
        return wrapper
    return decorator

def log_call(func):
    """记录函数入参"""
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        args_text = ", ".join(str(a) for a in args[1:])   # 跳过 self
        print(f"[调用] {func.__name__}({args_text})")
        return func(*args, **kwargs)
    return wrapper
```

模块二：parser.py（正则 + 类）

```python
"""解析模块：用正则把一行日志变成 LogEntry 对象"""

import re

class ParseError(Exception):
    """自定义异常：日志格式不合规"""
    pass

class LogEntry:
    """一条访问日志"""

    PATTERN = re.compile(
        r"(?P<ip>\d{1,3}(?:\.\d{1,3}){3})\s+-\s+-\s+"
        r"\[(?P<time>[^\]]+)\]\s+"
        r'"(?P<method>[A-Z]+)\s+(?P<path>\S+)\s+HTTP/[\d.]+"\s+'
        r"(?P<status>\d{3})\s+"
        r"(?P<size>\d+)\s+"
        r"(?P<cost>[\d.]+)"
    )

    def __init__(self, ip, time, method, path, status, size, cost):
        self.ip = ip
        self.time = time
        self.method = method
        self.path = path
        self.status = int(status)
        self.size = int(size)
        self.cost = float(cost)          # 秒

    @classmethod
    def from_line(cls, line):
        """类方法：另一种构造方式，解析失败抛 ParseError"""
        m = cls.PATTERN.search(line)
        if not m:
            raise ParseError(f"无法解析该行：{line[:40]}...")
        return cls(**m.groupdict())      # 字典解包，一次传 7 个参数

    @property
    def is_error(self):
        """状态码 >= 400 视为错误请求"""
        return self.status >= 400

    @property
    def cost_ms(self):
        """耗时换算成毫秒"""
        return self.cost * 1000

    def __str__(self):
        return f"{self.method} {self.path} -> {self.status} ({self.cost_ms:.0f}ms)"

    def __repr__(self):
        return f"LogEntry({self.ip!r}, {self.method!r}, {self.path!r}, {self.status})"

def read_entries(path):
    """生成器：逐行读取并解析，坏行跳过但不中断整体分析"""
    with open(path, "r", encoding="utf-8") as f:
        for line in f:
            line = line.strip()
            if not line:
                continue
            try:
                yield LogEntry.from_line(line)
            except ParseError as e:
                print(f"[警告] 跳过异常行：{e}")
```

模块三：filters.py（闭包）

```python
"""过滤模块：用闭包工厂生成各种过滤函数"""

def make_status_filter(*codes):
    """生成"状态码属于指定几个"的过滤器"""
    code_set = set(codes)                 # 闭包保存这个集合

    def predicate(entry):
        return entry.status in code_set

    return predicate

def make_path_filter(prefix):
    """生成"路径以某前缀开头"的过滤器"""
    def predicate(entry):
        return entry.path.startswith(prefix)
    return predicate

def make_slow_filter(threshold_ms):
    """生成"响应慢于阈值"的过滤器"""
    def predicate(entry):
        return entry.cost_ms >= threshold_ms
    return predicate

def combine(*predicates):
    """把多个过滤器用 and 组合"""
    def predicate(entry):
        return all(p(entry) for p in predicates)
    return predicate
```

模块四：analyzer.py（统计 + 继承多态）

```python
"""分析模块：统计计算 + 多种格式报告"""

from collections import Counter, defaultdict

class Analyzer:
    """日志分析器"""

    def __init__(self, entries):
        self._entries = list(entries)     # 私有属性，外部走属性访问

    @property
    def entries(self):
        return self._entries

    @property
    def total(self):
        return len(self._entries)

    @property
    def error_rate(self):
        if not self._entries:
            return 0.0
        errors = sum(1 for e in self._entries if e.is_error)
        return round(errors / self.total * 100, 1)

    @property
    def avg_cost_ms(self):
        if not self._entries:
            return 0.0
        return round(sum(e.cost_ms for e in self._entries) / self.total, 1)

    def status_distribution(self):
        """各状态码出现次数"""
        return dict(Counter(e.status for e in self._entries))

    def top_paths(self, n=3):
        """访问最多的 n 个路径"""
        return Counter(e.path for e in self._entries).most_common(n)

    def group_by_ip(self):
        """每个 IP 的访问次数与平均耗时"""
        result = defaultdict(list)        # 键不存在时自动建空列表
        for e in self._entries:
            result[e.ip].append(e.cost_ms)
        return {
            ip: {"count": len(costs), "avg_ms": round(sum(costs) / len(costs), 1)}
            for ip, costs in result.items()
        }

    def filter(self, predicate):
        """按任意过滤函数筛选，返回新的 Analyzer"""
        return Analyzer(e for e in self._entries if predicate(e))

class Report:
    """报告基类：定义接口，子类实现具体格式"""

    def render(self, analyzer):
        raise NotImplementedError("子类必须实现 render 方法")

class TextReport(Report):
    """纯文本报告"""

    def render(self, analyzer):
        rows = [
            "========== 日志分析报告 ==========",
            f"总请求数：{analyzer.total}",
            f"错误率：{analyzer.error_rate}%",
            f"平均耗时：{analyzer.avg_cost_ms} ms",
            "状态码分布：" + ", ".join(
                f"{k}×{v}" for k, v in analyzer.status_distribution().items()),
            "热门路径：" + ", ".join(
                f"{p}({c})" for p, c in analyzer.top_paths()),
            "----------------------------------",
        ]
        return "\n".join(rows)

class CsvReport(Report):
    """CSV 报告：方便丢进 Excel"""

    def render(self, analyzer):
        rows = ["ip,count,avg_ms"]
        for ip, info in analyzer.group_by_ip().items():
            rows.append(f"{ip},{info['count']},{info['avg_ms']}")
        return "\n".join(rows)
```

模块五：**init**.py

```python
"""logkit 包：日志分析工具集"""

from .decorators import timer, retry, log_call
from .parser import LogEntry, ParseError, read_entries
from .filters import make_status_filter, make_path_filter, make_slow_filter, combine
from .analyzer import Analyzer, Report, TextReport, CsvReport

__all__ = [
    "timer", "retry", "log_call",
    "LogEntry", "ParseError", "read_entries",
    "make_status_filter", "make_path_filter", "make_slow_filter", "combine",
    "Analyzer", "Report", "TextReport", "CsvReport",
]
```

主程序 main.py

```python
"""日志分析工具入口"""

from logkit import (
    timer, log_call, retry,                          # 装饰器
    ParseError, read_entries,                        # 正则解析
    make_status_filter, make_path_filter, combine,   # 闭包过滤器
    Analyzer, TextReport, CsvReport,                 # 面向对象
)

LOG_FILE = "access.log"

@timer
@log_call
@retry(times=2)
def load_analyzer(path):
    """读取日志并构造分析器（套了三层装饰器）"""
    entries = list(read_entries(path))         # 生成器 → 列表
    return Analyzer(entries)

def main():
    try:
        analyzer = load_analyzer(LOG_FILE)
    except FileNotFoundError:
        print(f"找不到日志文件：{LOG_FILE}")
        return
    except (ParseError, OSError) as e:
        print(f"读取失败：{e}")
        return

    # ① 基础统计（property 直接用，不加括号）
    print("\n----- 总体情况 -----")
    print(f"总请求数：{analyzer.total}")
    print(f"错误率：{analyzer.error_rate}%")
    print(f"平均耗时：{analyzer.avg_cost_ms} ms")

    # ② 排行
    print("\n----- 热门路径 Top3 -----")
    for path, count in analyzer.top_paths(3):
        print(f"  {path}  出现 {count} 次")

    # ③ 用闭包过滤器切片分析
    print("\n----- 接口 /api 的请求 -----")
    api = analyzer.filter(make_path_filter("/api"))
    print(f"共 {api.total} 条，平均耗时 {api.avg_cost_ms} ms")

    print("\n----- 服务端错误 5xx -----")
    for entry in analyzer.filter(make_status_filter(500, 502, 503)).entries:
        print(f"  {entry}")                    # 走 __str__

    # ④ 组合过滤：又慢又出错
    print("\n----- 又慢又出错的请求 -----")
    bad = analyzer.filter(combine(
        make_status_filter(500, 401, 403),
        make_slow_filter(1.0),                 # 超过 1000ms
    ))
    print(f"命中 {bad.total} 条")
    for entry in bad.entries:
        print(f"  {entry.ip} {entry}")

    # ⑤ 多态：同一个 render，输出不同格式
    print("\n----- 文本报告 -----")
    print(TextReport().render(analyzer))

    print("\n----- IP 统计（CSV） -----")
    csv_text = CsvReport().render(analyzer)
    print(csv_text)

    # ⑥ 报告写文件
    try:
        with open("report.txt", "w", encoding="utf-8") as f:
            f.write(TextReport().render(analyzer))
            f.write("\n\n")
            f.write(csv_text)
        print("\n报告已保存到 report.txt")
    except OSError as e:
        print(f"保存报告失败：{e}")

if __name__ == "__main__":
    main()
```

运行结果

```text
[调用] load_analyzer(access.log)
[耗时] load_analyzer 用时 0.31 ms

----- 总体情况 -----
总请求数：8
错误率：37.5%
平均耗时：497.1 ms

----- 热门路径 Top3 -----
  /api/user  出现 2 次
  /index.html  出现 1 次
  /api/order  出现 1 次

----- 接口 /api 的请求 -----
共 6 条，平均耗时 651.9 ms

----- 服务端错误 5xx -----
  GET /api/order -> 500 (1230ms)
  POST /api/order -> 500 (2410ms)

----- 又慢又出错的请求 -----
命中 2 条
  192.168.1.7 GET /api/order -> 500 (1230ms)
  10.0.0.9 POST /api/order -> 500 (2410ms)
```



## AI应用

**一、HelloWorld**调用大模型

```python
import os
from openai import OpenAI

# windows电脑中新建环境变量，名称DEEPSEEK_API_KEY，值是key。配置后，一定一定一定重启pycharm才能读到最新配置。
client = OpenAI(
    api_key=os.environ.get('DEEPSEEK_API_KEY'),
    base_url="https://api.deepseek.com",
)

response = client.chat.completions.create(
    model="deepseek-flash",
    messages=[
        {"role": "system", "content": "你是我的个人全栈助手"},
        {"role": "user", "content": "你是谁"},
    ],
    stream=False,
    reasoning_effort="high",
    extra_body={"thinking": {"type": "enabled"}},
)

print(response.choices[0].message.content)
```

**二、AI智能伴侣**

[Streamlit官网](https://docs.streamlit.io/get-started/installation)：用纯 Python 写网页界面，不用碰 HTML/CSS/JavaScript。

```python
import os
from openai import OpenAI
import streamlit as st # pip install streamlit
# 启动界面：streamlit run xx.py
# 会话管理采用本地文件读写

print("初始化智能体：每次用户输入时，这里都会重新初始化")
# 页面布局
st.set_page_config(
    page_title="AI智能伴侣",
    page_icon="🤖",
    layout="wide",# 内容拉伸、居中
    initial_sidebar_state="expanded",# 侧边栏状态
    menu_items={}
)

# 大标题
st.title("AI智能伴侣")
system_prompt = """
你是%s,你的个性是%s,你是我的个人全栈助手
"""

# 采用streamlit内置的session_state缓存所有历史消息到内存中
if 'messages' not in st.session_state:
    st.session_state.messages = []

# 采用streamlit内置的session_state缓存姓名和性格到内存中
if 'name' not in st.session_state:
    st.session_state.name = "justinlu"

if 'xingge' not in st.session_state:
    st.session_state.xingge = "我是一个有性格的人"

# 左侧边栏,with是上下文管理器，等效于st.sidebar.subheader("个人设置")
with st.sidebar:
    st.subheader("个人设置")
    name = st.text_input("姓名",placeholder="请输入姓名",value=st.session_state.name)
    if name:
        st.session_state.name = name

    xingge=st.text_area("性格",placeholder="请输入性格",value=st.session_state.xingge)
    if xingge:
        st.session_state.xingge = xingge

# 展示所有消息
for message in st.session_state.messages:
    st.chat_message(message["role"]).write(message["content"])

prompt = st.chat_input("请输入内容")
if prompt:
    # user表示用户的消息
    st.chat_message("user").write(prompt)
    st.session_state.messages.append({"role": "user", "content": prompt})
    # windows电脑中新建环境变量，名称DEEPSEEK_API_KEY，值是key。配置后，要重启pycharm才能读到最新配置。
    client = OpenAI(
        api_key=os.environ.get('BAILIAN_API_KEY'),
        base_url="https://ws-9akb4tfj6edj87u7.cn-beijing.maas.aliyuncs.com/compatible-mode/v1",
    )

    response = client.chat.completions.create(
        model="qwen4-max",
        messages=[
            {"role": "system", "content": system_prompt % (st.session_state.name, st.session_state.xingge)},
            *st.session_state.messages,
        ],
        stream=True,
        reasoning_effort="high",
        extra_body={"thinking": {"type": "enabled"}},
    )
    # assistant表示助手的消息
    response_container = st.empty() # 空容器，用于存储助手的消息
    # 拼接流式输出结果
    full_response = ""
    # 功能A:1.流式输出结果解析
    for chunk in response:
        if chunk.choices and chunk.choices[0].delta.content:
            content = chunk.choices[0].delta.content
            full_response += content
            response_container.chat_message("assistant").write(full_response)

    # 2.直接输出完整结果
    # 2.1 full_response = response.choices[0].message.content
    print(f"大模型输出结果:{full_response}")
    st.session_state.messages.append({"role": "assistant", "content": full_response})
    # 2.2st.chat_message("assistant").write(full_response)
```

## 网络爬虫

### robots协议

**定义**

> 告知搜索引擎等爬虫**哪些内容允许抓取、哪些不允许**。访问后缀robots.txt：https://www.baidu.com/robots.txt

```
User-agent: *          # 适用所有爬虫（* 为通配符）
Disallow: /private/    # 禁止抓取 /private/ 目录
Allow: /private/open/  # 但允许抓取其下的 open 子目录
Crawl-delay: 5         # 两次抓取间隔至少 5 秒（部分引擎支持）
Sitemap: https://www.example.com/sitemap.xml # 告诉爬虫有相关相关网站可以爬取

User-agent: Googlebot  # 单独针对 Google 爬虫的规则
Disallow: /tmp/
```





## 数据分析

## Web应用
