---
title: python
date: 2018-01-02 08:33:16
categories:
- A_初级
toc: true # 是否启用内容索引
---

# 黑马python教程

**参考**-110

> - [python语法基础](https://www.bilibili.com/video/BV1sHU9BmEne/?cid=34278674060&spm_id_from=333.788.videopod.episodes&vd_source=bd4c7d99d71adf64d6e88c65370e0247&p=4)

<img src="/img/2026-11-14_11-13-36.png" style="zoom:50%;" />

## 入门

**python环境安装**

> - 下载：[python官网下载](https://www.python.org/downloads/windows/)
> - 安装：右键管理员安装，勾选add to path，选择customize自定义安装，勾选install for all users，安装到D盘

**PyCharm开发工具**

> - 下载：[官网下载](https://www.jetbrains.com/zh-cn/pycharm/download/?section=windows)
> - 安装：右键管理员安装，打开新项目时，右上角设置当前目录env,勾选 "Inherit global site-packages"（可选，能复用全局已装的包）

## 核心语法

### **存储与运算**

**1.字面量与变量**

> - 字面量：写死的数据，即常量，全大写。
>   - 整数int,小数float：10，3.14。f"{a:0.1f}"保留一位小数
>   - 字符串str：'wo'
>   - 布尔值：True False。运算时自动转为1和0
>   - 空置：None
> - 变量：变量名=值。a=1。命名规则：字母,数字，下划线，且数字不能开头。多用小写和下划线。[PEP8命名规范](https://peps.python.org/pep-0008/)

**2.数据类型**

> - 5种基础类型：int，float，str，bool，NoneType。
> - 判断数据类型
>   - type：type(a) --><class 'int'>
>   - isinstance：isinstance(a,float) 返回True或False

**3.字符串**

> - 字符串3种定义：单引号，双引号，三引号。a="""支持多行且换行"""
> - 常见4种转义字符： \ ' 表示单引号,\ "表示双引号,\n表示换行符,\t表示制表符tab。比如a='it\ 's good'。
> - str：转成字符串类型，str(a)
> - 字符串拼接
>   - +加号：s3 = s1 + str(s2)。拼接需要注意类型转换。
>   - %s占位符：s3 = '今天是%s的%s岁生日'  % (s1,s2)。后面的按照顺序替换前面的占位符，类型会自动转换。
>   - f格式化：f"我是{s1}"。注意类型转换。

**4.输入/输出**

```
s=input('请输入金额:') # 默认输入都是字符串类型
print(f"结果：{total- float(s)}") # 注意int('0.3')会报错,所以float更好
print('-'*30) # 重复输出30个-
```

**5.运算符**

```
# 注意int('0.3')会报错，只能是float('0.3')，要么只能是int('3')
a=0.1;b='0.3';c=a+float(a)
aa=3;bb=3.0
print(aa==bb) # True,数值比较是忽略浮点0

#精度损失问题：计算机底层的二进制无法表示所有小数，所以可能损失精度
a=0.1;b=0.2;c=a+b # 0.30000000000000004

# 比较运算符
==	!=	>=

# 逻辑运算符
and or not
```

### **逻辑处理**

> - debug调试：F8单步执行
> - range语句：生成自然数数列，且不包括end本身
>   - range(end)：从0开始的自然数数列，range(5)是0，1，2，3，4
>   - range(start,end)：range(1,3)是1，2
>   - range(start,end,step)：range(1,8,2)是1,3,5,7
> - break：跳出所有循环，else中的代码不会执行。
> - continue：跳出当次循环
> - random随机数：import random; random_num = random.randint(1,100)

```python
# 1.条件判断
# python是识别缩进来语法判断，缩进相同表示同一个代码块。最好是一个tab等于4个空格，也可以任意空格。if嵌套时注意缩进要一致。
a=float(input('请输入数字：'))
b=3
if a>b:
    print('我是')
    print('大于')
elif a<b:
    print('小于')
else:
    print('等于')
print('外部结束')

# 2.模式匹配
match a:
    case 1:
        print('11')
    case 2|3: # 这里竖线表示多个条件都可以匹配，特殊含义的。
        print('22或33')
    case 4|5 if a<5: # if条件成立，才能匹配这个case
        print('44')
    case _:
        print('其他')

# 3.循环
while a<3:
    print('循环1')
    print('循环2')
    a+=1
else:# 可选
    print('循环结束')
    
for s in a:
    print(s)
else:# 可选
    print('循环结束',end='')# 默认end是\n即换行符，如果想不换行，则设置为空
    print('循环结束')
```

### **数据结构**

> - 列表（list）：重复，有序，可修改 s=['A','B','C','D','E']
>
>   - 修改：s[1]='X'
>   - 删除：del s[3]
>   - 切片：s[startX:endX:stepX]，比如s[0:3:2]  得到['A', 'C']。s[:3]可以省略后面的引号
>   - 添加到最后：s.append('F') 
>     索引2前添加：s.insert(2,'A') 
>     移除第一个匹配值：s.remove('A') 
>     移除索引处的值：s.pop()/s.pop(0)
>     排序或反转：s.sort()/s.reverse()
>   - 判断元素是否存在列表中：a in s  或 a not in s
>   - 合并列表：通过解包和组包方式实现，s3=[\*s1,\*s2]
>   - 列表推导式：按照一定规则生成列表，if语法式可选，[插入的值 for语法 if语法]。比如：s=[[i*2 for i in range(1,5) if i>2]
>   - 组包：t=[1,2,3,4]
>   - 解包：[a,b,c,d] = t。扩展解包:a,*b = t，则a为1，b为[2,3,4]列表list
>   - 值交换：[c,b,a ]=[a,b,c] ，利用组装和解包语法
>   - 嵌套元组：t=((1,2),(3,4))
>
> - 字符串（str）：不可变，有序，可迭代
>
>   - 不能改值，顺序的，for a in s
>
>   - 切片：同list
>
>   - 查找子串索引：s.find('aa')
>
>     统计字串出现次数：s.count('aa')
>
>     转换大小写：s.upper(),s.lower()
>
>     按分隔符分割成列表：s.split('+')
>
>     去除前后空格或指定字符：s.strip()，s.strip('#')
>
>     替换子串：s.replace('aa','bb')
>
>     检查是否子串开头或结尾：s.startwith('aa')，s.endswith('aa')
>
> - 元组（tuple）：重复，有序，不可修改。除了不可修改，其他均与list一致。
>
>   - 定义：t=(1,2,3)，也可以t=1,2,3
>   - 访问：t[0]
>   - 查找子元素索引：t.index(2)
>   - 统计元素出现次数：t.count(1)
>
> - 集合（set）：无序，不可重复，可修改
>
>   - 定义：s={'a','b'}或s=set()。不能用s={}定义空set。
>
>   - 新增：s.add('c')
>
>     删除：s.remove('A') 
>
>     随机删除：s.pop()
>
>     清空：s.clear()
>
>     差集：s1.difference(s2) 或 s1-s2
>
>     并集：s1.union(s2) 或 s1|s2
>
>     交集：s1.intersection(s2) 或 s1& s2
>
> - 字典（dict）：键值对
>
>   - 定义：d={'tom':5,'jerry':10}
>
>   - 访问：d['tom']
>
>   - 新增/修改：d['xx'] = 1
>
>     删除：d.pop('tom')或del d['tom']
>
>     查询-key：d.keys()
>
>     查询-value：d.values(),d['tom'],d.get('tom')
>
>     查询-键值对：d.items()
>
>   

### **函数**

```python
# 1.定义：先定义再使用，多个返回值是元组类型。良好的函数要有函数说明。函数命名下划线拼接。
num = 0
def test_name(a,b):
    """
    该函数用于xx
    :param a:入参1
    :param b:入参2
    :return:响应值
    """
    global num # global关键字，使用之前声明的全局变量
    num =1000
    return a+1,b+1
# 2.位置参数与关键字参数：如果混用，位置参数在前，关键字参数在后
def test_name(a,b):
    return a+b
# 关键字参数采用key-value方式赋值，可以乱序。推荐使用关键字参数
test(b=1,a=2)
# 3.入参默认值：有默认值的参数要放到后面
def test_name(a,b=5):
    return a+b
# 4.不定长参数：基于位置参数与关键字参数。args是元组类型，kwargs是字典类型
def test_name(*args,**kwargs):
    print(f"{args}-{kwargs}")
    return 1
test_name(1, 2, 3,a=1,b=3)
# 5.匿名函数,语法是 lambda 参数列表:单行函数体
test_name= lambda x,y:x+y
print(test(1,2))
```

### **类型注解**

```python
# 1.类型注解：python是动态类型语言，类型注解只是提示。如果不写类型注解，python也会进行类型推断。
a: int = 1
b: float=1.1
c: str = 'xx'
d: bool = True
f: None = None

name1s: list[int|str] =[1,2,3]
name2s: set[str] ={'1','2','3'}
name3s: dict[str,int] ={'age':1,'count':2}
name4s: tuple[str,int,float] =('a',1,1.1)
name1s.append('a')
# 2.函数的参数类型注解：入参和返回值
def test(names:list[str])->float:
    return 1.1
```

### **导入模块**

模块名也叫文件名

**1.默认模块导入**

全局查找同名文件的第一个文件

| 导入形式                            | 代码样例                             | 调用方式模板  | 调用示例                  |
| ----------------------------------- | ------------------------------------ | ------------- | ------------------------- |
| `import 模块名`                     | `import my_fun`                      | 模块名.功能名 | `random.randint(10, 100)` |
| `import 模块名 as 别名`             | `import my_fun as rd`                | 别名.功能名   | `rd.randint(10, 100)`     |
| `from 模块名 import 功能名`         | `from my_fun import randint, choice` | 功能名        | `randint(10, 100)`        |
| `from 模块名 import 功能名 as 别名` | `from my_fun import randint as rint` | 别名          | `rint(10, 100)`           |
| `from 模块名 import *`              | `from my_fun import *`               | 功能名        | `randint(10, 100)`        |

内置变量

```
# 内置变量__all__，在使用from x import * 时，只能使用__all__暴露的属性和方法
__all__=['test']
PI=3.14
def test():
    print(1)

# 内置变量__name__在直接运行时，值是'__main__'。在模块被导入时，值是模块名。所以可以放测试代码
if __name__ == '__main__':
    test()
```

**2.包的导入方式**

包也是文件夹，文件夹下必须有\__init__.py，内容可以为空。

| 导入形式                         | 代码样例                                  | 调用方式模板       | 调用示例                        |
| -------------------------------- | ----------------------------------------- | ------------------ | ------------------------------- |
| `import 包名.模块名`             | `import utils.my_fun`                     | 包名.模块名.功能名 | `utils.my_fun.log_separator1()` |
| `from 包名 import 模块名`        | `from utils import my_fun`                | 模块名.功能名      | `my_fun.log_separator1()`       |
| `from 包名 import *`             | `from utils import *`                     | 模块名.功能名      | `my_fun.log_separator1()`       |
| `from 包名.模块名 import 功能名` | `from utils.my_fun import log_separator1` | 功能名             | `log_separator1()`              |
| `from 包名.模块名 import *`      | `from utils.my_fun import *`              | 功能名             | `log_separator1()`              |

注意

```
# 1.__all__
在使用from x import * 时，只能使用__all__暴露的属性和方法,所以__init__.py中一定要声明暴露__all__=['test']
# 2.包名尽量采用绝对路径（如果是同级目录，可以省掉前缀路径）
`import a.utils.my_fun`# a为项目根目录下的目录
```

### **面向对象基础**

**1.基础**

**属性与方法**

类属性与实例属性

```python
class UserInfo: # 类名采用大驼峰命名即所有单词首字母大写
    # pass # 空类-没有任何逻辑
    # 类属性（所有实例对象共享的）
    price = 1
    # 定义初始化类方法，对象创建后自动调用,self是创建出的实例对象
    def __init__(self, name, age):
        # 实例属性
        self.name = name
        self.age = age
        self.price = 2
    # 定义实例方法
    def set_name_suffix(self, name_suffix):
        """
        设置名称后缀
        :param name:传入名称
        :return:名称+后缀
        """
        self.name =f"{self.name}{name_suffix}"
    def __str__(self): # 重写了string方法，输出对象时执行
        return f"{self.name} {self.age}"
    def __eq__(self, other):# 重写了比较方法，判断等于时执行
        return self.name == other.name and self.age == other.age
    def __lt__(self, other):# 重写了小于方法，判断小于时执行
        return  self.age < other.age
u1 = UserInfo('lw',16)
u2 = UserInfo('lw',18)
print(u1.__dict__) # __dict__是对象中所有属性以字典形式的键值对输出
print(u1) # 自动执行__str__
print(u1==u2) # 自动执行__eq__
print(u1<u2) # 自动执行__lt__
print(u1.price) # 通过实例对象访问属性，先访问实例属性，如果不存在，则访问类属性
```

**魔法方法**

无需手动调用，类会在合适的时机自动调用

| 魔法方法                               | 描述                                                         |
| -------------------------------------- | ------------------------------------------------------------ |
| `__init__`                             | 初始化方法                                                   |
| `__str__`                              | 字符串表示的方法                                             |
| `__eq__`                               | 比较两个对象是否相等(equal)                                  |
| `__lt__`、`__le__`、`__gt__`、`__ge__` | 支持比较两个对象的大小(小于(less than),小于等于(less than or equal),大于(greater than),大于等于(greater than or equal)) |

**2.异常处理**

```python
try:
    print(a)
except NameError as e: # 先捕获具体的异常
    print(f"属性 Exception ${e}")
except Exception as e:# 如果上述异常没捕获，则捕获所有异常
    print(f"xx Exception ${e}")
finally:
    print("最终执行")
```

### pip

一、标准库

> - 内置标准库：time,math,random,csv,re,gzip，socket
> - 第三方标准库：PyPI仓库，读pepi。是官方和社区共同维护的仓库。有openai,requests,numpy,scipy,flask,matplotlib,pandas,streamlit,fastapi,pylab,lxml

二、第三方标准库安装

> - 安装：pip install openai
> - 常用命令：pip -V,pip list,pip show openai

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

**二、Streamlit（制作web）**

[Streamlit官网](https://docs.streamlit.io/get-started/installation)

```python
import streamlit as st # pip install streamlit
# 启动界面：streamlit run xx.py

# 页面布局
st.set_page_config(
    page_title="书签名称",
    page_icon="🧊",
    layout="wide",# 内容拉伸、居中
    initial_sidebar_state="expanded",# 侧边栏状态
    menu_items={
        'Get Help': 'http://cn.bing.com/',
        'Report a bug': "http://cn.bing.com/",
        'About': "# 测试!"
    }
)

# 大标题
st.title("测试title")
st.header("测试header")
st.subheader("测试subheader")
# 段落文字
st.write("今天进入冬天")
st.write("瑟瑟发抖")
# 图片
st.image("./assets/maoyeye.jpg")
# 音频
# st.audio()
# 视频
# st.video()
# logo
# st.logo("./assets/maoyeye.jpg")
# 表格数据
student_data = {
    "姓名":["张三","李四"],
    "年龄":[18,28]
}
st.table(student_data)
# 输入框
name = st.text_input("请输入")
st.write(f"你的姓名是：{name}")
# 单选
sex = st.radio("请输入性别",["男","女"])
st.write(f"你的性别是：{sex}")
```

## 网络爬虫

## 数据分析

## Web应用
