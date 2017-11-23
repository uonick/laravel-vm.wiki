* Update Redis to stable
```
sudo apt install build-essential tcl /y
curl -O http://download.redis.io/redis-stable.tar.gz
tar xzvf redis-stable.tar.gz
cd redis-stable
make
sudo make install
```
