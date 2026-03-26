通过Docker创建一个MySql实例
```sh
docker run -d \
  --name mysql8 \
  -p 3306:3306 \
  -e MYSQL_ROOT_PASSWORD=ASDF.123 \
  -v $(pwd)/mysql_data:/var/lib/mysql \
  jcloudhub.jcloudcs.com/jdcloudhub/mysql:8.0
```


| 主机  | 117.72.53.47:3306 |
| --- | ----------------- |
| 用户  | root/ASDF.123     |
