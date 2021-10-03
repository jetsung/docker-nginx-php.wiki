This example is based on the source code:   
[https://github.com/skiychan/docker-nginx-php7/tree/main/example](https://github.com/skiychan/docker-nginx-php7/tree/main/example)

### Docker-Compose
```yaml
version: '3'
services:
  p38080:
    image: skiychan/nginx-php7:latest
    ports:
      - "38080:80"
  p38081:
    image: skiychan/nginx-php7:latest
    volumes:
      - ./wwwroot:/data/wwwroot
    ports:
      - "38081:80"
  p38082:
    image: skiychan/nginx-php7:latest
    volumes:
      - ./wwwroot:/data/wwwroot
      - ./wwwlogs:/data/wwwlogs
      - ./vhost:/data/server/nginx/vhost
      - ./ssl:/data/server/nginx/ssl
    ports:
      - "38082:80"
      - "38083:443"
  p38084:
    image: skiychan/nginx-php7:latest
    volumes:
      - ./wwwroot:/data/wwwroot
      - ./wwwlogs:/data/wwwlogs
      - ./ini:/data/server/php/ini
      - ./extension:/data/server/php/extension
    ports:
      - "38084:80"
```

### Default
```
docker run -d -p 38080:80 \
skiychan/nginx-php7
```
- [http://docker.222029.xyz:38080](http://docker.222029.xyz:38080)

------

### Custom website directory
```
docker run -d -p 38081:80 \
-v $(pwd)/wwwroot:/data/wwwroot \
skiychan/nginx-php7
```
- [http://docker.222029.xyz:38081](http://docker.222029.xyz:38081)

------

### Bind the domain and the ```SSL``` certificate, make it to support ```HTTPS```.
```
docker run -d -p 38082:80 \
-p 38083:443 \
-v $(pwd)/wwwroot:/data/wwwroot \
-v $(pwd)/wwwlogs:/data/wwwlogs \
-v $(pwd)/vhost:/data/server/nginx/vhost \
-v $(pwd)/ssl:/data/server/nginx/ssl \
skiychan/nginx-php7
```       
- [http://docker.222029.xyz:38082](http://docker.222029.xyz:38082)        
- [https://docker.222029.xyz:38083](https://docker.222029.xyz:38083)    

------

### Custom extension
```
docker run -d -p 38084:80 \
-v $(pwd)/wwwroot:/data/wwwroot \
-v $(pwd)/wwwlogs:/data/wwwlogs \
-v $(pwd)/ini:/data/server/php/ini \
-v $(pwd)/extension:/data/server/php/extension \
skiychan/nginx-php7
```
1. Create the file ```ext-swoole.ini``` in the ```/$(pwd)/ini/``` directory: ```extension=swoole.so```      
2. Create a file ```extension.sh``` in the ```$(pwd)/extension/``` directory (you cannot change the file name):   
```
curl -Lk https://github.com/swoole/swoole-src/archive/v4.7.0.tar.gz | gunzip | tar x -C /home/extension && \
cd /home/extension/swoole-src-4.7.0 && \
/usr/local/php/bin/phpize && \
./configure --with-php-config=/usr/local/php/bin/php-config && \
make && make install
```
- [http://docker.222029.xyz:38084](http://docker.222029.xyz:38084)