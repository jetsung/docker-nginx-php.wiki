
## How can i enable additional php extensions?

**After version 0.9.2, You can add some extensions for nginx-php7.**   

1. If you build it with dockerfile, You can add the extension to ```file/extension.sh```, then add the ini to folder```ext```, Just like xdebug.
   
2. If you use hub image, You can do it:   
    Add some *.so and *.ini to /your_php_extension, then run it. 
```
    docker run -d -P -v /your_php_extension:/usr/local/php/etc/php.d nginx-php7
```
    Or if you have run the container, You can ```docker restart container_id```.

**PS:**
> *.ini "zend_extension = ```/usr/local/php/etc/php.d/```xxx.so, the zend_extension must use ```/usr/local/php/etc/php.d/```.


唉，英文渣的后果只能在后面补充中文了。

## 怎么添加第三方扩展？
1、如果是通过 Dockerfile 构建的镜像，您可以在```file/extension.sh```内添加扩展，比如已经存在的 ```xdebug```，然后将配置信息添加到 ```ext```这个目录，比如 ```ext/xdebug.ini```这个文件；

2、假如使用已经构建好的Hub镜像：
   首先必须将对应的 *.so 和 *.ini 文件添加到 ```/your_php_extension```(你的扩展文件的目录)，再运行```docker run -d -P -v /your_php_extension:/usr/local/php/etc/php.d nginx-php7```
   或者
   假如您已经运行了通过上述命令运行了容器，后续再添加扩展，可将文件添加到你的扩展目录```/your_php_extension```，再执行```docker restart container_id```


