
## How can i enable additional php extensions?

**After version 0.9.2, You can add some extensions for nginx-php7.**   

1. If you build it with dockerfile, You can add the extension to ```file/extension.sh```, then add the ini to folder```ext```, Just like xdebug.
   
2. If you use hub image, You can do it:   
    Add some *.so and *.ini to /your_php_extension, then run it.    
    ```docker run -d -P -v /your_php_extension:/usr/local/php/etc/php.d nginx-php7```   
    Or if you have run the container, You can ```docker restart container_id```.   

**PS:**
> *.ini "zend_extension = ```/usr/local/php/etc/php.d/```xxx.so", the zend_extension must use ```/usr/local/php/etc/php.d/```.

------
唉，英文渣的后果只能在后面补充中文了。

在 v0.9.2版本后，可以更加友好地添加第三方扩展了。
## 怎么添加第三方扩展？
1、如果是通过 Dockerfile 构建的镜像，您可以在```file/extension.sh```内添加扩展，就像已经存在的扩展 ```xdebug```，然后将配置信息```xdebug.ini```添加到 ```ext```这个目录；

2、假如使用已经构建好的Hub镜像：
   首先必须将对应的 *.so 和 *.ini 文件添加到 ```/your_php_extension```(你的扩展文件的目录)，再运行```docker run -d -P -v /your_php_extension:/usr/local/php/etc/php.d nginx-php7```      
   或者您已经运行了通过上述命令运行了容器，后续想再添加扩展，可将文件添加到你的扩展目录```/your_php_extension```，再执行```docker restart container_id```   

**注意：**   
>第三方扩展添加时，前面的路径必须使用```/usr/local/php/etc/php.d/```，如：“zend_extension = ```/usr/local/php/etc/php.d/```xxx.so”。

