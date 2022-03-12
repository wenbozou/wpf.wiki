参考连接：https://github.com/dotnet/wpf/issues/2968
         [Teach you how to build WPF official open source framework source code](https://blog-lindexi-com.translate.goog/post/%E6%89%8B%E6%8A%8A%E6%89%8B%E6%95%99%E4%BD%A0%E5%A6%82%E4%BD%95%E6%9E%84%E5%BB%BA-WPF-%E5%AE%98%E6%96%B9%E5%BC%80%E6%BA%90%E6%A1%86%E6%9E%B6%E6%BA%90%E4%BB%A3%E7%A0%81.html?_x_tr_sl=zh-CN&_x_tr_tl=en&_x_tr_hl=zh-CN)

1. git 拉取分支代码(请勿使用下载的zip包)
2. 清空缓存目录：
   a.xxx\wpf\artifacts\
   b.xxx\wpf\.tools
   c.C:\Users\wenbo\.netcoreeng\native\temp\
   d.C:\Users\wenbo\.nuget\packages
3. PowerShell,重定向到"xxx\wpf\"目录， 执行 ".\build.cmd -pack -ci -configuration Debug -prepareMachine /p:Platform=x86"， 代理网络切换到全局;
4. 创建测试Demo方法(可选)，
   dotnet new wpf -o MyWPFApp
   cd MyWPFApp
   dotnet run


