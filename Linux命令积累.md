1.给文件赋予可执行权限
chmod +x XXX.Y

2.查看端口号，该命令会列出PID
lsof -i:80

3.查看所有进程端口号
sudo lsof -i -P | grep -i "listen"