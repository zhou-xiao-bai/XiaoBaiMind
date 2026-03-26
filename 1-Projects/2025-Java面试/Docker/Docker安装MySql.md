
```sh
docker run -d \
  --name mysql8 \
  -p 3306:3306 \
  -e MYSQL_ROOT_PASSWORD=your_root_password \
  -e MYSQL_DATABASE=your_database \
  -e MYSQL_USER=your_user \
  -e MYSQL_PASSWORD=your_password \
  -v ./mysql_data:/var/lib/mysql \
  jcloudhub.jcloudcs.com/jdcloudhub/mysql:8.0
```

