
## How can i enable additional php extensions?

**After version 0.9.2, You can add some extensions for nginx-php7.**   

### Enabling Extensions With *.so
Add xxx.ini to folder ```/your_php_extension_ini``` and add xxx.so to folder ```/your_php_extension_file```, then run the command:   
```sh
docker run --name nginx \
-p 8080:80 -d \
-v /your_php_extension_ini:/usr/local/php/etc/php.d \
-v /your_php_extension_file:/data/phpext \
skiychan/nginx-php7
```
in xxx.ini, "zend_extension = /data/phpext/xxx.so", the zend_extension must be use ```/data/phpext/```.   

### Enabling Extensions With Source
Also, You can add the source to ```extension.sh```. Example:   
```
#Add extension mongodb
curl -Lk https://pecl.php.net/get/mongodb-1.1.8.tgz | gunzip | tar x -C /home/extension && \
cd /home/extension/mongodb-1.1.8 && \
/usr/local/php/bin/phpize && \
./configure --with-php-config=/usr/local/php/bin/php-config && \
make && make install
```
Add ```mongodb.ini``` to folder ```extini```:   
```
extension=mongodb.so
```

------
唉，英文渣的后果只能在后面补充中文了。

在 v0.9.2版本后，可以更加友好地添加第三方扩展了。
## 怎么添加第三方扩展？
### 使用已有的 *.so 文件
添加配置文件 xxx.ini 到文件 ```/your_php_extension_ini``` ，添加扩展文件 xxx.so 文件夹 ```/your_php_extension_file```, 执行下面的命令:   
```sh
docker run --name nginx \
-p 8080:80 -d \
-v /your_php_extension_ini:/usr/local/php/etc/php.d \
-v /your_php_extension_file:/data/phpext \
skiychan/nginx-php7
```
在 xxx.ini 文件中添加 "zend_extension = /data/phpext/xxx.so", 扩展文件夹的 zend_extension 目录必须是 ```/data/phpext/```.   

### 使用源码方式添加
添加扩展的设置信息到到 ```extension.sh```. 比如:   
```
#添加 mongodb 扩展
curl -Lk https://pecl.php.net/get/mongodb-1.1.8.tgz | gunzip | tar x -C /home/extension && \
cd /home/extension/mongodb-1.1.8 && \
/usr/local/php/bin/phpize && \
./configure --with-php-config=/usr/local/php/bin/php-config && \
make && make install
```
添加 mongodb 的扩展文件 ```mongodb.ini``` 到文件夹 ```extini```:   
```
extension=mongodb.so
``` 

