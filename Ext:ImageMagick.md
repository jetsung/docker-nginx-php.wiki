- https://github.com/skiy/docker-nginx-php/blob/main/extensions/imagick.sh

```bash
#!/bin/bash

if [ ! -d "/tmp/extension" ]; then mkdir /tmp/extension; fi

pushd /tmp/extension

dnf install libgomp -y

curl -Lk https://github.com/ImageMagick/ImageMagick/archive/refs/tags/7.1.0-19.tar.gz | gunzip | tar x 

cd ImageMagick-7.1.0-19
./configure --prefix=/usr/local/imagemagick --enable-shared --enable-static
make && make install


curl -Lk https://pecl.php.net/get/imagick-3.6.0.tgz | gunzip | tar x

cd imagick-3.6.0
phpize
./configure --with-php-config=/usr/local/php/bin/php-config --with-imagick=/usr/local/imagemagick
make && make install

echo 'extension=imagick.so' > /usr/local/php/etc/php.d/03-imagick.ini

popd
```
