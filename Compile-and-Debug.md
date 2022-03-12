参考连接：https://github.com/dotnet/wpf/issues/2968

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


