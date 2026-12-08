# 需求分析文档

## 业务流图

![BusinessFlow.png](./pics/BusinessFlow.png)

## 数据流图

![DataFlow.png](./pics/DataFlow.png)

## 数据词典

### 数据流

**1. 图书信息**：确定一本图书及其库存的有关信息

- ISBN 号（每本正版书独一无二的标识）
- 书名
- 关键字（可以有多个）
- 作者
- 以上均为若干字符
- 库存量（整数）
- 单价（非负实数）

**2. 用户信息**

- 用户名
- 密码
- 权限等级（游客/顾客/销售人员/店长）

**3. 日志**：相关操作的信息

- 用户（发起操作账号）
- 售出情况（ISBN 号、数量、单价等）
- 盈利情况（收入支出利润）
- 员工工作情况报告
- 系统的整体工作记录

### 文件流

**用户信息**：用户名、密码、权限等级

**图书信息**：ISBN 号、书名、作者、关键字、库存量、单价

**日志**：用户、销售信息。

## 功能说明

应分为用户模块，日志模块，图书模块，命令处理模块，数据管理模块。

**用户模块**

- 注册：输入用户名、密码、权限等级，确认用户名未重复后写入用户数据库。
- 登录：输入用户名、密码，读取数据库验证密码正确则允许该用户登录。
- 修改密码：输入用户名、原密码，读取用户数据库验证密码确认身份后允许其修改。
- 用户创建：输入用户名、密码、权限等级，确认用户名未重复后写入用户数据库。（销售人员）

**图书模块**

- 查询：输入 ISBN 号、作者名字、关键字、书名中有关信息，读取图书数据库，输出查询结果，包括书籍的所有信息。（所有人员）
- 购买：输入 ISBN 号、购买数量，读取图书数据库验证存货，修改库存量。（顾客）
- 进货：输入 ISBN 号、进货数量、进货价格，读取图书数据库验证存货，修改库存量。（销售人员）
- 信息录入：输入书籍信息，读取图书数据库，校验并写入信息。（销售人员）
- 信息修改：输入书籍信息，读取图书数据库，校验并写入信息。（销售人员）

**日志模块**

- 写入：将某一次操作的用户名、操作信息写入日志。（系统自动操作）
- 查询采购信息：读取数据库，按照采购顺序输出采购图书信息。（店长）
- 查询销售情况：读取数据库，按照销售顺序输出售出图书信息。（店长）
- 查询盈利信息：输入查询时间段，输出该段时间的收入，支出以及利润。（店长）
- 查询各员工的工作情况报告：输入员工用户名，读取与分析日志数据库，按操作列举每次操作类型及其对象。（店长）
- 查询系统整体工作日志：输出整体日志。（店长）

**命令处理模块**

- 输入：处理命令行输入，分词并转接各个其他模块。
- 登录：调用用户模块，切换当前登录用户。

**数据管理模块**（维护数据库）（均为系统自动操作）

- 写入：向文件中进行新数据写入。
- 查询：输入字段并返回对应信息。
- 修改：修改信息。

## 用户交互设计

我计划设计命令行参数式和交互式两类交互方式，若缺失命令行参数尝试进行询问用户补全信息。

**注册**
```text
signup [name] [passward] [usertype]
[username] 用户名
[passward]  密码
[usertype] 权限类型
```

**登录**
```text
login [username] [passward]
[usrname] 用户名
[passwd]  密码
```

**修改密码**
```text
passward [username] [oldpassward] [newpassward]
[username]    用户名
[oldpassward]  旧密码
[newpassward]  新密码
```

**用户创建**
```text
register [username] [passward] [usertype]
[username] 用户名
[passward] 密码
[usertype] 权限类型
```

**查询**
```text
search [name][isbn] [author][keyword]
[isbn]    ISBN 号
[author]  作者
[keyword] 关键字（允许多个）
[name]    书名
```
以上不一定要全部给出。

**购买**
```text
purchase [isbn] [count]
[isbn]   ISBN 号
[count]  数量
```

**进货**
```text
stock [isbn] [count] [price]
[isbn]  ISBN 号
[count] 数量
[price] 进货价格
```

**信息录入**
```text
createinfo [isbn] --author=[author] --keyword=[keyword] --name=[name] -- --price=[price]
[isbn]    ISBN 号
[author]  作者
[keyword] 关键字（允许多个）
[name]    书名
[price]   定价
```

**信息修改**
```text
changeinfo [isbn] [author] [keyword] [name][price]
[isbn]    ISBN 号
[author]  作者
[keyword] 关键字（允许多个）
[name]    书名
[price]   定价
```

**查询采购信息**
```text
log stock
```

**查询销售情况**
```text
log sales
```

**查询盈利信息**
```text
log profit
```

**查询各员工的工作情况报告**
```text
log salesperson [usrname]
[usrname] 员工用户名
```

**查询系统整体工作日志**
```text
logsysall
```
