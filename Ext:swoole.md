- https://github.com/skiy/docker-nginx-php/blob/main/extensions/swoole.sh

```bash
#!/bin/bash

if [ ! -d "/tmp/extension" ]; then mkdir /tmp/extension; fi

pushd /tmp/extension

curl -Lk https://github.com/swoole/swoole-src/archive/v4.8.5.tar.gz | gunzip | tar x 

cd swoole-src-4.8.5
phpize
./configure --with-php-config=/usr/local/php/bin/php-config
make && make install

echo 'extension=swoole.so' > /usr/local/php/etc/php.d/03-swoole.ini

popd
```
