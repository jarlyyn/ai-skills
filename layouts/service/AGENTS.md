# 文件布局
* 源代码位于/src目录下
* 测试位于/test目录下
* 运行时数据位于/appdata目录下，程序运行时读取和生成动态文件。
* /appdata目录加入.gitignore文件
* 常规配置使用环境变量，并引入/.env文件便于开发和部署
* /.env文件加入.gitignore文件。同时维护一个/.env.example作为设置范例。不得出现任何真实的key,密码和token
* 资源文件放在/resources 目录下，所有直接用于展示给用户的部分。包括图片，html，脚本，css，声音，xml，视频等
* 系统文件放在/system目录下。包含程序运行时要使用的只读的数据模板，文件等其他非代码静态数据
* 如果需要单独的配置文件，放在/configs目录下。无配置文件应该使用默认配置，不报错
* /configs目录加入.gitignore文件。
* 配置文件的范例文件放在/system/exampleconfig下，包含注释和配置范例，不得出现任何真实的key,密码和token