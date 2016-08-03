
### How can i enable additional php extensions?

**After version 0.9.2, You can add some extensions for nginx-php7.**   

-1. If you build it with dockerfile, You can add the extension to ```file/extension.sh```, then add the ini to folder```ext```, Just like xdebug.

-2. If you use hub image, You can do it:   
```
    docker run -d -P -v /your_php_extension:/usr/local/php/etc/php.d nginx-php7
```


