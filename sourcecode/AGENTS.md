
# 代码架构规范

## 关于对象

* 所有开发基于Interface，正常不使用继承
* 所有对于Interface的修改需要用户确认
* 不使用方法重载。不同签名的方法使用不同的函数名。

## 事件的使用
* 仅在需要跨模块通知、异步解耦或避免直接依赖时使用事件
* 事件传播遵循分层依赖方向。

## 代码划分

代码依据与业务的逻辑关系和功能划分，位于src目录的不同子目录下。

### 配置层

* 用于持有程序配置的代码属于配置Config类。Config不应该有任何业务代码，由程序启动代码或者初始化代码配置。配置层代码仅持有配置项，不包含读取更新的代码。配置层仅包含基本类型和子配置类。放置在src/configs目录下。Config类的命名以Config结束。

### 工具类

* 与业务无关，仅用于产生和转换基础数据的为工具Util类。放在src/utils目录下。

### 基础层
与业务逻辑无关的代码，并且无状态的放在基础层中
所有与业务逻辑无关的低矮吗放在src/types目录下
* 项目中用到的基础数据类型 需要建立对应Object类。Object类不包含任何逻辑和业务，仅包含简单的类型转换或者格式化/序列化定义，贫血模型。Object类的类型名以Object结束。
* 对Object类中的数据做验证，转换，处理的功能封装为Helper类。Helper类中只包含静态方法。每个方法需要有备注说明。Helper类的命名以Helper结束。
* 用于抽象Object的接口为Interface接口，命名以I开始。每个Interface需要实现的方法需要有备注活命
* 基础枚举没有特殊命名，放在src/types目录下，每个枚举项需要有备注说明。

基础层可以被所有层的代码使用。


### 设施层

不属于业务核心逻辑，有状态的代码属于设施层,放在src/infras目录下。

设施层不可以被基础层和配置层的的代码使用。

* 有自己完整生命周期或上下文，需要被核心业务调用的为 组件Component类。放置在src/infras/components目录下。命名以Compoent结尾。
* 实现基础层 Interface操作的为驱动Driver类，放置在src/infras/drives目录下。命名以Driver结尾。
* 负责持有Event供调用为时间总线 EventBus类,放置在src/infras/components目录下。命名以EventBus结尾。

### 业务代码
与业务有关的代码，根据功能区分为不同的模块，在src/features目录下
* 业务逻辑的实现代码为服务Service类，放在src/features/services目录下。Service类不包含状态，只实现功能，通过函数参数显示传入上下文。上下文需要在第一个参数。Service类的命名以Service类结束。每个Service供外部调用的部分需要抽象为一个Interface接口,由Service类实现。Servcie类的Interface接口命名以I开头，也放在src/features/services目录下。在其他模块注入或使用Service时都应该以Interface接口的形式使用。
* 业务过程中产生的数据和状态为State类，放在src/features/states目录下。State类的属性包括 基本类型，基础层中的代码，事件和回调，组件类。State类中不包含业务代码。只包含简单的创建，初始化和格式转换代码。业务代码以State或者Context命名。
* 需要数据读写，查询的持久化代码，包括且不限于 磁盘文件读写，数据库读写，接口读写，为Repo类，放在src/features/repos目录下。Repo类应该实现Interface用于测试。Repo类的Interface接口命名以I开头，也放在src/features/repos目录下。Repo类命名以Repo结尾。

业务代码只被核心层代码，负责组装和注入的初始化代码，以及测试代码使用。

### 核心层

最终被表现层或者外部代码作为功能调用的代码属于核心层，放在src/cores目录下

核心类的作用是将 服务Service类和状态State类进行轻量封装，向表现层或外部提供服务，避免表现层或外部接触到业务细节。

* 提供服务函数的为核心代码服务类，持有具体的服务类Service接口和上下文状态Context。单例或者单实例，不会多个实现。
* 将业务对象状态和对应函数封装的为核心模型类，持有状态State和对应的处理Service。有多个实现。

核心层代码只有初始化注入服务，和持有状态转发给服务器类，没有其他功能代码。

### 表现层

表现层是和用户做交互的代码

根据实际交互的类型命名。

* Web接口放在src/webui下
* Gui代码放在src/gui下
* Tui代码放在src/tui下
* Cli代码放在src/cli下

表现层代码的架构和命名规则由使用的框架来规范。不受本文档影响

### 初始化层

* 负责注入和启动代码叫做 启动Bootstrapper类 放在src/bootstrappers 目录下

### 应用层

* 程序主入口Application类放在src/application目录下，负责作为程序入口，解析入口参数，调用配置读取函数和调用初始化层代码，启动和关闭服务。

### 测试

测试代码在/test下