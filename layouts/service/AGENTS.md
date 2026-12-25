# 代码布局
## 目录
* 源代码位于/src目录下
* 运行时数据位于/appdata目录下，程序运行时读取和生成动态文件。
* /appdata目录加入.gitignore文件
* 资源文件放在/resources 目录下，所有直接用于展示给用户的部分。包括图片，html，脚本，css，声音，xml，视频等
* 系统文件放在/system目录下。包含程序运行时要使用的只读的数据模板，文件等其他非代码静态数据
* 常规配置使用环境变量，并引入/.env文件便于开发和部署
* /.env文件加入.gitignore文件。同时维护一个/system/.env.example作为设置范例。不得出现任何真实的key,密码和token
* 如果需要单独的配置文件，放在/configs目录下。无配置文件应该使用默认配置，不报错
* /configs目录加入.gitignore文件。
* 配置文件的范例文件放在/system/exampleconfig下，包含注释和配置范例，不得出现任何真实的key,密码和token
* 文档文件位于/docs目录下
* 需求文档位于/requirements目录下。
* 功能需求或skill在/requirements/modules下,业务需求在/requirements/business下,bug修正的需求在/requirements/issus下
* 不自动分析需求文档。
* 最终可执行文件默认在/bin下，开发程序在/debug下
* /bin和/debug目录加入.gitignore文件

## 开发

开发或Debug时，执行文件应该在/debug目录下

## 代码适配
* 代码中不直接读写文件，创建对应的文件IO操作接口进行操作，用于测试和扩展功能。
* 代码默认的运行根目录在可执行文件的上一级。.env文件,appdata,resources,system,configs目录在运行根目录下。
* 代码启动参数 -root可以指定运行根目录位置。
* 代码启动参数 -appdata可以单独指定appdata目录位置。
* 代码启动参数 -configs可以单独指定configs目录位置。
* 代码启动参数 -dotenv 可以单独指定.env文件位置。
* 对于文件操作的接口，.env文件的变量不同模块不要重复实现。