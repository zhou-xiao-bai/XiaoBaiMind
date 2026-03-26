
# 启动&停止&配置

## 启动

- 启动：`nginx`
- 指定配置文件启动：`nginx -c /path/to/your_nginx.conf`
- 启动前验证配置文件语法：`nginx -t -c /path/to/your_nginx.conf`
- 检查启动的配置文件：`nginx -t`

## 停止或重启

- 停止指定配置文件（启动时指定的，否则可能报错）：`nginx -s stop -c /path/to/your_nginx.conf`和优雅关闭`nginx -s quit -c /path/to/your_nginx.conf`
- 重启重载配置：`nginx -s reload -c /path/to/your_nginx.conf`
- 重新加载配置文件无感重启：`nginx -s reload`
- 重启：`nginx -s reload`
- 立即强制停止：`nginx -s stop`
- 请求处理后优雅停止：`nginx -s quit`
