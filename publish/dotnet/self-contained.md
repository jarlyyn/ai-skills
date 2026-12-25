# 发布要求

# 主csproj

调整主csproj实现如下效果
* 发布模式开启为self-contained
* 发布模式开启PublishSingleFile
* 发布模式开启开启PublishTrimmed
* 发布模式关闭DebugSymbols，禁止生成和嵌入pdb文件
  
发布时如果可以带dist参数，dist参数为发布目标。dist参数不为空时：

* 主程序发布到 dist/bin 目录下
* 建立 dist/appdata 的空目录
* 建立 dist/configs 的空目录
* 复制 system目录到 dist/system
* 复制 resources dist/resources