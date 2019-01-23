### 学习材料

1. 编程教室： https://crossincode.com/course/lesson_list/ 可以一边学一遍在线写代码。
2. 廖雪峰： https://www.liaoxuefeng.com/wiki/0014316089557264a6b348958f449949df42a6d3a2e542c000 用人话讲。
3. Python简明教程：https://woodpecker.org.cn/abyteofpython_cn/chinese/ 比较系统。

### 学习工具

1. 强烈推荐微软的 VSCode https://code.visualstudio.com/
2. python自带的编辑器垃圾，且python是动态语言，没有编辑器的语法检查的话查错很麻烦，而python又对代码缩进强制要求，强烈建议使用一款好的编辑器，VSCode就各方面都很不错。
3. 不要浪费太多时间在工具安装上，多花点时间写代码实验
4. VSCode安装和配置Python环境 https://www.jianshu.com/p/cbf500c22154

### 学习内容

1. Python语法。
2. 基本程序的逻辑。这个和编程语言无关，无论使用哪种编程语言，都需要习惯编程的逻辑，将任务按逻辑进行拆解，用程序化的逻辑来实现。
3. 常用库的使用，例如web编程使用的flask、django框架。
4. 高级语法功能的学习。

### 学习步骤

1. 学习Python的语法，同时对照教程中的示例代码，学习程序编写的逻辑。
2. 根据需要完成的任务，学习库的API的使用方法。
3. 编写正式的程序并运行。
4. 编写多文件的程序，实现一定的功能。

### 学习进度及自我测验

1. 能够看懂简单的Python代码。例如斐波拉契数列的生成：
```
def fibonacci(n):
    a = 0
    b = 1
    while n > 0:
        print(a)
        tmp = b
        b = a + b
        a = tmp
        n -= 1
    return b
```
2. 通过调试，独立编写完成斐波拉契数列生成的函数。
3. 能发起一个网络请求，下载一个网页并打印出网页标题。
4. 能抓取一个网页内部的所有超链接。
5. 实现简单的爬虫，能够爬取一个网站的同类文章。
6. 能够实现简单的发布板功能。
7. 能够实现简单的留言板功能。
8. ...

### 常用网站

1. google.com 
2. github.com 
3. pastebin.com
4. v2ex.com 
5. news.ycombinator.com