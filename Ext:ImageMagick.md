```bash
#!/bin/bash

mkdir /tmp/extension

pushd /tmp/extension

curl -O -SL https://ghproxy.com/https://github.com/ImageMagick/ImageMagick/archive/refs/tags/7.1.0-19.tar.gz \
  && tar -zxvf 7.1.0-19.tar.gz

pushd $(pwd)/ImageMagick-7.1.0-19
  ./configure --prefix=/usr/local/imagemagick --enable-shared --enable-static
  make && make install
popd

curl -O https://pecl.php.net/get/imagick-3.6.0.tgz \
  && tar xzf imagick-3.6.0.tgz

pushd $(pwd)/imagick-3.6.0
  phpize
  ./configure --with-php-config=/usr/local/php/bin/php-config --with-imagick=/usr/local/imagemagick
  make && make install

  mkdir /usr/local/php/etc/php.d
  echo 'extension=imagick.so' > /usr/local/php/etc/php.d/03-imagick.ini
popd

popd
```